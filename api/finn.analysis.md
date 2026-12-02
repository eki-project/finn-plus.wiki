This page contains the complete API reference for all modules in the `finn.analysis` package.

## Table of Contents

- [finn.analysis.fpgadataflow.dataflow\_performance](#finnanalysisfpgadataflowdataflow_performance)
- [finn.analysis.fpgadataflow.empirical\_qor\_estimation](#finnanalysisfpgadataflowempirical_qor_estimation)
- [finn.analysis.fpgadataflow.exp\_cycles\_per\_layer](#finnanalysisfpgadataflowexp_cycles_per_layer)
- [finn.analysis.fpgadataflow.fifo\_transaction\_counts](#finnanalysisfpgadataflowfifo_transaction_counts)
- [finn.analysis.fpgadataflow.floorplan\_params](#finnanalysisfpgadataflowfloorplan_params)
- [finn.analysis.fpgadataflow.folding\_violations](#finnanalysisfpgadataflowfolding_violations)
- [finn.analysis.fpgadataflow.hls\_synth\_res\_estimation](#finnanalysisfpgadataflowhls_synth_res_estimation)
- [finn.analysis.fpgadataflow.op\_and\_param\_counts](#finnanalysisfpgadataflowop_and_param_counts)
- [finn.analysis.fpgadataflow.partitioning](#finnanalysisfpgadataflowpartitioning)
- [finn.analysis.fpgadataflow.post\_synth\_res](#finnanalysisfpgadataflowpost_synth_res)
- [finn.analysis.fpgadataflow.res\_estimation](#finnanalysisfpgadataflowres_estimation)
- [finn.analysis.fpgadataflow.unsupported\_layers](#finnanalysisfpgadataflowunsupported_layers)
- [finn.analysis.verify\_custom\_nodes](#finnanalysisverify_custom_nodes)

---

## finn.analysis.fpgadataflow.dataflow\_performance

Extract key performance indicators from given model with dataflow nodes.

<a id="finn.analysis.fpgadataflow.dataflow_performance.dataflow_performance"></a>

#### dataflow\_performance

```python
def dataflow_performance(model: "ModelWrapper") -> dict[str, int | str]
```

Extract key performance indicators from given model with dataflow nodes.
Note that the latency (critical path) analysis is very pessimistic, it
assumes no overlap between executions and simply sums the expected cycles
for each node along the critical path.

Preconditions:
- model consists of HLS/RTL nodes, exception are Shuffle nodes
they do not need to be specialized yet
- model has cycle estimates annotated (see AnnotateCycles transformation)
- nodes have unique names (see GiveUniqueNodeNames)

**Returns**:

  - max_cycles : number of cycles for slowest node
  - max_cycles_node_name : name of slowest node
  - critical_path_cycles : pessimistic expected latency from input to output

<a id="finn.analysis.fpgadataflow.op_and_param_counts"></a>

---

## finn.analysis.fpgadataflow.empirical\_qor\_estimation

Empirical (learned) resource and power estimation for dataflow models.

The estimators are regression models fitted on the CI microbenchmark database (see
:mod:`finn.qor`). They are loaded from the directory given by the ``FINN_QOR_MODEL_DIR``
environment variable and applied per node; nodes or resource types without a fitted model
fall back to the analytical FINN estimate (resources) or are reported as 0 (power).

Every supported operator registers a node feature extractor with
:func:`register_node_features`. The extractor must produce exactly the columns of the
operator's :class:`~finn.qor.features.OperatorFeatureSpec`, using the same pure helpers as
the database side (:mod:`finn.qor.features`) for derived values.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.RESOURCE_TYPES"></a>

#### RESOURCE\_TYPES

Resource types reported by the analytical estimate, in the order used in the reports.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.NODE_FEATURE_EXTRACTORS"></a>

#### NODE\_FEATURE\_EXTRACTORS

Operator (spec) name -> function mapping a node to its feature dict

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.register_node_features"></a>

#### register\_node\_features

```python
def register_node_features(
        spec_name: str
) -> Callable[[NodeFeatureExtractor], NodeFeatureExtractor]
```

Register the node feature extractor of an operator spec (decorator).

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.backend_of"></a>

#### backend\_of

```python
def backend_of(node: NodeProto) -> str
```

``"hls"`` or ``"rtl"`` from a specialized node's op_type.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.uncovered_variant"></a>

#### uncovered\_variant

```python
def uncovered_variant(node: NodeProto, inst: HWCustomOp) -> str | None
```

Reason why a node of a supported operator must not be estimated empirically, or None.

Catches implementation variants that share every categorical feature value with sampled
variants (so ``QoREstimator.covers`` passes) but are a different circuit: the
distributed-arithmetic core of ``MVAU_rtl`` with embedded weights is LUT-only, while
every sampled RTL MVAU is the DSP-based core with streamed weights.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.node_features"></a>

#### node\_features

```python
def node_features(
        model: ModelWrapper,
        node: NodeProto,
        inst: HWCustomOp,
        clk_period_ns: float = DEFAULT_CLOCK_PERIOD_NS) -> pd.DataFrame
```

Map a hardware node to the feature row expected by the QoR estimators of its operator.

The columns must match ``OperatorFeatureSpec.feature_cols`` of the operator exactly, which
is asserted, so that a model fitted on the microbenchmark database applies to the node.
``clk_period_ns`` is the clock period the design is built for (a feature of every
operator, see :data:`finn.qor.features.CLOCK_PERIOD_COL`). Raises ValueError for
unsupported node types.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.node_feature_report"></a>

#### node\_feature\_report

```python
def node_feature_report(
    model: ModelWrapper,
    clk_period_ns: float = DEFAULT_CLOCK_PERIOD_NS
) -> dict[str, dict[str, Any]]
```

Return the feature row of every hardware node, keyed by node name.

Each entry carries the node's op_type, backend, operator (feature spec name) and the
feature dict exactly as :func:`node_features` hands it to the models, so that any QoR
model can be evaluated on the node offline (ci/qor/end2end_models.py) without rebuilding
the design. Nodes of unsupported operators are listed with ``"operator": None`` and no
features; nodes whose features cannot be extracted carry the error message instead.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.empirical_res_estimation"></a>

#### empirical\_res\_estimation

```python
def empirical_res_estimation(
    model: ModelWrapper,
    fpgapart: str,
    models: QoRModelSet,
    clk_period_ns: float = DEFAULT_CLOCK_PERIOD_NS
) -> dict[str, dict[str, int | float]]
```

Estimate the resources of every hardware node using the fitted QoR models.

Resource types without a model for the node's operator (and nodes of unsupported
operators, or whose categorical features were not covered by the training data) use the
analytical ``node_res_estimation`` instead, so the result has the same shape as
``finn.analysis.fpgadataflow.res_estimation.res_estimation``. Ensure that all nodes have
unique names (GiveUniqueNodeNames) prior to calling this analysis pass.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation.empirical_power_estimation"></a>

#### empirical\_power\_estimation

```python
def empirical_power_estimation(
    model: ModelWrapper,
    models: QoRModelSet,
    clk_period_ns: float = DEFAULT_CLOCK_PERIOD_NS
) -> dict[str, dict[str, float]]
```

Estimate the (dynamic) power of every hardware node using the fitted QoR models.

The unit is that of the measurements in the microbenchmark database (mW for the CI boards).
Nodes without a power model are reported as 0.0 (there is no analytical fallback); the
number of such nodes is logged so that the coverage of the total is visible.

<a id="finn.analysis.fpgadataflow.post_synth_res"></a>

---

## finn.analysis.fpgadataflow.exp\_cycles\_per\_layer

Module which contains an analysis pass that estimates the number of cycles
per sample for dataflow layers in a given model.

<a id="finn.analysis.fpgadataflow.exp_cycles_per_layer.exp_cycles_per_layer"></a>

#### exp\_cycles\_per\_layer

```python
def exp_cycles_per_layer(model: "ModelWrapper") -> dict[str, int]
```

Estimates the number of cycles per sample for dataflow layers in the given model.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : cycle estimation}.

<a id="finn.analysis.fpgadataflow.unsupported_layers"></a>

---

## finn.analysis.fpgadataflow.fifo\_transaction\_counts

Analysis pass computing expected per-FIFO stream transaction counts.

<a id="finn.analysis.fpgadataflow.fifo_transaction_counts.fifo_transaction_counts"></a>

#### fifo\_transaction\_counts

```python
def fifo_transaction_counts(
        model: "ModelWrapper",
        apply_to_subgraphs: bool = False) -> dict[str, int]
```

Return the expected number of stream transactions each FIFO should carry.

Requires a model that already has FIFOs inserted. Returns a dict mapping FIFO
name -> expected transaction count, where the count is the per-frame
transaction count (np.prod(folded_shape[:-1])) multiplied by the iteration
count of any enclosing FINNLoop.

With apply_to_subgraphs=True the pass descends into subgraphs (e.g. FINNLoop
bodies). FIFOs are keyed by their node name directly (body FIFOs should already
be uniquely named via GiveUniqueNodeNames with the FINNLoop prefix).

<a id="finn.analysis.fpgadataflow.exp_cycles_per_layer"></a>

---

## finn.analysis.fpgadataflow.floorplan\_params

Module for gathering floorplanning parameters from nodes in a model.

<a id="finn.analysis.fpgadataflow.floorplan_params.floorplan_params"></a>

#### floorplan\_params

```python
def floorplan_params(
    model: "ModelWrapper"
) -> dict[str, dict[str, list[int | str | list[str]] | int | str]]
```

Gathers SLR and partition IDs from nodes.

Returns {node name : {slr, device id, partition id, memory port}}.

<a id="finn.benchmarking.dut.synthetic_nonlinear"></a>

---

## finn.analysis.fpgadataflow.folding\_violations

Analysis for detecting illegal folding (parallelization) configurations.

This module runs the folding legality check of every hardware layer, so that a folding
that cannot be implemented is reported before any code is generated.

<a id="finn.analysis.fpgadataflow.folding_violations.folding_violations"></a>

#### folding\_violations

```python
def folding_violations(model: ModelWrapper,
                       apply_to_subgraphs: bool = False) -> dict[str, str]
```

Check the folding (parallelization) attributes of all hardware layers, i.e. of all
nodes whose domain starts with ``finn.custom_op.fpgadataflow``, by calling their
``check_folding`` method. The check only reads node attributes: it neither modifies the
model nor generates any files.

Returns {node name : message} for every node with an illegal folding, which is empty if
the folding of all nodes is legal. Ensure that all nodes have unique names (by calling
the GiveUniqueNodeNames transformation) prior to calling this analysis pass.

With apply_to_subgraphs=True the pass descends into subgraphs (e.g. FINNLoop bodies).

Only ``FINNFoldingError`` is collected. Any other error raised by a ``check_folding``
implementation, e.g. for a node configuration that cannot be implemented with any
folding, is not a folding violation and propagates to the caller.

<a id="finn.analysis.fpgadataflow.partitioning"></a>

---

## finn.analysis.fpgadataflow.hls\_synth\_res\_estimation

Module which contains an analysis pass that extracts the resource estimation results from the
Vitis HLS synthesis reports for nodes with an HLS backend in the given model.

<a id="finn.analysis.fpgadataflow.hls_synth_res_estimation.hls_synth_res_estimation"></a>

#### hls\_synth\_res\_estimation

```python
def hls_synth_res_estimation(
        model: ModelWrapper) -> dict[str, dict[str, int | float]]
```

Extract the FPGA resource results from the Vitis HLS synthesis estimates.
Note that this analysis pass only works on nodes that have an HLS backend.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns
-------
    `dict[str, dict[str, int | float]]`: Maps node names to resource dicts.
        Result example: `res_estimation(...)["MVAU_hls_0"]["LUT"]`

<a id="finn.analysis.fpgadataflow.dataflow_performance"></a>

---

## finn.analysis.fpgadataflow.op\_and\_param\_counts

Module for gathering operator and parameter counts from nodes in a model.

<a id="finn.analysis.fpgadataflow.op_and_param_counts.aggregate_dict_keys"></a>

#### aggregate\_dict\_keys

```python
def aggregate_dict_keys(res_dict: dict[str, dict[str, T]]) -> dict[str, T]
```

Aggregate counts across all nodes in the provided dictionary.

<a id="finn.analysis.fpgadataflow.op_and_param_counts.op_and_param_counts"></a>

#### op\_and\_param\_counts

```python
def op_and_param_counts(model: ModelWrapper) -> dict[str, dict[str, int]]
```

Return per-node and aggregate op counts per inference.

<a id="finn.analysis.fpgadataflow.res_estimation"></a>

---

## finn.analysis.fpgadataflow.partitioning

ILP-based partitioner for multi-FPGA placement of FINN dataflow graphs.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner"></a>

## ILP\_partitioner Objects

```python
class ILP_partitioner()
```

ILP-based partitioner for mapping tasks to FPGAs.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the ILP partitioner.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.create_model"></a>

#### create\_model

```python
def create_model(task_requirements: list[list[tuple[int, ...]]],
                 task_dependencies: list[tuple[int, int]],
                 task_dependencies_requirements: list[tuple[int, int]],
                 compute_resources: list[list[int]],
                 compute_connection_cost: NDArray[np.int_],
                 compute_connection_resource: list[list[tuple[int, int]]],
                 compute_resource_limits: np.ndarray,
                 abs_anchors: list[tuple[int, list[int]]] | None = None,
                 rel_anchors: list[tuple[int, int]] | None = None) -> None
```

Build the ILP model for task-to-compute-node assignment.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.add_average_of_utilizations_constrain"></a>

#### add\_average\_of\_utilizations\_constrain

```python
def add_average_of_utilizations_constrain(resource_numbers: Sequence[int],
                                          limit: float) -> None
```

Implement average utilization constraints for the specified resource types.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.solve_model"></a>

#### solve\_model

```python
def solve_model(
        emphasis: SearchEmphasis = SearchEmphasis.DEFAULT,
        max_seconds: float = np.inf,
        max_gap: float = 1e-4,
        verbose: bool = False) -> tuple[OptimizationStatus, float | None, int]
```

Solve the ILP model and return solution status, objective value, and solution count.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.get_optimal_placement"></a>

#### get\_optimal\_placement

```python
def get_optimal_placement() -> list[list[list[Var]]]
```

Return optimal placement decision variables.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.get_optimal_connection_matrix"></a>

#### get\_optimal\_connection\_matrix

```python
def get_optimal_connection_matrix() -> list[list[list[Var]]]
```

Return optimal connection matrix decision variables.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.get_run_times"></a>

#### get\_run\_times

```python
def get_run_times() -> tuple[float, float]
```

Return model creation and solving runtimes in seconds.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.report_best_solution"></a>

#### report\_best\_solution

```python
def report_best_solution(compute_resources_names: list[str | int]
                         | None = None,
                         compute_connection_resource_name: list[str | int]
                         | None = None,
                         verbose: bool = True) -> None
```

Print best solution including resource utilization and connection stats.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.is_infeasible"></a>

#### is\_infeasible

```python
def is_infeasible() -> bool
```

Return True if no feasible or optimal solution exists.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.show_edge_stats"></a>

#### show\_edge\_stats

```python
def show_edge_stats() -> None
```

Print edge statistics for the best solution.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.get_solution"></a>

#### get\_solution

```python
def get_solution(solution_num: int = 0) -> list[dict[str, int]] | None
```

Return the specified solution as a list of device/version assignment dicts.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.show_all_solutions"></a>

#### show\_all\_solutions

```python
def show_all_solutions(
        compute_resources_names: list[str | int] | None = None) -> None
```

Print resource utilization for all available solutions.

<a id="finn.analysis.fpgadataflow.partitioning.ILP_partitioner.draw_tasks_graph"></a>

#### draw\_tasks\_graph

```python
def draw_tasks_graph(with_labels: bool = True,
                     node_size: int = 1,
                     alpha: float = 0.3,
                     arrows: bool = True) -> None
```

Draw the task dependency graph using networkx circular layout.

<a id="finn.analysis.fpgadataflow.partitioning.replicate_net"></a>

#### replicate\_net

```python
def replicate_net(
    vertices: list[list[tuple[int, ...]]],
    edges: list[tuple[int, int]],
    edge_costs: list[tuple[int, int]],
    abs_anchors: list[tuple[int, list[int]]] | None = None,
    rel_anchors: list[tuple[int, int]] | None = None,
    slr_per_device: int = 1,
    devices: int = 1,
    replicas: int = 1
) -> tuple[
        list[list[tuple[int, ...]]],
        list[tuple[int, int]],
        list[tuple[int, int]],
        list[tuple[int, list[int]]],
        list[tuple[int, int]],
]
```

Duplicate a net, creating a graph with identical disjoint sub-graphs.

<a id="finn.analysis.fpgadataflow.partitioning.res_estimation_complete"></a>

#### res\_estimation\_complete

```python
def res_estimation_complete(
        model: ModelWrapper,
        fpgapart: str,
        multivariant: bool = True) -> dict[str, list[dict[str, Any]]]
```

Estimates the resources needed for the given model and all values for
resource-related switches.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : [{config: {}, estimate: resource estimation(s)}]}.

<a id="finn.analysis.fpgadataflow.partitioning.partition"></a>

#### partition

```python
def partition(
    model: ModelWrapper,
    target_clk_ns: float,
    target_platform: str = "U250",
    ndevices: int = 1,
    nreplicas: int = 1,
    abs_anchors: list[tuple[int, list[int]]] | None = None,
    rel_anchors: list[tuple[int, int]] | None = None,
    timeout: int = 300,
    multivariant: bool = True,
    linear_cuts: bool = False,
    limits: np.ndarray = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> list[dict[str, dict[str, Any]]] | None
```

Partition a FINN model across multiple compute nodes using ILP optimization.

Returns a list of floorplan dicts (one per replica) or None if infeasible.

<a id="finn.analysis.fpgadataflow.hls_synth_res_estimation"></a>

---

## finn.analysis.fpgadataflow.post\_synth\_res

Module for post-synthesis resource analysis of FPGA dataflow models.

<a id="finn.analysis.fpgadataflow.post_synth_res.post_synth_res"></a>

#### post\_synth\_res

```python
def post_synth_res(
    model: ModelWrapper,
    override_synth_report_filename: Path | str | None = None
) -> dict[int, dict]
```

Extract the FPGA resource results from the Vivado synthesis.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

By default, the dict contains one entry per device. If `override_synth_report_filename` is used,
it automatically gets assigned device ID 0.

Returns {device_id: {node name : resources_dict}}.

<a id="finn.analysis.fpgadataflow.floorplan_params"></a>

---

## finn.analysis.fpgadataflow.res\_estimation

Analysis passes for estimating FPGA resource usage of dataflow models.

<a id="finn.analysis.fpgadataflow.res_estimation.res_estimation"></a>

#### res\_estimation

```python
def res_estimation(model: "ModelWrapper",
                   fpgapart: str) -> dict[str, dict[str, int | float]]
```

Estimates the resources needed for the given model.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns
-------
    `dict[str, dict[str, int | float]]`: Maps node names to resource dicts.
        Result example: `res_estimation(...)["MVAU_hls_0"]["LUT"]`

<a id="finn.analysis.fpgadataflow.res_estimation.res_estimation_complete"></a>

#### res\_estimation\_complete

```python
def res_estimation_complete(
        model: "ModelWrapper",
        fpgapart: str) -> dict[str, list[dict[str, int | float]]]
```

Estimates the resources needed for the given model and all values for
resource-related switches.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : [resource estimation(s)]}.

<a id="finn.analysis.fpgadataflow.fifo_transaction_counts"></a>

---

## finn.analysis.fpgadataflow.unsupported\_layers

Analysis for detecting unsupported layers in FINN dataflow models.

This module provides functionality to validate that FINN models have a valid
partition structure where FPGA-supported operations form a single contiguous
section in the dataflow graph.

<a id="finn.analysis.fpgadataflow.unsupported_layers.unsupported_layers"></a>

#### unsupported\_layers

```python
def unsupported_layers(
    model: ModelWrapper
) -> tuple[Literal[False], "NodeProto"] | tuple[Literal[True], None]
```

Check if all sink nodes are only reachable by paths with at most one
connected section of nodes which are supported by the FPGA.

<a id="finn.analysis.fpgadataflow.unsupported_layers.unmapped_layer_report"></a>

#### unmapped\_layer\_report

```python
def unmapped_layer_report(model: ModelWrapper) -> list[dict[str, str]]
```

Report every node that is not mapped to a hardware layer, i.e. whose domain does not
start with ``finn.custom_op.fpgadataflow``, together with its position relative to the
hardware layers.

Returns one dict per unmapped node, in graph order, with the keys ``name``, ``op_type``,
``domain`` and ``position``. The position considers all paths through the node, where an
ancestor (descendant) is any node from which the node can be reached (that can be reached
from the node) along the edges of the graph:

* ``"interior"``: at least one hardware layer is an ancestor and at least one hardware
  layer is a descendant of the node. The node lies on a path between two hardware layers,
  even if other paths through it do not, e.g. if it also feeds a graph output.
* ``"start"``: no hardware layer is an ancestor of the node. This includes nodes that have
  no hardware layer on any path through them, e.g. in a branch that bypasses the
  accelerator or in a graph without hardware layers.
* ``"end"``: at least one hardware layer is an ancestor, but none is a descendant.

The ``"interior"`` nodes are exactly the nodes that prevent the hardware layers from being
extracted into a single dataflow partition: ``unsupported_layers`` rejects a model if and
only if this report contains an ``"interior"`` node (given that all hardware layers are
reachable from the graph inputs, which is what ``unsupported_layers`` traverses).
``"start"`` and ``"end"`` nodes stay outside of the partition and have to be implemented
separately, e.g. in software.

<a id="finn.analysis.fpgadataflow.empirical_qor_estimation"></a>

---

## finn.analysis.verify\_custom\_nodes

Runs verify nodes on all custom nodes in the model and checks that they pass.

<a id="finn.analysis.verify_custom_nodes.verify_nodes"></a>

#### verify\_nodes

```python
def verify_nodes(model: "ModelWrapper") -> dict[str, list[str]]
```

Check if custom ops in graph are correctly built, with all attributes
and inputs. Please note that many FINN CustomOps don't yet implement the
verify_node function required for this analysis pass to work correctly.

Returns {node op_type : info_messages}

* info_messages: is list of strings about the result of the verification.

<a id="finn.analysis.fpgadataflow"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*