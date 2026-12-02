This page contains the complete API reference for all modules in the `finn.qor` package.

## Table of Contents

- [finn.qor](#finnqor)
- [finn.qor.database](#finnqordatabase)
- [finn.qor.estimator](#finnqorestimator)
- [finn.qor.evaluation](#finnqorevaluation)
- [finn.qor.features](#finnqorfeatures)
- [finn.qor.model\_set](#finnqormodel_set)
- [finn.qor.models](#finnqormodels)
- [finn.qor.models.\_torch\_impl](#finnqormodels_torch_impl)
- [finn.qor.models.sklearn\_extras](#finnqormodelssklearn_extras)
- [finn.qor.models.symbolic](#finnqormodelssymbolic)
- [finn.qor.models.tabpfn](#finnqormodelstabpfn)
- [finn.qor.models.transformer](#finnqormodelstransformer)
- [finn.qor.params\_key](#finnqorparams_key)

---

## finn.qor

Empirical (learned) QoR estimation from the CI microbenchmark database.

<a id="finn.qor.params_key"></a>

---

## finn.qor.database

Loading of the CI microbenchmark database for empirical QoR estimation.

The database is a directory with one subfolder per DUT/operator (``mvau``, ...), each
containing the JSON files written by ``ci/collect/collect.py``::

    {"dut": ..., "date": ..., "commit": ..., "pipeline_id": ..., "pipeline_name": ...,
     "runs": [{"params": {...}, "dut_info": {...}, "metrics": {...}}, ...]}

This module must stay importable without FINN/QONNX (only pandas), because the CI job
that fits the models runs outside of the FINN environment.

<a id="finn.qor.database.DATABASE_ENV_VAR"></a>

#### DATABASE\_ENV\_VAR

Environment variable pointing to the microbenchmark database directory.

<a id="finn.qor.database.POWER_COLS"></a>

#### POWER\_COLS

Measured power columns the power target is derived from, as (column, scale to mW). The
schema of the measurement reports changed over time, so for every run the first column
with a value is used. The target is the PL/PS core rail (0V85): collect.py logs the
average of the load experiment in mW (avg_0V85_power), older runs stored it in W
(power_pl_ps_load). The total board power would be avg_total_power resp. power_total_load.

<a id="finn.qor.database.POWER_DYN_COL"></a>

#### POWER\_DYN\_COL

Dynamic power of the design in mW: load minus the idle experiment of the same run (the
bitstream loaded, accelerator not running), logged by collect.py since 2026-10. Preferred
over the load columns, whose static part is removed by a dataset-wide baseline instead.

<a id="finn.qor.database.TIMING_MET_COL"></a>

#### TIMING\_MET\_COL

Post-route timing of the whole design (collect.py, since 2026-10): 1 if WNS >= 0.

<a id="finn.qor.database.POWER_TARGET_COL"></a>

#### POWER\_TARGET\_COL

Name of the derived power target column.

<a id="finn.qor.database.BRAM_TARGET_COL"></a>

#### BRAM\_TARGET\_COL

Derived BRAM target in 18K-block equivalents (BRAM_18K + 2 * BRAM_36K), see
:func:`derive_resource_targets`.

<a id="finn.qor.database.LoadStats"></a>

## LoadStats Objects

```python
@dataclass
class LoadStats()
```

Row counts at the individual filtering stages of :func:`load_microbenchmark_database`.

<a id="finn.qor.database.LoadStats.__str__"></a>

#### \_\_str\_\_

```python
def __str__() -> str
```

One-line summary of the row counts for log output.

<a id="finn.qor.database.resolve_database_path"></a>

#### resolve\_database\_path

```python
def resolve_database_path(database_path: str | None = None) -> str
```

Return the given path or fall back to ``$FINN_MICROBENCHMARK_DATABASE``.

<a id="finn.qor.database.read_operator_runs"></a>

#### read\_operator\_runs

```python
def read_operator_runs(database_path: str,
                       operator: str) -> tuple[pd.DataFrame, int]
```

Read all JSON files of one operator and flatten them into one row per run.

Returns the DataFrame and the number of files read. File-level metadata (date, commit,
pipeline_id, ...) is repeated on every run row.

<a id="finn.qor.database.derive_power_target"></a>

#### derive\_power\_target

```python
def derive_power_target(df: pd.DataFrame,
                        power_cols: list[tuple[str, float]] | None = None,
                        out_col: str = POWER_TARGET_COL,
                        dyn_col: str | None = POWER_DYN_COL) -> pd.DataFrame
```

Add a power target column in mW: the dynamic power of the design.

Runs with a per-run idle measurement (``dyn_col``, load minus idle of the same run) use
it directly. For the others the first of ``power_cols`` (default :data:`POWER_COLS`) that
has a value is used, scaled to mW, and the smallest such value is treated as the
static/baseline power of the platform. A small offset keeps the target strictly positive
so relative error metrics stay defined. Runs without any measurement keep NaN in the
target column and are ignored when fitting. If none of the columns exists, the DataFrame
is returned unchanged with a warning.

<a id="finn.qor.database.derive_resource_targets"></a>

#### derive\_resource\_targets

```python
def derive_resource_targets(df: pd.DataFrame) -> pd.DataFrame
```

Add derived resource columns: the BRAM count in 18K-block equivalents
(:data:`BRAM_TARGET_COL` = BRAM_18K + 2 * BRAM_36K, NaN where neither was logged) and the
HLS DSP estimate coalesced from the device-specific ``DSP48E``/``DSP58E`` keys into
``metrics.hls_estimate.resources.DSP``. Applied at load time so historic runs are covered.

<a id="finn.qor.database.load_microbenchmark_database"></a>

#### load\_microbenchmark\_database

```python
def load_microbenchmark_database(
        operator: str,
        database_path: str | None = None,
        include_commit: list[str] | None = None,
        exclude_commit: list[str] | None = None,
        include_pipeline_id: list[int] | None = None,
        exclude_pipeline_id: list[int] | None = None,
        derive_power: bool = True,
        spec: OperatorFeatureSpec | None = None,
        drop_timing_failures: bool = True,
        **column_filters: Any) -> tuple[pd.DataFrame, LoadStats]
```

Load, filter and deduplicate the microbenchmark runs of one operator.

Processing order:
    1. flatten all runs (nested dicts become dot-separated columns),
    2. drop irrelevant parameter columns,
    3. apply commit/pipeline include/exclude lists (commits match by prefix, so short
       hashes work) and arbitrary ``column == value`` filters from ``column_filters``,
    4. drop skipped/failed runs, runs the operator spec marks as broken and (if
       ``drop_timing_failures``) runs whose implemented design missed timing,
    5. keep only the newest run for each unique combination of all ``params.*`` columns,
    6. derive the feature columns of the spec, the resource targets
       (:func:`derive_resource_targets`) and (if ``derive_power``) the power target,
       see :func:`derive_power_target`.

Returns the DataFrame (index reset) and the :class:`LoadStats` of the run.

<a id="finn.qor.estimator"></a>

---

## finn.qor.estimator

Fitting, persisting and applying regression models for empirical QoR estimation.

A :class:`QoREstimator` wraps a scikit-learn pipeline (feature preprocessing + regressor)
that predicts one target metric (e.g. post-synthesis LUTs or measured power) of one
operator from the features defined in :mod:`finn.qor.features`. Models are persisted as a
pickle of the fitted sklearn pipeline plus a JSON sidecar with metadata, so that loading
does not depend on the FINN class layout.

This module must stay importable without FINN/QONNX (pandas, numpy, scikit-learn only),
because the CI job that fits the models runs outside of the FINN environment.

<a id="finn.qor.estimator.MODEL_DIR_ENV_VAR"></a>

#### MODEL\_DIR\_ENV\_VAR

Environment variable pointing to the directory with fitted models.

<a id="finn.qor.estimator.RESOURCE_TARGET_PREFIX"></a>

#### RESOURCE\_TARGET\_PREFIX

Target column for post-synthesis resource counts, per resource type.

<a id="finn.qor.estimator.RESOURCE_TARGETS"></a>

#### RESOURCE\_TARGETS

Resource type (as reported by the analytical estimate) -> target column of the model.
BRAMs are modelled in 18K-block equivalents (BRAM_36K counts twice) so that the
prediction maps onto the analytical ``BRAM_18K`` key.

<a id="finn.qor.estimator.DEFAULT_TARGETS"></a>

#### DEFAULT\_TARGETS

Default targets to fit, resources first

<a id="finn.qor.estimator.resource_target"></a>

#### resource\_target

```python
def resource_target(res_type: str) -> str
```

Target column of a resource type (``LUT``, ``DSP``, ``BRAM_18K``, ``URAM``).

<a id="finn.qor.estimator.REGRESSOR_GRID"></a>

#### REGRESSOR\_GRID

Base regressor classes and their hyperparameter grids for model selection (tree
ensembles and k-NN). Linear models and SVR perform poorly for this use case. Additional
models (log-target boosting/MLP, tabular transformer, symbolic regression) live in
:mod:`finn.qor.models` and are added by :func:`available_regressor_grid`.

<a id="finn.qor.estimator.REGRESSOR_GRID_QUICK"></a>

#### REGRESSOR\_GRID\_QUICK

Strongly reduced grid for smoke tests and quick experiments.

<a id="finn.qor.estimator.regressor_name"></a>

#### regressor\_name

```python
def regressor_name(reg_cls: type) -> str
```

Name under which a regressor class appears in selection results and CLI options.

<a id="finn.qor.estimator.available_regressor_grid"></a>

#### available\_regressor\_grid

```python
def available_regressor_grid(
        quick: bool = False,
        include: list[str] | None = None,
        exclude: list[str] | None = None) -> list[GridEntry]
```

Return the base grid plus the additional models of :mod:`finn.qor.models` whose runtime
dependencies are importable, optionally filtered by regressor name.

Unknown names in ``include``/``exclude`` raise ValueError listing the known ones. An
optional model whose dependencies are missing may be excluded (it is not in the grid
anyway), but including it raises ValueError naming what is missing.

<a id="finn.qor.estimator.default_scoring"></a>

#### default\_scoring

```python
def default_scoring(target: str) -> str
```

Scoring used for model selection: R^2 for power, relative error (MAPE) for LUTs and
absolute error (MAE) for the zero-inflated DSP/BRAM/URAM counts, where a relative error
is undefined for most samples.

<a id="finn.qor.estimator.target_signal"></a>

#### target\_signal

```python
def target_signal(y: np.ndarray) -> dict[str, float]
```

Summary of a target vector: sample count, nonzero count, distinct values and the
fraction of zeros (used to decide whether a model is worth fitting).

<a id="finn.qor.estimator.has_enough_signal"></a>

#### has\_enough\_signal

```python
def has_enough_signal(y: np.ndarray,
                      min_nonzero: int = 10,
                      min_distinct: int = 3) -> bool
```

Whether a target has enough nonzero and distinct values to fit a regression model on
(otherwise the analytical estimate remains the better choice).

<a id="finn.qor.estimator.model_basename"></a>

#### model\_basename

```python
def model_basename(operator: str, target: str) -> str
```

File basename (without extension) under which a model is stored.

<a id="finn.qor.estimator.QoREstimator"></a>

## QoREstimator Objects

```python
class QoREstimator()
```

Regression model predicting one QoR target metric for one operator type.

<a id="finn.qor.estimator.QoREstimator.__init__"></a>

#### \_\_init\_\_

```python
def __init__(operator: str,
             target: str,
             spec: OperatorFeatureSpec | None = None,
             pipeline: Pipeline | None = None,
             metadata: dict[str, Any] | None = None) -> None
```

Create an estimator for operator/target, unfitted unless ``pipeline`` is given.

<a id="finn.qor.estimator.QoREstimator.feature_cols"></a>

#### feature\_cols

```python
@property
def feature_cols() -> list[str]
```

Feature columns in the order fed to the pipeline: those recorded at fit time
(loaded models), else the operator spec's.

<a id="finn.qor.estimator.QoREstimator.is_integer_target"></a>

#### is\_integer\_target

```python
@property
def is_integer_target() -> bool
```

Resource counts are reported as integers, everything else as float.

<a id="finn.qor.estimator.QoREstimator.categorical_cols"></a>

#### categorical\_cols

```python
def categorical_cols(df: pd.DataFrame) -> list[str]
```

Feature columns that hold strings (or None) and need one-hot encoding.

<a id="finn.qor.estimator.QoREstimator.build_pipeline"></a>

#### build\_pipeline

```python
def build_pipeline(regressor: BaseEstimator, df: pd.DataFrame) -> Pipeline
```

Create the (unfitted) preprocessing + regressor pipeline for the given data.

<a id="finn.qor.estimator.QoREstimator.rows_with_target"></a>

#### rows\_with\_target

```python
def rows_with_target(df: pd.DataFrame) -> pd.DataFrame
```

Rows of ``df`` that have a value for the target (e.g. runs without a power
measurement have NaN there and cannot be used for fitting).

<a id="finn.qor.estimator.QoREstimator.fit"></a>

#### fit

```python
def fit(df: pd.DataFrame,
        regressor: BaseEstimator | None = None) -> "QoREstimator"
```

Fit ``regressor`` (default: :class:`KNeighborsRegressor`) on all rows of ``df``
that have a target value.

<a id="finn.qor.estimator.QoREstimator.predict"></a>

#### predict

```python
def predict(features: pd.DataFrame) -> int | float
```

Predict the target for a single sample given as a one-row DataFrame.

<a id="finn.qor.estimator.QoREstimator.check_runtime"></a>

#### check\_runtime

```python
def check_runtime() -> None
```

Raise ImportError if a step of the fitted pipeline needs a missing dependency
(e.g. torch for the tabular transformer).

<a id="finn.qor.estimator.QoREstimator.covers"></a>

#### covers

```python
def covers(features: pd.DataFrame) -> bool
```

Whether every categorical feature value of ``features`` occurred in the training
data (recorded in the metadata at fit time). Values outside the training categories
would be one-hot encoded as all-zeros, i.e. silently extrapolated; callers should
fall back to the analytical estimate instead. Always True for models without the
recorded categories (fitted with an older version).

<a id="finn.qor.estimator.QoREstimator.save"></a>

#### save

```python
def save(model_dir: str) -> tuple[str, str]
```

Store the fitted pipeline (pickle) and its metadata (JSON) in ``model_dir``.

<a id="finn.qor.estimator.QoREstimator.load"></a>

#### load

```python
@classmethod
def load(cls, model_dir: str, operator: str, target: str) -> "QoREstimator"
```

Load a model stored by :meth:`save`.

<a id="finn.qor.estimator.QoREstimator.available_models"></a>

#### available\_models

```python
@staticmethod
def available_models(model_dir: str) -> list[tuple[str, str]]
```

List ``(operator, target)`` pairs stored in ``model_dir`` (via their JSON sidecars).

<a id="finn.qor.estimator.SelectionResult"></a>

## SelectionResult Objects

```python
@dataclass
class SelectionResult()
```

Outcome of :func:`select_regressor`.

<a id="finn.qor.estimator.SelectionResult.best_name"></a>

#### best\_name

Name of the best regressor class.

<a id="finn.qor.estimator.SelectionResult.best_pipeline"></a>

#### best\_pipeline

Fitted best pipeline (fitted on all data by GridSearchCV's refit).

<a id="finn.qor.estimator.SelectionResult.best_score"></a>

#### best\_score

Mean cross-validated score of the best regressor/parameter set.

<a id="finn.qor.estimator.SelectionResult.scoring"></a>

#### scoring

Scoring name the selection was based on.

<a id="finn.qor.estimator.SelectionResult.scores"></a>

#### scores

One row per regressor: mean/std/min/max score of the best parameter set, mean/min/max of
the worst parameter set, fold-wise MAPE/MSE/RMSE, best params and grid size.

<a id="finn.qor.estimator.SelectionResult.sample_errors"></a>

#### sample\_errors

Per regressor: out-of-fold predictions and per-sample errors (columns y_true, y_pred,
abs_error, abs_pct_error [NaN for y_true == 0]).

<a id="finn.qor.estimator.SelectionResult.fold_scores"></a>

#### fold\_scores

Per regressor: fold scores of the best parameter set.

<a id="finn.qor.estimator.SelectionResult.cv_results"></a>

#### cv\_results

Per regressor: the complete GridSearchCV ``cv_results_`` (one row per parameter set).

<a id="finn.qor.estimator.select_regressor"></a>

#### select\_regressor

```python
def select_regressor(
    estimator: QoREstimator,
    df: pd.DataFrame,
    scoring: str | None = None,
    cv: int = 5,
    n_repeats: int = 1,
    n_jobs: int = -1,
    grid: list[tuple[type[BaseEstimator], dict[str, list[Any]]]] | None = None
) -> SelectionResult
```

Grid-search all regressors in ``grid`` and pick the best one by cross-validated score.

For each regressor, GridSearchCV tunes the hyperparameters with a RepeatedKFold split. The
best parameter set is additionally evaluated with fold-wise MAPE/MAE/MSE/RMSE and
out-of-fold per-sample errors, so that regressors can be compared beyond the primary
score, and its fit/predict wall times are recorded (cost vs. accuracy). Regressors that
fail are recorded with NaN scores instead of aborting the selection. Regressors may set
``preferred_n_jobs`` (e.g. 1 for PySR, whose Julia runtime must not be forked). The
winning pipeline is stored in ``estimator`` (with updated metadata) and returned. Samples
without a target value are ignored.

<a id="finn.qor.estimator.learning_curve"></a>

#### learning\_curve

```python
def learning_curve(
    estimator: QoREstimator,
    df: pd.DataFrame,
    fractions: list[float],
    scoring: str | None = None,
    cv: int = 5,
    n_repeats: int = 1,
    n_jobs: int = -1,
    test_size: float = 0.2,
    evaluation: str = "holdout",
    grid: list[tuple[type[BaseEstimator], dict[str, list[Any]]]] | None = None
) -> pd.DataFrame
```

Evaluate regressor performance as a function of the amount of training data.

The data is split once into train/test. For every fraction, a subset of the training data
of that size is drawn, every regressor in ``grid`` is tuned on it (GridSearchCV) and the
tuned model is scored either on the held-out test set (``evaluation="holdout"``) or on the
complete dataset (``evaluation="full_dataset"``, optimistic, but uses all data).

Returns a DataFrame indexed by fraction with one column per regressor (NaN where a
fraction had too few samples for the CV or the regressor failed).

<a id="finn.qor.evaluation"></a>

---

## finn.qor.evaluation

Plots and tables for evaluating empirical QoR estimators.

Used by the CI scripts in ``ci/qor/``; nothing in here is needed at build time. Figures are
always written to files (never shown), so the functions work headless.

This module must stay importable without FINN/QONNX or scikit-learn (pandas, numpy,
matplotlib and jinja2 for LaTeX export only), because the end2end report CI job does not
install scikit-learn.

<a id="finn.qor.evaluation.OPTYPE_CATEGORIES"></a>

#### OPTYPE\_CATEGORIES

Operator type categories (category -> substrings matched against node names/op types) used
to summarize per-layer resource reports of end2end builds.

<a id="finn.qor.evaluation.RESOURCE_ESTIMATORS"></a>

#### RESOURCE\_ESTIMATORS

Report prefixes (column name prefixes in the end2end DataFrame) of the resource estimators
that are compared against post-synthesis results.

<a id="finn.qor.evaluation.plot_regressor_comparison"></a>

#### plot\_regressor\_comparison

```python
def plot_regressor_comparison(result: "SelectionResult",
                              out_path: str) -> None
```

Bar chart of the cross-validated scores (best vs. worst parameter set, error bars =
min/max fold) and box plots of the out-of-fold per-sample absolute percentage and absolute
errors (the latter is the readable one for zero-inflated targets such as DSP/BRAM/URAM).

<a id="finn.qor.evaluation.plot_learning_curve"></a>

#### plot\_learning\_curve

```python
def plot_learning_curve(curve: pd.DataFrame, out_path: str) -> None
```

Line plot of score vs. fraction of training data, one line per regressor.

<a id="finn.qor.evaluation.ERROR_METRICS"></a>

#### ERROR\_METRICS

Metrics reported by :func:`error_metrics`, in table order

<a id="finn.qor.evaluation.error_metrics"></a>

#### error\_metrics

```python
def error_metrics(actual: pd.Series, predicted: pd.Series) -> dict[str, float]
```

RMSE, MAE, MAPE (excluding actual == 0), sample count and number of zero targets over
the jointly valid entries. MAPE is NaN if no target is nonzero (zero-inflated resources
such as DSP/URAM), so MAE is the metric to look at there.

<a id="finn.qor.evaluation.estimation_error_table"></a>

#### estimation\_error\_table

```python
def estimation_error_table(
        df: pd.DataFrame,
        actual_col: str,
        estimate_cols: dict[str, str],
        subsets: dict[str, pd.Series] | None = None) -> pd.DataFrame
```

Compare estimators (rows) on data subsets (columns) by RMSE, MAE and MAPE.

**Arguments**:

- `df` - Samples with actual and estimated values as columns.
- `actual_col` - Column holding the measured/synthesized reference value.
- `estimate_cols` - ``{estimator label: column}``; missing columns give NaN rows.
- `subsets` - ``{subset label: boolean mask}``; default is the whole DataFrame plus, if
  present, the HLS/RTL backends and unstructured-sparse samples of the
  microbenchmark database.
  
  Returns a DataFrame with a two-level column index ``(subset, metric)``.

<a id="finn.qor.evaluation.dataframe_to_markdown"></a>

#### dataframe\_to\_markdown

```python
def dataframe_to_markdown(df: pd.DataFrame, float_fmt: str = "{:.1f}") -> str
```

Render a DataFrame as a GitHub-flavoured Markdown table (no tabulate dependency).

<a id="finn.qor.evaluation.normalize_resources"></a>

#### normalize\_resources

```python
def normalize_resources(resources: dict[str, Any]) -> dict[str, float]
```

Return a per-layer resource dict with the key variants merged (see _aggregate_resources):
DSP48E/DSP58E* -> DSP, BRAM_18K -> BRAM, BRAM_36K -> 2 BRAM; non-numeric entries dropped.

<a id="finn.qor.evaluation.breakdown_resources"></a>

#### breakdown\_resources

```python
def breakdown_resources(
    report: dict[str, dict[str, Any]],
    categories: dict[str, list[str]] | None = None
) -> dict[str, dict[str, float]] | None
```

Summarize a per-layer resource report into operator categories.

``report`` maps node names (plus ``"total"`` or ``"(top)"``) to resource dicts, as in
``estimate_layer_resources.json`` or ``post_synth_resources.json``. Nodes whose name
contains none of the category patterns go to ``"Other"``. BRAM_36K counts as two BRAM_18K,
DSP variants are merged into ``DSP``.

Post-synthesis reports carry a ``"(top)"`` entry (whole design incl. shell and
cross-hierarchy optimizations) which is kept as ``"Top"``, while ``"Total"`` is always the
sum of the categories. Returns None if the report has neither ``"total"`` nor ``"(top)"``.

<a id="finn.qor.evaluation.plot_resource_breakdown"></a>

#### plot\_resource\_breakdown

```python
def plot_resource_breakdown(
        df: pd.DataFrame,
        out_path: str,
        prefix: str = MEASURED_RESOURCES,
        resources: tuple[str, ...] = ("LUT", "DSP", "BRAM", "URAM"),
        categories: dict[str, list[str]] | None = None) -> None
```

One row of bar charts per model: resources per operator category, annotated with the
share of the model total.

<a id="finn.qor.evaluation.plot_estimates_vs_measured"></a>

#### plot\_estimates\_vs\_measured

```python
def plot_estimates_vs_measured(
        df: pd.DataFrame,
        out_path: str,
        category: str = "Total",
        resources: tuple[str, ...] = ("LUT", "DSP", "BRAM"),
        estimators: dict[str, str] | None = None) -> None
```

Per model and resource: bars for the measured value and each estimator's estimate of one
operator category (default: the whole design).

<a id="finn.qor.evaluation.mean_relative_error_by_category"></a>

#### mean\_relative\_error\_by\_category

```python
def mean_relative_error_by_category(
        df: pd.DataFrame,
        resource: str,
        estimators: dict[str, str] | None = None,
        categories: dict[str, list[str]] | None = None) -> pd.DataFrame
```

Mean absolute relative error of each estimator (columns) per operator category (rows)
for one resource type, averaged over all models with a non-zero measured value.

<a id="finn.qor.evaluation.plot_mean_relative_error"></a>

#### plot\_mean\_relative\_error

```python
def plot_mean_relative_error(df: pd.DataFrame,
                             out_path: str,
                             resources: tuple[str,
                                              ...] = ("LUT", "DSP", "BRAM"),
                             estimators: dict[str, str] | None = None) -> None
```

Plot a grouped bar chart per resource type: mean relative estimation error per operator
category for each estimator.

<a id="finn.qor.evaluation.end2end_results_table"></a>

#### end2end\_results\_table

```python
def end2end_results_table(
        df: pd.DataFrame,
        categories: tuple[str, ...] = ("Total", "MVAU"),
        resource: str = "LUT",
        estimators: dict[str, str] | None = None,
        measured_power_col: str = "measured_power.avg_0V85_power",
        estimated_power_col: str = "estimate_power_empirical.Total.power",
        power_unit: str = "mW") -> pd.DataFrame
```

Per-model summary: measured resource and relative error of each estimator for the given
categories, plus measured and estimated power (in the unit of the measurement reports).
Two-level columns ``(group, quantity)``.

<a id="finn.qor.evaluation.symbolic_equation_markdown"></a>

#### symbolic\_equation\_markdown

```python
def symbolic_equation_markdown(equation: dict[str, Any]) -> str
```

Markdown rendering of a symbolic regression result (as stored in the model sidecar
under ``equation``): variables, sympy form, LaTeX and the Pareto front.

<a id="finn.qor.evaluation.write_symbolic_equation_tex"></a>

#### write\_symbolic\_equation\_tex

```python
def write_symbolic_equation_tex(equation: dict[str, Any],
                                out_path: str) -> None
```

Write the LaTeX form of a symbolic regression result (for inclusion in a paper).

<a id="finn.qor.evaluation.plot_pareto_front"></a>

#### plot\_pareto\_front

```python
def plot_pareto_front(equation: dict[str, Any], out_path: str) -> None
```

Loss vs. complexity of all expressions found by a symbolic regression run, with the
selected expression highlighted.

<a id="finn.core"></a>

---

## finn.qor.features

Per-operator feature specifications for empirical QoR estimation.

An :class:`OperatorFeatureSpec` is the single source of truth for which columns of the
microbenchmark database are used as regression features for a given operator. The same
column names must be produced when mapping a node of a FINN dataflow graph to features
(see ``finn.analysis.fpgadataflow.empirical_qor_estimation.node_features``), so that a
model fitted on the database can be applied to a model under construction.

Derived columns (datatype bitwidths, split [H, W] lists, ...) are computed by the pure
helper functions of this module on both sides, which keeps training and inference in sync.

This module must stay importable without FINN/QONNX (only pandas), because the CI job
that fits the models runs outside of the FINN environment.

<a id="finn.qor.features.DataTypeInfo"></a>

## DataTypeInfo Objects

```python
class DataTypeInfo(NamedTuple)
```

Numeric summary of a QONNX datatype name (indexable for backwards compatibility).

<a id="finn.qor.features.DataTypeInfo.kind"></a>

#### kind

One of ``"int"``, ``"float"``, ``"fixed"``, ``"scaledint"``.

<a id="finn.qor.features.parse_datatype"></a>

#### parse\_datatype

```python
def parse_datatype(name: str) -> DataTypeInfo
```

Return ``(bitwidth, signed, kind)`` for a QONNX datatype name such as ``"INT4"``.

Handles the datatypes that occur in microbenchmarks without importing QONNX; falls
back to ``qonnx.core.datatype.DataType`` for anything else if available.

<a id="finn.qor.features.datatype_features"></a>

#### datatype\_features

```python
def datatype_features(prefix: str,
                      name: str | None,
                      with_kind: bool = False) -> dict
```

Feature columns ``<prefix>_bitwidth``/``<prefix>_sign`` (and ``<prefix>_kind``) for a
datatype name. ``None`` (e.g. no activation) yields ``None`` values.

<a id="finn.qor.features.add_datatype_columns"></a>

#### add\_datatype\_columns

```python
def add_datatype_columns(df: pd.DataFrame,
                         col: str,
                         prefix: str,
                         with_kind: bool = False) -> pd.DataFrame
```

Add the :func:`datatype_features` columns derived from the datatype strings in ``col``.

<a id="finn.qor.features.split_ints"></a>

#### split\_ints

```python
def split_ints(df: pd.DataFrame, col: str, names: list[str]) -> pd.DataFrame
```

Split a column holding lists (e.g. ``[H, W]``) into one integer column per entry.

<a id="finn.qor.features.broadcast_kind"></a>

#### broadcast\_kind

```python
def broadcast_kind(rhs_shape: list, out_shape: list) -> str
```

Classify how a constant operand is broadcast against the output of an elementwise op:
``"scalar"`` (one element), ``"channel"`` (one value per last-axis element),
``"full"`` (one value per output element) or ``"other"``.

<a id="finn.qor.features.OperatorFeatureSpec"></a>

## OperatorFeatureSpec Objects

```python
@dataclass(frozen=True)
class OperatorFeatureSpec()
```

Feature definition for one operator type.

**Attributes**:

- `name` - Operator name, equal to the DUT name and the database subfolder (e.g. ``"mvau"``).
- `op_types` - FINN node op_types this spec applies to (e.g. ``("MVAU_hls", "MVAU_rtl")``).
- `feature_cols` - Columns used as regression features, must exist after
  :meth:`derive_db_columns` has been applied.
- `derive_db_columns` - Adds derived feature columns to a flattened database DataFrame.
- `drop_broken_runs` - Removes database rows known to contain invalid measurements.
- `irrelevant_param_cols` - ``params.*`` columns that do not influence the implementation
  (loop bounds such as the number of input vectors); dropped before deduplication.
- `dut_info_keys` - Keys the microbenchmark DUT writes to ``dut_info.json`` (documentation
  and test assertion; they appear as ``dut_info.<key>`` columns).

<a id="finn.qor.features.COMMON_DUT_INFO_KEYS"></a>

#### COMMON\_DUT\_INFO\_KEYS

dut_info keys every microbenchmark DUT writes (see finn.benchmarking.dut.microbench_base)

<a id="finn.qor.features.CLOCK_PERIOD_COL"></a>

#### CLOCK\_PERIOD\_COL

Clock period (ns) the design was synthesized for. HLS scheduling, retiming and placement
depend on it, so it is a feature of every operator, derived from the run parameter
``params.synth_clk_period_ns`` (recorded since the beginning: 10 ns until 2026-10, 5 ns
since); builds pass their configured period at inference time.

<a id="finn.qor.features.add_clock_period_column"></a>

#### add\_clock\_period\_column

```python
def add_clock_period_column(df: pd.DataFrame) -> pd.DataFrame
```

Derive :data:`CLOCK_PERIOD_COL` (float) from the run parameter, historical default.

<a id="finn.qor.features.with_clock_period"></a>

#### with\_clock\_period

```python
def with_clock_period(spec: "OperatorFeatureSpec") -> "OperatorFeatureSpec"
```

Return the spec with the clock period appended to its features (derived if missing).

<a id="finn.qor.features.SPECS"></a>

#### SPECS

All known operator feature specs, keyed by operator name.

<a id="finn.qor.features.spec_for_op_type"></a>

#### spec\_for\_op\_type

```python
def spec_for_op_type(op_type: str) -> OperatorFeatureSpec | None
```

Return the spec covering a FINN node op_type, or None if the operator is unsupported.

<a id="finn.qor.models.tabpfn"></a>

---

## finn.qor.model\_set

Sets of fitted QoR models (one directory of stored estimators), addressable by node op_type.

Lives in ``finn.qor`` (no FINN/QONNX imports) so that the CI evaluation scripts can load
model sets without a FINN installation; the empirical estimation analysis re-exports it.

<a id="finn.qor.model_set.NODE_FEATURES_REPORT"></a>

#### NODE\_FEATURES\_REPORT

Basename of the per-node feature report a build writes next to its estimate reports

<a id="finn.qor.model_set.QoRModelSet"></a>

## QoRModelSet Objects

```python
class QoRModelSet()
```

All fitted QoR estimators found in a model directory, addressable by node op_type.

<a id="finn.qor.model_set.QoRModelSet.__init__"></a>

#### \_\_init\_\_

```python
def __init__(estimators: list[QoREstimator] | None = None,
             model_dir: str = "") -> None
```

Index the given estimators by operator name and target column.

<a id="finn.qor.model_set.QoRModelSet.load"></a>

#### load

```python
@classmethod
def load(cls, model_dir: str) -> "QoRModelSet"
```

Load every model with a JSON sidecar in ``model_dir`` (models whose runtime
dependencies are missing are skipped with a warning).

<a id="finn.qor.model_set.QoRModelSet.load_from_env"></a>

#### load\_from\_env

```python
@classmethod
def load_from_env(cls) -> "QoRModelSet | None"
```

Load models from ``$FINN_QOR_MODEL_DIR``; None if unset, missing or empty.

<a id="finn.qor.model_set.QoRModelSet.__len__"></a>

#### \_\_len\_\_

```python
def __len__() -> int
```

Return the number of loaded estimators (over all operators and targets).

<a id="finn.qor.model_set.QoRModelSet.get"></a>

#### get

```python
def get(op_type: str, target: str) -> QoREstimator | None
```

Estimator for a node op_type and target column, or None if not available.

<a id="finn.qor.model_set.NODE_FEATURES_REPORT"></a>

#### NODE\_FEATURES\_REPORT

Basename of the per-node feature report a build writes next to its estimate reports

<a id="finn.qor"></a>

---

## finn.qor.models

Additional regression models for the QoR estimators (beyond the scikit-learn tree zoo).

All models are scikit-learn compatible estimators, so they drop into the existing
preprocessing pipeline, GridSearchCV selection and pickle persistence unchanged:

* :class:`LogTargetHGBRegressor`, :class:`LogTargetMLPRegressor` - always available.
* :class:`TabTransformerRegressor` - FT-Transformer style tabular transformer (needs torch).
* :class:`SymbolicRegressor` - PySR symbolic regression (needs pysr + Julia to fit, only
  sympy to predict).
* :class:`TabPFNRegressor` - pre-trained TabPFN foundation model (needs tabpfn + torch and
  staged weights).

:func:`optional_regressor_grid` lists the grid entries whose runtime dependencies are
importable (checked via ``importlib.util.find_spec`` so that merely listing the grid never
triggers PySR's Julia installation).

<a id="finn.qor.models.OPTIONAL_DEPENDENCIES"></a>

#### OPTIONAL\_DEPENDENCIES

Regressor name -> python modules it needs at fit time

<a id="finn.qor.models.dependency_status"></a>

#### dependency\_status

```python
def dependency_status() -> dict[str, str | None]
```

Per optional regressor: None if all dependencies are importable, else the reason.

<a id="finn.qor.models.optional_regressor_grid"></a>

#### optional\_regressor\_grid

```python
def optional_regressor_grid(
        quick: bool = False) -> list[tuple[type, dict[str, list[Any]]]]
```

Grid entries of the additional models whose dependencies are available.

<a id="finn.qor.models.symbolic"></a>

---

## finn.qor.models.\_torch\_impl

PyTorch implementation details of :class:`finn.qor.models.transformer.TabTransformerRegressor`.

Imported lazily, so that the rest of :mod:`finn.qor` stays importable without torch.

<a id="finn.qor.models._torch_impl.FTTransformer"></a>

## FTTransformer Objects

```python
class FTTransformer(nn.Module)
```

Feature-tokenizer transformer for tabular regression (Gorishniy et al., 2021): every
input column becomes one token via its own linear embedding, a CLS token is prepended,
the sequence goes through a pre-norm transformer encoder and the CLS (or mean) token is
mapped to the scalar output.

<a id="finn.qor.models._torch_impl.FTTransformer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(n_features: int, d_model: int, n_layers: int, n_heads: int,
             ffn_mult: int, dropout: float, pooling: str) -> None
```

Build the feature tokenizer, transformer encoder and regression head.

<a id="finn.qor.models._torch_impl.FTTransformer.forward"></a>

#### forward

```python
def forward(x: torch.Tensor) -> torch.Tensor
```

Predict one value per row of ``x`` (batch, n_features).

<a id="finn.qor.models._torch_impl.build_module"></a>

#### build\_module

```python
def build_module(n_features: int, hp: dict) -> FTTransformer
```

Construct an FTTransformer from the hyperparameter dict.

<a id="finn.qor.models._torch_impl.train"></a>

#### train

```python
def train(x: np.ndarray,
          y: np.ndarray,
          x_val: np.ndarray,
          y_val: np.ndarray,
          hp: dict,
          seed: int,
          threads: int,
          verbose: int = 0) -> tuple[dict, dict]
```

Train on (x, y) with early stopping on (x_val, y_val); returns the best state_dict
(as numpy arrays) and training info.

<a id="finn.qor.models._torch_impl.load_module"></a>

#### load\_module

```python
def load_module(n_features: int, hp: dict, state: dict) -> FTTransformer
```

Rebuild a module from hyperparameters and a numpy state dict.

<a id="finn.qor.models._torch_impl.predict"></a>

#### predict

```python
def predict(model: FTTransformer, x: np.ndarray, threads: int) -> np.ndarray
```

Predict ``x`` with the fitted model.

<a id="finn.qor.models.sklearn_extras"></a>

---

## finn.qor.models.sklearn\_extras

Small scikit-learn building blocks for the QoR model zoo.

* :func:`log1p_float` / :func:`signed_log1p` - picklable transforms for log-scaled inputs and
  targets (resource counts span several orders of magnitude, and minimizing the squared error
  in log space approximates minimizing the relative error the LUT models are selected by).
* :class:`LogTargetHGBRegressor` / :class:`LogTargetMLPRegressor` - gradient boosting and a
  tuned multi-layer perceptron fitted on the log-transformed target.

Only depends on numpy and scikit-learn.

<a id="finn.qor.models.sklearn_extras.log1p_float"></a>

#### log1p\_float

```python
def log1p_float(x: Any) -> np.ndarray
```

``log1p`` of the (non-negative) input as float64; module-level so that pipelines using
it pickle, and explicit about the dtype (bool/int mixes would otherwise degrade).

<a id="finn.qor.models.sklearn_extras.signed_log1p"></a>

#### signed\_log1p

```python
def signed_log1p(y: Any) -> np.ndarray
```

Sign-preserving ``log1p`` (``sign(y) * log1p(|y|)``), defined for any real target.

<a id="finn.qor.models.sklearn_extras.signed_expm1"></a>

#### signed\_expm1

```python
def signed_expm1(y: Any) -> np.ndarray
```

Inverse of :func:`signed_log1p`.

<a id="finn.qor.models.sklearn_extras.LogTargetRegressor"></a>

## LogTargetRegressor Objects

```python
class LogTargetRegressor(TransformedTargetRegressor)
```

Regressor fitted on the sign-preserving log of the target (predictions are mapped
back). ``regressor`` defaults to :class:`HistGradientBoostingRegressor`.

<a id="finn.qor.models.sklearn_extras.LogTargetRegressor.__init__"></a>

#### \_\_init\_\_

```python
def __init__(regressor: BaseEstimator | None = None,
             func: Callable[[Any], np.ndarray] = signed_log1p,
             inverse_func: Callable[[Any], np.ndarray] = signed_expm1) -> None
```

Wrap ``regressor`` with the log1p/expm1 target transform.

<a id="finn.qor.models.sklearn_extras.LogTargetHGBRegressor"></a>

## LogTargetHGBRegressor Objects

```python
class LogTargetHGBRegressor(LogTargetRegressor)
```

Histogram gradient boosting on the log target.

<a id="finn.qor.models.sklearn_extras.LogTargetMLPRegressor"></a>

## LogTargetMLPRegressor Objects

```python
class LogTargetMLPRegressor(LogTargetRegressor)
```

Multi-layer perceptron (early stopping) on the log target; the inputs are expected to
be standardized by the pipeline's preprocessor.

<a id="finn.qor.database"></a>

---

## finn.qor.models.symbolic

Symbolic regression (PySR) as a scikit-learn estimator with Julia-free inference.

Fitting runs PySR (Julia backend) and keeps only the selected expression as a sympy
``srepr`` string plus the Pareto front of the run. Prediction evaluates the expression with
``sympy.lambdify`` (numpy), so a fitted model needs neither PySR nor Julia, and the pickle
contains no Julia state. One-hot encoded categorical features enter as 0/1 variables; feed
raw (unscaled) numeric features so that the formula is in feature units.

Only sympy is required at inference; ``pysr`` (2.x API) at fit time.

<a id="finn.qor.models.symbolic.pysr_available"></a>

#### pysr\_available

```python
def pysr_available() -> bool
```

Whether pysr is importable (checked via find_spec, never importing it).

<a id="finn.qor.models.symbolic.sympy_available"></a>

#### sympy\_available

```python
def sympy_available() -> bool
```

Whether sympy is importable.

<a id="finn.qor.models.symbolic.CUSTOM_UNARY_OPERATORS"></a>

#### CUSTOM\_UNARY\_OPERATORS

Unary operators that SymbolicRegression.jl does not provide itself: name -> (Julia
definition handed to PySR, sympy construction for exporting the fitted expression).

<a id="finn.qor.models.symbolic.translate_operators"></a>

#### translate\_operators

```python
def translate_operators(
        names: Iterable[str]) -> tuple[list[str], dict[str, Any]]
```

Map operator names to what PySR expects: built-in names unchanged, custom ones as a
Julia definition plus their ``extra_sympy_mappings`` entry.

<a id="finn.qor.models.symbolic.plain_srepr"></a>

#### plain\_srepr

```python
def plain_srepr(text: str) -> str
```

``srepr`` text with numpy string literals turned into plain ones. PySR names its
features with a numpy string array, so the symbols' ``srepr`` contains
``Symbol(np.str_('x7'))``, which ``sympify`` cannot parse back (and sympy's symbol cache
keeps returning the numpy-named instance for ``Symbol('x7')``).

<a id="finn.qor.models.symbolic.sanitize_feature_names"></a>

#### sanitize\_feature\_names

```python
def sanitize_feature_names(names: Iterable[Any]) -> list[str]
```

Turn pipeline feature names (``num__params.mw``, ``cat__params.backend_hls``) into
unique python identifiers (``mw``, ``backend_hls``).

<a id="finn.qor.models.symbolic.rename_expression"></a>

#### rename\_expression

```python
def rename_expression(expr: Any, names: list[str]) -> Any
```

Replace the positional symbols ``x0..xN`` of a PySR expression by ``names``.

<a id="finn.qor.models.symbolic.unscale_expression"></a>

#### unscale\_expression

```python
def unscale_expression(expr: Any, names: list[str], means: Iterable[float],
                       scales: Iterable[float]) -> Any
```

Substitute standardized variables ``(name - mean) / scale`` so that an expression fitted
on scaled inputs is stated in raw feature units.

<a id="finn.qor.models.symbolic.SymbolicRegressor"></a>

## SymbolicRegressor Objects

```python
class SymbolicRegressor(BaseEstimator, RegressorMixin)
```

PySR symbolic regression; see the module docstring.

``relative_weights`` weights samples by ``1 / max(|y|, eps)^2`` so that the fit
approximates minimizing the relative error (the LUT models' selection criterion) while the
formula stays in target units. ``deterministic=True`` forces serial execution.

<a id="finn.qor.models.symbolic.SymbolicRegressor.preferred_n_jobs"></a>

#### preferred\_n\_jobs

never fork the Julia runtime into loky workers

<a id="finn.qor.models.symbolic.SymbolicRegressor.__init__"></a>

#### \_\_init\_\_

```python
def __init__(niterations: int = 60,
             binary_operators: tuple[str, ...] = ("+", "-", "*", "/"),
             unary_operators: tuple[str, ...] = ("square", "ceil"),
             maxsize: int = 30,
             populations: int = 15,
             population_size: int = 33,
             constraints: dict[str, Any] | None = None,
             nested_constraints: dict[str, Any] | None = None,
             complexity_of_operators: dict[str, int] | None = None,
             model_selection: str = "best",
             elementwise_loss: str | None = None,
             relative_weights: bool = True,
             timeout_in_seconds: float | None = None,
             deterministic: bool = True,
             parallelism: str = "serial",
             procs: int | None = None,
             precision: int = 32,
             batching: bool | str = "auto",
             output_directory: str | None = None,
             random_state: int = RANDOM_STATE,
             verbosity: int = 0) -> None
```

Store the hyperparameters (sklearn convention: no validation here).

<a id="finn.qor.models.symbolic.SymbolicRegressor.check_runtime"></a>

#### check\_runtime

```python
def check_runtime() -> None
```

Raise ImportError if sympy (needed for prediction) is not installed.

<a id="finn.qor.models.symbolic.SymbolicRegressor.sympy"></a>

#### sympy

```python
def sympy() -> Any
```

Return the selected expression as a sympy object (symbols ``x0..xN``).

<a id="finn.qor.models.symbolic.SymbolicRegressor.latex"></a>

#### latex

```python
def latex(names: list[str] | None = None) -> str
```

LaTeX form of the expression (optionally with renamed variables).

<a id="finn.qor.models.symbolic.SymbolicRegressor.fit"></a>

#### fit

```python
def fit(X: Any, y: Any) -> "SymbolicRegressor"
```

Fit the model on ``X``/``y`` (see the class docstring).

<a id="finn.qor.models.symbolic.SymbolicRegressor.predict"></a>

#### predict

```python
def predict(X: Any) -> np.ndarray
```

Predict ``X`` with the fitted model.

<a id="finn.qor.models.symbolic.SymbolicRegressor.__sklearn_tags__"></a>

#### \_\_sklearn\_tags\_\_

```python
def __sklearn_tags__() -> Tags
```

Sklearn estimator tags (regressor, sparse input accepted).

<a id="finn.qor.models.symbolic.SymbolicRegressor.__getstate__"></a>

#### \_\_getstate\_\_

```python
def __getstate__() -> dict[str, Any]
```

Pickle without the cached runtime objects.

<a id="finn.qor.models.symbolic.SymbolicRegressor.__setstate__"></a>

#### \_\_setstate\_\_

```python
def __setstate__(state: dict[str, Any]) -> None
```

Restore the state; runtime objects are rebuilt lazily.

<a id="finn.qor.models.transformer"></a>

---

## finn.qor.models.tabpfn

Pre-trained TabPFN tabular foundation model as a scikit-learn regressor for the QoR zoo.

TabPFN (Prior Labs) is a transformer pre-trained on synthetic tabular tasks: there is no
training, ``fit`` only stores the training rows as the in-context examples and ``predict``
runs one forward pass over context plus query rows. :class:`TabPFNRegressor` wraps
``tabpfn.TabPFNRegressor`` so that it drops into the QoR pipeline, GridSearchCV selection
and pickle persistence:

* ``tabpfn`` and ``torch`` are imported lazily; :func:`finn.qor.models.dependency_status`
  reports the class as unavailable without them, so the default fitting job never needs them.
* The weights are never downloaded (that needs a Prior Labs account and license acceptance):
  ``model_path`` must name a staged checkpoint, either as a path or as a bare file name that
  is resolved against ``$TABPFN_MODEL_CACHE_DIR`` (the package's own cache directory
  setting). The default is the TabPFN-3.5 checkpoint file name.
* Categorical columns should reach TabPFN ordinal-encoded with their positions in
  ``categorical_features_indices`` (Prior Labs discourages one-hot encoding and scaling);
  the grid entry in :mod:`finn.qor.models` replaces the pipeline's preprocessors
  accordingly and :meth:`finn.qor.estimator.QoREstimator.build_pipeline` fills in the
  positions.
* The pickle holds the hyperparameters and the training context as numpy arrays, not the
  876 MB of weights: after unpickling, the first ``predict`` re-fits the TabPFN estimator
  from the stored context with ``fit_mode="fit_with_cache"`` (the context is encoded once,
  single-row predictions then cost tens of milliseconds instead of a full forward pass).

<a id="finn.qor.models.tabpfn.DEFAULT_MODEL_FILE"></a>

#### DEFAULT\_MODEL\_FILE

File name of the TabPFN-3.5 checkpoint (as distributed by Prior Labs).

<a id="finn.qor.models.tabpfn.MODEL_CACHE_DIR_ENV_VAR"></a>

#### MODEL\_CACHE\_DIR\_ENV\_VAR

Environment variable of the tabpfn package that points to the directory with the weights.

<a id="finn.qor.models.tabpfn.tabpfn_available"></a>

#### tabpfn\_available

```python
def tabpfn_available() -> bool
```

Whether tabpfn and torch are importable (checked via find_spec).

<a id="finn.qor.models.tabpfn.model_cache_dir"></a>

#### model\_cache\_dir

```python
def model_cache_dir() -> Path | None
```

Return the weights directory configured via ``$TABPFN_MODEL_CACHE_DIR``, if any.

<a id="finn.qor.models.tabpfn.resolve_model_path"></a>

#### resolve\_model\_path

```python
def resolve_model_path(model_path: str = DEFAULT_MODEL_FILE) -> Path | None
```

Absolute path of a staged checkpoint, or None if it does not exist.

Mirrors the package's rule for bare file names (current directory first, then the cache
directory); explicit paths are taken as they are. Never triggers a download.

<a id="finn.qor.models.tabpfn.weights_available"></a>

#### weights\_available

```python
def weights_available(model_path: str = DEFAULT_MODEL_FILE) -> bool
```

Whether the checkpoint can be found without downloading it.

<a id="finn.qor.models.tabpfn.resolve_device"></a>

#### resolve\_device

```python
def resolve_device(device: str = "auto") -> str
```

``"auto"`` picks CUDA if torch sees a GPU, otherwise the CPU.

<a id="finn.qor.models.tabpfn.TabPFNRegressor"></a>

## TabPFNRegressor Objects

```python
class TabPFNRegressor(BaseEstimator, RegressorMixin)
```

Pre-trained TabPFN regressor; see the module docstring.

``n_estimators`` is the size of TabPFN's internal ensemble (forward passes over
differently preprocessed views of the data; cost grows linearly). ``target_transform``
(``"none"`` or ``"log1p"``) is applied before the data become the context (TabPFN
standardizes the target itself, but its output distribution cannot leave the context's
target range, so the transform changes what it can represent). ``device`` ``"auto"``
uses CUDA when available; ``torch_threads`` limits the CPU intra-op threads (None keeps
torch's default). ``categorical_features_indices`` are the column positions TabPFN
treats as categorical (filled in by the QoR pipeline builder). ``fit_mode`` is passed to
TabPFN at fit time, ``reload_fit_mode`` when a pickled estimator re-fits itself from
the stored context.

<a id="finn.qor.models.tabpfn.TabPFNRegressor.preferred_n_jobs"></a>

#### preferred\_n\_jobs

hint for the model selection: serial (every worker would load the weights again)

<a id="finn.qor.models.tabpfn.TabPFNRegressor.single_predict_repeats"></a>

#### single\_predict\_repeats

hint for the latency measurement of the selection: a single prediction re-encodes the
whole context in the default fit mode (seconds on a CPU), so fewer repetitions

<a id="finn.qor.models.tabpfn.TabPFNRegressor.__init__"></a>

#### \_\_init\_\_

```python
def __init__(n_estimators: int = 8,
             target_transform: str = "log1p",
             model_path: str = DEFAULT_MODEL_FILE,
             device: str = "auto",
             torch_threads: int | None = None,
             categorical_features_indices: Sequence[int] | None = None,
             inference_precision: Any = "auto",
             fit_mode: str = "fit_preprocessors",
             reload_fit_mode: str = "fit_with_cache",
             ignore_pretraining_limits: bool = True,
             random_state: int = RANDOM_STATE) -> None
```

Store the hyperparameters (sklearn convention: no validation here).

<a id="finn.qor.models.tabpfn.TabPFNRegressor.check_runtime"></a>

#### check\_runtime

```python
def check_runtime() -> None
```

Raise ImportError if tabpfn/torch are not installed or the weights are not staged
(both are needed to predict, as the weights are not part of the pickle).

<a id="finn.qor.models.tabpfn.TabPFNRegressor.fit"></a>

#### fit

```python
def fit(X: Any, y: Any) -> "TabPFNRegressor"
```

Store ``X``/``y`` as the in-context examples and encode them with TabPFN.

<a id="finn.qor.models.tabpfn.TabPFNRegressor.predict"></a>

#### predict

```python
def predict(X: Any) -> np.ndarray
```

Predict ``X`` (mean of TabPFN's predictive distribution, target transform
inverted); a pickled estimator re-fits itself from the stored context first.

<a id="finn.qor.models.tabpfn.TabPFNRegressor.__sklearn_tags__"></a>

#### \_\_sklearn\_tags\_\_

```python
def __sklearn_tags__() -> Tags
```

Sklearn estimator tags (regressor, sparse input accepted).

<a id="finn.qor.models.tabpfn.TabPFNRegressor.__getstate__"></a>

#### \_\_getstate\_\_

```python
def __getstate__() -> dict[str, Any]
```

Pickle the hyperparameters and the context (the TabPFN estimator is not in
``__dict__``).

<a id="finn.qor.models.tabpfn.TabPFNRegressor.__setstate__"></a>

#### \_\_setstate\_\_

```python
def __setstate__(state: dict[str, Any]) -> None
```

Restore the state; the TabPFN estimator is rebuilt on the first prediction.

<a id="finn.qor.models"></a>

---

## finn.qor.models.transformer

Tabular transformer regressor (FT-Transformer style) as a scikit-learn estimator.

The estimator consumes the preprocessed feature matrix of the QoR pipeline (standardized
numeric columns and one-hot encoded categorical columns) and embeds every column as one
token. torch is imported lazily in ``fit``/``predict`` only; the pickled state holds the
hyperparameters and the weights as numpy arrays, so models load on CPU-only machines and the
pickle does not depend on the torch version.

<a id="finn.qor.models.transformer.torch_available"></a>

#### torch\_available

```python
def torch_available() -> bool
```

Whether torch is importable (checked via find_spec).

<a id="finn.qor.models.transformer.TabTransformerRegressor"></a>

## TabTransformerRegressor Objects

```python
class TabTransformerRegressor(BaseEstimator, RegressorMixin)
```

Feature-tokenizer transformer for tabular regression.

Parameters mirror the usual training knobs; ``target_transform`` (``"none"``, ``"log1p"``
or ``"standardize"``) is applied to the target before training. ``torch_threads`` limits
the intra-op threads so that GridSearchCV's process parallelism does not oversubscribe
the CPU.

<a id="finn.qor.models.transformer.TabTransformerRegressor.preferred_n_jobs"></a>

#### preferred\_n\_jobs

hint for the model selection: use the caller's n_jobs

<a id="finn.qor.models.transformer.TabTransformerRegressor.__init__"></a>

#### \_\_init\_\_

```python
def __init__(d_model: int = 32,
             n_layers: int = 2,
             n_heads: int = 4,
             ffn_mult: int = 2,
             dropout: float = 0.1,
             pooling: str = "cls",
             target_transform: str = "log1p",
             loss: str = "mse",
             lr: float = 1e-3,
             weight_decay: float = 1e-4,
             batch_size: int = 128,
             max_epochs: int = 300,
             patience: int = 30,
             validation_fraction: float = 0.1,
             lr_patience: int = 10,
             lr_factor: float = 0.5,
             torch_threads: int = 1,
             random_state: int = RANDOM_STATE,
             verbose: int = 0) -> None
```

Store the hyperparameters (sklearn convention: no validation here).

<a id="finn.qor.models.transformer.TabTransformerRegressor.check_runtime"></a>

#### check\_runtime

```python
def check_runtime() -> None
```

Raise ImportError if torch is not installed.

<a id="finn.qor.models.transformer.TabTransformerRegressor.fit"></a>

#### fit

```python
def fit(X: Any, y: Any) -> "TabTransformerRegressor"
```

Fit the model on ``X``/``y`` (see the class docstring).

<a id="finn.qor.models.transformer.TabTransformerRegressor.predict"></a>

#### predict

```python
def predict(X: Any) -> np.ndarray
```

Predict ``X`` with the fitted model.

<a id="finn.qor.models.transformer.TabTransformerRegressor.__sklearn_tags__"></a>

#### \_\_sklearn\_tags\_\_

```python
def __sklearn_tags__() -> Tags
```

Sklearn estimator tags (regressor, sparse input accepted).

<a id="finn.qor.models.transformer.TabTransformerRegressor.__getstate__"></a>

#### \_\_getstate\_\_

```python
def __getstate__() -> dict[str, Any]
```

Pickle without the cached runtime objects.

<a id="finn.qor.models.transformer.TabTransformerRegressor.__setstate__"></a>

#### \_\_setstate\_\_

```python
def __setstate__(state: dict[str, Any]) -> None
```

Restore the state; runtime objects are rebuilt lazily.

<a id="finn.qor.models._torch_impl"></a>

---

## finn.qor.params\_key

Canonical identity of a microbenchmark run: its parameter set.

The result database is deduplicated on all ``params.*`` values and the random sampler skips
configurations that already exist, so both must agree on how a parameter set is turned into
a key. This module is the shared definition. It also offers a stdlib-only reader of the
database JSON files for the sampler, which runs on the cluster without pandas.

<a id="finn.qor.params_key.IRRELEVANT_PARAMS"></a>

#### IRRELEVANT\_PARAMS

Run parameters that never influence the implementation (infrastructure switches).

<a id="finn.qor.params_key.irrelevant_param_cols"></a>

#### irrelevant\_param\_cols

```python
def irrelevant_param_cols() -> list[str]
```

:data:`IRRELEVANT_PARAMS` as flattened database column names.

<a id="finn.qor.params_key.make_hashable"></a>

#### make\_hashable

```python
def make_hashable(obj: Any) -> Any
```

Recursively convert lists/dicts to tuples so the result is hashable.

<a id="finn.qor.params_key.params_key"></a>

#### params\_key

```python
def params_key(params: dict,
               keys: Iterable[str] | None = None,
               ignore: Iterable[str] = IRRELEVANT_PARAMS) -> tuple
```

Hashable key of a parameter set: sorted ``(name, value)`` pairs over ``keys``
(default: all keys of ``params``) minus ``ignore``. Missing keys count as ``None``.

<a id="finn.qor.params_key.iter_database_runs"></a>

#### iter\_database\_runs

```python
def iter_database_runs(database_path: str,
                       operator: str) -> Iterator[tuple[dict, dict]]
```

Yield ``(file metadata, run)`` for every run of an operator in the database
(``<database>/<operator>/*.json``); nothing if the operator folder does not exist.

<a id="finn.qor.params_key.run_status"></a>

#### run\_status

```python
def run_status(run: dict) -> str | None
```

Status (``ok``/``skipped``/``failed``) recorded for a database run.

<a id="finn.qor.params_key.existing_param_keys"></a>

#### existing\_param\_keys

```python
def existing_param_keys(
        database_path: str,
        operator: str,
        keys: Iterable[str],
        statuses: Iterable[str] | None = ("ok", ),
        ignore: Iterable[str] = IRRELEVANT_PARAMS) -> tuple[set[tuple], dict]
```

Keys (see :func:`params_key`, projected onto ``keys``) of all database runs of an
operator whose status is in ``statuses`` (None = any status). Returns the set and a
stats dict (files, runs, keys).

<a id="finn.qor.features"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*