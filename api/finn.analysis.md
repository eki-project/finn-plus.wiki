# finn.analysis - API Reference

This page contains the complete API reference for all modules in the `finn.analysis` package.

## Table of Contents

- [finn.analysis.fpgadataflow.dataflow\_performance](#finnanalysisfpgadataflowdataflowperformance)
- [finn.analysis.fpgadataflow.exp\_cycles\_per\_layer](#finnanalysisfpgadataflowexpcyclesperlayer)
- [finn.analysis.fpgadataflow.floorplan\_params](#finnanalysisfpgadataflowfloorplanparams)
- [finn.analysis.fpgadataflow.hls\_synth\_res\_estimation](#finnanalysisfpgadataflowhlssynthresestimation)
- [finn.analysis.fpgadataflow.op\_and\_param\_counts](#finnanalysisfpgadataflowopandparamcounts)
- [finn.analysis.fpgadataflow.post\_synth\_res](#finnanalysisfpgadataflowpostsynthres)
- [finn.analysis.fpgadataflow.res\_estimation](#finnanalysisfpgadataflowresestimation)
- [finn.analysis.fpgadataflow.unsupported\_layers](#finnanalysisfpgadataflowunsupportedlayers)
- [finn.analysis.verify\_custom\_nodes](#finnanalysisverifycustomnodes)

---

## finn.analysis.fpgadataflow.dataflow\_performance {#finnanalysisfpgadataflowdataflowperformance}

<a id="finn.analysis.fpgadataflow.dataflow_performance.dataflow_performance"></a>

#### dataflow\_performance

```python
def dataflow_performance(model)
```

Extract key performance indicators from given model with dataflow nodes.
Note that the latency (critical path) analysis is very pessimistic, it
assumes no overlap between executions and simply sums the expected cycles
for each node along the critical path.

Preconditions:
- model consists of HLS/RTL nodes
- model has cycle estimates annotated (see AnnotateCycles transformation)
- nodes have unique names (see GiveUniqueNodeNames)

**Returns**:

  - max_cycles : number of cycles for slowest node
  - max_cycles_node_name : name of slowest node
  - critical_path_cycles : pessimistic expected latency from input to output

<a id="finn.analysis.fpgadataflow.exp_cycles_per_layer"></a>

---

## finn.analysis.fpgadataflow.exp\_cycles\_per\_layer {#finnanalysisfpgadataflowexpcyclesperlayer}

<a id="finn.analysis.fpgadataflow.exp_cycles_per_layer.exp_cycles_per_layer"></a>

#### exp\_cycles\_per\_layer

```python
def exp_cycles_per_layer(model)
```

Estimates the number of cycles per sample for dataflow layers in the given model.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : cycle estimation}.

<a id="finn.analysis.verify_custom_nodes"></a>

---

## finn.analysis.fpgadataflow.floorplan\_params {#finnanalysisfpgadataflowfloorplanparams}

<a id="finn.analysis.fpgadataflow.floorplan_params.floorplan_params"></a>

#### floorplan\_params

```python
def floorplan_params(model)
```

Gathers SLR and partition IDs from nodes.

Returns {node name : {slr, device id, partition id, memory port}}.

<a id="finn.analysis.fpgadataflow"></a>

---

## finn.analysis.fpgadataflow.hls\_synth\_res\_estimation {#finnanalysisfpgadataflowhlssynthresestimation}

<a id="finn.analysis.fpgadataflow.hls_synth_res_estimation.hls_synth_res_estimation"></a>

#### hls\_synth\_res\_estimation

```python
def hls_synth_res_estimation(model)
```

Extracts the FPGA resource results from the Vitis HLS synthesis estimates.
Note that this analysis pass only works on nodes that have an HLS backend.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : resources_dict}.

<a id="finn.analysis.fpgadataflow.op_and_param_counts"></a>

---

## finn.analysis.fpgadataflow.op\_and\_param\_counts {#finnanalysisfpgadataflowopandparamcounts}

<a id="finn.analysis.fpgadataflow.op_and_param_counts.op_and_param_counts"></a>

#### op\_and\_param\_counts

```python
def op_and_param_counts(model)
```

Return per-node and aggregate op counts per inference.

<a id="finn.analysis.fpgadataflow.floorplan_params"></a>

---

## finn.analysis.fpgadataflow.post\_synth\_res {#finnanalysisfpgadataflowpostsynthres}

<a id="finn.analysis.fpgadataflow.post_synth_res.post_synth_res"></a>

#### post\_synth\_res

```python
def post_synth_res(model, override_synth_report_filename=None)
```

Extracts the FPGA resource results from the Vivado synthesis.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : resources_dict}.

<a id="finn.analysis.fpgadataflow.unsupported_layers"></a>

---

## finn.analysis.fpgadataflow.res\_estimation {#finnanalysisfpgadataflowresestimation}

<a id="finn.analysis.fpgadataflow.res_estimation.res_estimation"></a>

#### res\_estimation

```python
def res_estimation(model, fpgapart)
```

Estimates the resources needed for the given model.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : resource estimation}.

<a id="finn.analysis.fpgadataflow.res_estimation.res_estimation_complete"></a>

#### res\_estimation\_complete

```python
def res_estimation_complete(model, fpgapart)
```

Estimates the resources needed for the given model and all values for
resource-related switches.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : [resource estimation(s)]}.

<a id="finn.analysis.fpgadataflow.hls_synth_res_estimation"></a>

---

## finn.analysis.fpgadataflow.unsupported\_layers {#finnanalysisfpgadataflowunsupportedlayers}

<a id="finn.analysis.fpgadataflow.unsupported_layers.unsupported_layers"></a>

#### unsupported\_layers

```python
def unsupported_layers(model: ModelWrapper)
```

Check if all sink nodes are only reachable by paths with at most one
connected section of nodes which are supported by the FPGA.

<a id="finn.analysis.fpgadataflow.dataflow_performance"></a>

---

## finn.analysis.verify\_custom\_nodes {#finnanalysisverifycustomnodes}

<a id="finn.analysis.verify_custom_nodes.verify_nodes"></a>

#### verify\_nodes

```python
def verify_nodes(model)
```

Checks if custom ops in graph are correctly built, with all attributes
and inputs. Please note that many FINN CustomOps don't yet implement the
verify_node function required for this analysis pass to work correctly.

Returns {node op_type : info_messages}

* info_messages: is list of strings about the result of the verification.

<a id="finn.analysis"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*