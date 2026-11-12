This page contains the complete API reference for all modules in the `finn.qor` package.

## Table of Contents

- [finn.qor](#finnqor)
- [finn.qor.database](#finnqordatabase)
- [finn.qor.estimator](#finnqorestimator)
- [finn.qor.evaluation](#finnqorevaluation)
- [finn.qor.features](#finnqorfeatures)

---

## finn.qor

Empirical (learned) QoR estimation from the CI microbenchmark database.

<a id="finn.util.platforms"></a>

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
with a value is used. The target is the PL/PS core rail (0V85): collect.py currently logs
its average over all iterations in mW (avg_0V85_power), older runs stored it in W
(power_pl_ps_load). The total board power would be avg_total_power resp. power_total_load.

<a id="finn.qor.database.POWER_TARGET_COL"></a>

#### POWER\_TARGET\_COL

Name of the derived power target column.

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

<a id="finn.qor.database.make_hashable"></a>

#### make\_hashable

```python
def make_hashable(obj: Any) -> Any
```

Recursively convert lists/dicts to tuples so the result is hashable.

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
                        out_col: str = POWER_TARGET_COL) -> pd.DataFrame
```

Add a power target column in mW: measured power minus the (minimum observed) baseline.

For every run the first of ``power_cols`` (default :data:`POWER_COLS`) that has a value is
used, scaled to mW, so that runs recorded with different report schemas are combined. The
smallest measured value is treated as the static/baseline power of the platform; a small
offset keeps the target strictly positive so relative error metrics stay defined. Runs
without any measurement keep NaN in the target column and are ignored when fitting. If
none of the columns exists, the DataFrame is returned unchanged with a warning.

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
        **column_filters: Any) -> tuple[pd.DataFrame, LoadStats]
```

Load, filter and deduplicate the microbenchmark runs of one operator.

Processing order:
    1. flatten all runs (nested dicts become dot-separated columns),
    2. drop irrelevant parameter columns,
    3. apply commit/pipeline include/exclude lists (commits match by prefix, so short
       hashes work) and arbitrary ``column == value`` filters from ``column_filters``,
    4. drop skipped/failed runs and runs the operator spec marks as broken,
    5. keep only the newest run for each unique combination of all ``params.*`` columns,
    6. derive the feature columns of the spec and (if ``derive_power``) the power target,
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

<a id="finn.qor.estimator.REGRESSOR_GRID"></a>

#### REGRESSOR\_GRID

Regressor classes and their hyperparameter grids for model selection.
Linear models, SVR and MLPs were evaluated during development and perform poorly for
this use case, so they are not included.

<a id="finn.qor.estimator.REGRESSOR_GRID_QUICK"></a>

#### REGRESSOR\_GRID\_QUICK

Strongly reduced grid for smoke tests and quick experiments.

<a id="finn.qor.estimator.default_scoring"></a>

#### default\_scoring

```python
def default_scoring(target: str) -> str
```

Scoring used for model selection: relative error for resources, R^2 for power.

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

Feature columns of the operator spec, in the order fed to the pipeline.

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
best parameter set is additionally evaluated with fold-wise MAPE/MSE/RMSE and out-of-fold
per-sample errors, so that regressors can be compared beyond the primary score. Regressors
that fail are recorded with NaN scores instead of aborting the selection. The winning
pipeline is stored in ``estimator`` (with updated metadata) and returned. Samples without
a target value are ignored.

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
min/max fold) and box plot of the out-of-fold per-sample absolute percentage errors.

<a id="finn.qor.evaluation.plot_learning_curve"></a>

#### plot\_learning\_curve

```python
def plot_learning_curve(curve: pd.DataFrame, out_path: str) -> None
```

Line plot of score vs. fraction of training data, one line per regressor.

<a id="finn.qor.evaluation.error_metrics"></a>

#### error\_metrics

```python
def error_metrics(actual: pd.Series, predicted: pd.Series) -> dict[str, float]
```

RMSE, MAPE (excluding actual == 0) and sample count over the jointly valid entries.

<a id="finn.qor.evaluation.estimation_error_table"></a>

#### estimation\_error\_table

```python
def estimation_error_table(
        df: pd.DataFrame,
        actual_col: str,
        estimate_cols: dict[str, str],
        subsets: dict[str, pd.Series] | None = None) -> pd.DataFrame
```

Compare estimators (rows) on data subsets (columns) by RMSE and MAPE.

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

<a id="finn.qor.features"></a>

---

## finn.qor.features

Per-operator feature specifications for empirical QoR estimation.

An :class:`OperatorFeatureSpec` is the single source of truth for which columns of the
microbenchmark database are used as regression features for a given operator. The same
column names must be produced when mapping a node of a FINN dataflow graph to features
(see ``finn.analysis.fpgadataflow.empirical_qor_estimation.node_features``), so that a
model fitted on the database can be applied to a model under construction.

This module must stay importable without FINN/QONNX (only pandas), because the CI job
that fits the models runs outside of the FINN environment.

<a id="finn.qor.features.parse_datatype"></a>

#### parse\_datatype

```python
def parse_datatype(name: str) -> tuple[int, bool]
```

Return ``(bitwidth, signed)`` for a QONNX datatype name such as ``"INT4"``.

Handles the integer-like datatypes that occur in microbenchmarks without importing
QONNX; falls back to ``qonnx.core.datatype.DataType`` for anything else if available.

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

<a id="finn.qor.features.SPECS"></a>

#### SPECS

All known operator feature specs, keyed by operator name.

<a id="finn.qor.features.spec_for_op_type"></a>

#### spec\_for\_op\_type

```python
def spec_for_op_type(op_type: str) -> OperatorFeatureSpec | None
```

Return the spec covering a FINN node op_type, or None if the operator is unsupported.

<a id="finn.qor"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*