# 📚 FINN API Documentation

Welcome to the comprehensive API reference for the FINN framework.
This documentation is generated automatically from source code.

## 📋 Module Overview

The FINN framework is organized into the following main components:

---
### 🔍 analysis
  - fpgadataflow
    - [finn.analysis.fpgadataflow.dataflow\_performance]                        (finn-analysis-fpgadataflow-dataflow-performance)
    - [finn.analysis.fpgadataflow.exp\_cycles\_per\_layer]                        (finn-analysis-fpgadataflow-exp-cycles-per-layer)
    - [finn.analysis.fpgadataflow.floorplan\_params]                        (finn-analysis-fpgadataflow-floorplan-params)
    - [finn.analysis.fpgadataflow.hls\_synth\_res\_estimation]                        (finn-analysis-fpgadataflow-hls-synth-res-estimation)
    - [finn.analysis.fpgadataflow.op\_and\_param\_counts]                        (finn-analysis-fpgadataflow-op-and-param-counts)
    - [finn.analysis.fpgadataflow.post\_synth\_res]                        (finn-analysis-fpgadataflow-post-synth-res)
    - [finn.analysis.fpgadataflow.res\_estimation]                        (finn-analysis-fpgadataflow-res-estimation)
    - [finn.analysis.fpgadataflow.unsupported\_layers]                        (finn-analysis-fpgadataflow-unsupported-layers)
  - [finn.analysis.verify\_custom\_nodes]                        (finn-analysis-verify-custom-nodes)
---
### ⚡ benchmarking
  - [finn.benchmarking.bench]                        (finn-benchmarking-bench)
---
### 🏗️ builder
  - [finn.builder.build\_dataflow]                        (finn-builder-build-dataflow)
  - [finn.builder.build\_dataflow\_config]                        (finn-builder-build-dataflow-config)
  - [finn.builder.build\_dataflow\_steps]                        (finn-builder-build-dataflow-steps)
---
### ⚙️ core
  - [finn.core.onnx\_exec]                        (finn-core-onnx-exec)
  - [finn.core.rtlsim\_exec]                        (finn-core-rtlsim-exec)
  - [finn.core.throughput\_test]                        (finn-core-throughput-test)
---
### 📦 custom\_op
  - fpgadataflow
    - [finn.custom\_op.fpgadataflow.addstreams]                        (finn-custom-op-fpgadataflow-addstreams)
    - [finn.custom\_op.fpgadataflow.channelwise\_op]                        (finn-custom-op-fpgadataflow-channelwise-op)
    - [finn.custom\_op.fpgadataflow.concat]                        (finn-custom-op-fpgadataflow-concat)
    - [finn.custom\_op.fpgadataflow.convolutioninputgenerator]                        (finn-custom-op-fpgadataflow-convolutioninputgenerator)
    - [finn.custom\_op.fpgadataflow.duplicatestreams]                        (finn-custom-op-fpgadataflow-duplicatestreams)
    - [finn.custom\_op.fpgadataflow.elementwise\_binary]                        (finn-custom-op-fpgadataflow-elementwise-binary)
    - [finn.custom\_op.fpgadataflow.fmpadding]                        (finn-custom-op-fpgadataflow-fmpadding)
    - [finn.custom\_op.fpgadataflow.fmpadding\_pixel]                        (finn-custom-op-fpgadataflow-fmpadding-pixel)
    - [finn.custom\_op.fpgadataflow.globalaccpool]                        (finn-custom-op-fpgadataflow-globalaccpool)
    - hls
      - [finn.custom\_op.fpgadataflow.hls.addstreams\_hls]                        (finn-custom-op-fpgadataflow-hls-addstreams-hls)
      - [finn.custom\_op.fpgadataflow.hls.channelwise\_op\_hls]                        (finn-custom-op-fpgadataflow-hls-channelwise-op-hls)
      - [finn.custom\_op.fpgadataflow.hls.checksum\_hls]                        (finn-custom-op-fpgadataflow-hls-checksum-hls)
      - [finn.custom\_op.fpgadataflow.hls.concat\_hls]                        (finn-custom-op-fpgadataflow-hls-concat-hls)
      - [finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls]                        (finn-custom-op-fpgadataflow-hls-duplicatestreams-hls)
      - [finn.custom\_op.fpgadataflow.hls.elementwise\_binary\_hls]                        (finn-custom-op-fpgadataflow-hls-elementwise-binary-hls)
      - [finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls]                        (finn-custom-op-fpgadataflow-hls-globalaccpool-hls)
      - [finn.custom\_op.fpgadataflow.hls.iodma\_hls]                        (finn-custom-op-fpgadataflow-hls-iodma-hls)
      - [finn.custom\_op.fpgadataflow.hls.labelselect\_hls]                        (finn-custom-op-fpgadataflow-hls-labelselect-hls)
      - [finn.custom\_op.fpgadataflow.hls.lookup\_hls]                        (finn-custom-op-fpgadataflow-hls-lookup-hls)
      - [finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls]                        (finn-custom-op-fpgadataflow-hls-matrixvectoractivation-hls)
      - [finn.custom\_op.fpgadataflow.hls.pool\_hls]                        (finn-custom-op-fpgadataflow-hls-pool-hls)
      - [finn.custom\_op.fpgadataflow.hls.split\_hls]                        (finn-custom-op-fpgadataflow-hls-split-hls)
      - [finn.custom\_op.fpgadataflow.hls.streamingdatawidthconverter\_hls]                        (finn-custom-op-fpgadataflow-hls-streamingdatawidthconverter-hls)
      - [finn.custom\_op.fpgadataflow.hls.streamingeltwise\_hls]                        (finn-custom-op-fpgadataflow-hls-streamingeltwise-hls)
      - [finn.custom\_op.fpgadataflow.hls.streamingfifo\_hls]                        (finn-custom-op-fpgadataflow-hls-streamingfifo-hls)
      - [finn.custom\_op.fpgadataflow.hls.thresholding\_hls]                        (finn-custom-op-fpgadataflow-hls-thresholding-hls)
      - [finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls]                        (finn-custom-op-fpgadataflow-hls-tlastmarker-hls)
      - [finn.custom\_op.fpgadataflow.hls.upsampler\_hls]                        (finn-custom-op-fpgadataflow-hls-upsampler-hls)
      - [finn.custom\_op.fpgadataflow.hls.vectorvectoractivation\_hls]                        (finn-custom-op-fpgadataflow-hls-vectorvectoractivation-hls)
    - [finn.custom\_op.fpgadataflow.hlsbackend]                        (finn-custom-op-fpgadataflow-hlsbackend)
    - [finn.custom\_op.fpgadataflow.hwcustomop]                        (finn-custom-op-fpgadataflow-hwcustomop)
    - [finn.custom\_op.fpgadataflow.labelselect]                        (finn-custom-op-fpgadataflow-labelselect)
    - [finn.custom\_op.fpgadataflow.lookup]                        (finn-custom-op-fpgadataflow-lookup)
    - [finn.custom\_op.fpgadataflow.matrixvectoractivation]                        (finn-custom-op-fpgadataflow-matrixvectoractivation)
    - [finn.custom\_op.fpgadataflow.pool]                        (finn-custom-op-fpgadataflow-pool)
    - rtl
      - [finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl]                        (finn-custom-op-fpgadataflow-rtl-convolutioninputgenerator-rtl)
      - [finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl]                        (finn-custom-op-fpgadataflow-rtl-fmpadding-rtl)
      - [finn.custom\_op.fpgadataflow.rtl.matrixvectoractivation\_rtl]                        (finn-custom-op-fpgadataflow-rtl-matrixvectoractivation-rtl)
      - [finn.custom\_op.fpgadataflow.rtl.streamingdatawidthconverter\_rtl]                        (finn-custom-op-fpgadataflow-rtl-streamingdatawidthconverter-rtl)
      - [finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl]                        (finn-custom-op-fpgadataflow-rtl-thresholding-rtl)
      - [finn.custom\_op.fpgadataflow.rtl.vectorvectoractivation\_rtl]                        (finn-custom-op-fpgadataflow-rtl-vectorvectoractivation-rtl)
    - [finn.custom\_op.fpgadataflow.rtlbackend]                        (finn-custom-op-fpgadataflow-rtlbackend)
    - [finn.custom\_op.fpgadataflow.split]                        (finn-custom-op-fpgadataflow-split)
    - [finn.custom\_op.fpgadataflow.streamingdataflowpartition]                        (finn-custom-op-fpgadataflow-streamingdataflowpartition)
    - [finn.custom\_op.fpgadataflow.streamingdatawidthconverter]                        (finn-custom-op-fpgadataflow-streamingdatawidthconverter)
    - [finn.custom\_op.fpgadataflow.streamingeltwise]                        (finn-custom-op-fpgadataflow-streamingeltwise)
    - [finn.custom\_op.fpgadataflow.streamingfifo]                        (finn-custom-op-fpgadataflow-streamingfifo)
    - [finn.custom\_op.fpgadataflow.thresholding]                        (finn-custom-op-fpgadataflow-thresholding)
    - [finn.custom\_op.fpgadataflow.upsampler]                        (finn-custom-op-fpgadataflow-upsampler)
    - [finn.custom\_op.fpgadataflow.vectorvectoractivation]                        (finn-custom-op-fpgadataflow-vectorvectoractivation)
---
### 🔌 interface
  - [finn.interface.interface\_globals]                        (finn-interface-interface-globals)
  - [finn.interface.interface\_utils]                        (finn-interface-interface-utils)
  - [finn.interface.manage\_deps]                        (finn-interface-manage-deps)
  - [finn.interface.manage\_tests]                        (finn-interface-manage-tests)
  - [finn.interface.run\_finn]                        (finn-interface-run-finn)
---
### 📦 qnn-data
  - templates
    - driver
      - [finn.qnn-data.templates.driver.driver\_base]                        (finn-qnn-data-templates-driver-driver-base)
---
### 🔄 transformation
  - fpgadataflow
    - [finn.transformation.fpgadataflow.annotate\_cycles]                        (finn-transformation-fpgadataflow-annotate-cycles)
    - [finn.transformation.fpgadataflow.annotate\_resources]                        (finn-transformation-fpgadataflow-annotate-resources)
    - [finn.transformation.fpgadataflow.cleanup]                        (finn-transformation-fpgadataflow-cleanup)
    - [finn.transformation.fpgadataflow.compile\_cppsim]                        (finn-transformation-fpgadataflow-compile-cppsim)
    - [finn.transformation.fpgadataflow.convert\_to\_hw\_layers]                        (finn-transformation-fpgadataflow-convert-to-hw-layers)
    - [finn.transformation.fpgadataflow.create\_dataflow\_partition]                        (finn-transformation-fpgadataflow-create-dataflow-partition)
    - [finn.transformation.fpgadataflow.create\_stitched\_ip]                        (finn-transformation-fpgadataflow-create-stitched-ip)
    - [finn.transformation.fpgadataflow.derive\_characteristic]                        (finn-transformation-fpgadataflow-derive-characteristic)
    - [finn.transformation.fpgadataflow.externalize\_params]                        (finn-transformation-fpgadataflow-externalize-params)
    - [finn.transformation.fpgadataflow.floorplan]                        (finn-transformation-fpgadataflow-floorplan)
    - [finn.transformation.fpgadataflow.hlssynth\_ip]                        (finn-transformation-fpgadataflow-hlssynth-ip)
    - [finn.transformation.fpgadataflow.infer\_pixel\_padding\_deconv]                        (finn-transformation-fpgadataflow-infer-pixel-padding-deconv)
    - [finn.transformation.fpgadataflow.insert\_dwc]                        (finn-transformation-fpgadataflow-insert-dwc)
    - [finn.transformation.fpgadataflow.insert\_fifo]                        (finn-transformation-fpgadataflow-insert-fifo)
    - [finn.transformation.fpgadataflow.insert\_hook]                        (finn-transformation-fpgadataflow-insert-hook)
    - [finn.transformation.fpgadataflow.insert\_iodma]                        (finn-transformation-fpgadataflow-insert-iodma)
    - [finn.transformation.fpgadataflow.insert\_tlastmarker]                        (finn-transformation-fpgadataflow-insert-tlastmarker)
    - [finn.transformation.fpgadataflow.make\_driver]                        (finn-transformation-fpgadataflow-make-driver)
    - [finn.transformation.fpgadataflow.make\_zynq\_proj]                        (finn-transformation-fpgadataflow-make-zynq-proj)
    - [finn.transformation.fpgadataflow.minimize\_accumulator\_width]                        (finn-transformation-fpgadataflow-minimize-accumulator-width)
    - [finn.transformation.fpgadataflow.minimize\_weight\_bit\_width]                        (finn-transformation-fpgadataflow-minimize-weight-bit-width)
    - [finn.transformation.fpgadataflow.prepare\_cppsim]                        (finn-transformation-fpgadataflow-prepare-cppsim)
    - [finn.transformation.fpgadataflow.prepare\_ip]                        (finn-transformation-fpgadataflow-prepare-ip)
    - [finn.transformation.fpgadataflow.prepare\_rtlsim]                        (finn-transformation-fpgadataflow-prepare-rtlsim)
    - [finn.transformation.fpgadataflow.replace\_verilog\_relpaths]                        (finn-transformation-fpgadataflow-replace-verilog-relpaths)
    - [finn.transformation.fpgadataflow.set\_exec\_mode]                        (finn-transformation-fpgadataflow-set-exec-mode)
    - [finn.transformation.fpgadataflow.set\_fifo\_depths]                        (finn-transformation-fpgadataflow-set-fifo-depths)
    - [finn.transformation.fpgadataflow.set\_folding]                        (finn-transformation-fpgadataflow-set-folding)
    - [finn.transformation.fpgadataflow.specialize\_layers]                        (finn-transformation-fpgadataflow-specialize-layers)
    - [finn.transformation.fpgadataflow.synth\_ooc]                        (finn-transformation-fpgadataflow-synth-ooc)
    - [finn.transformation.fpgadataflow.vitis\_build]                        (finn-transformation-fpgadataflow-vitis-build)
    - [finn.transformation.fpgadataflow.vivado\_power\_estimation]                        (finn-transformation-fpgadataflow-vivado-power-estimation)
  - [finn.transformation.move\_reshape]                        (finn-transformation-move-reshape)
  - qonnx
    - [finn.transformation.qonnx.convert\_qonnx\_to\_finn]                        (finn-transformation-qonnx-convert-qonnx-to-finn)
    - [finn.transformation.qonnx.fold\_quant\_weights]                        (finn-transformation-qonnx-fold-quant-weights)
    - [finn.transformation.qonnx.infer\_quant\_avg\_pool\_2d]                        (finn-transformation-qonnx-infer-quant-avg-pool-2d)
    - [finn.transformation.qonnx.qonnx\_activation\_handlers]                        (finn-transformation-qonnx-qonnx-activation-handlers)
    - [finn.transformation.qonnx.quant\_act\_to\_multithreshold]                        (finn-transformation-qonnx-quant-act-to-multithreshold)
  - [finn.transformation.streamline]                        (finn-transformation-streamline)
---
### 🛠️ util
  - [finn.util.basic]                        (finn-util-basic)
  - [finn.util.create]                        (finn-util-create)
  - [finn.util.data\_packing]                        (finn-util-data-packing)
  - [finn.util.deps]                        (finn-util-deps)
  - [finn.util.exception]                        (finn-util-exception)
  - [finn.util.fpgadataflow]                        (finn-util-fpgadataflow)
  - [finn.util.hls]                        (finn-util-hls)
  - [finn.util.imagenet]                        (finn-util-imagenet)
  - [finn.util.platforms]                        (finn-util-platforms)
  - [finn.util.test]                        (finn-util-test)
  - [finn.util.visualization]                        (finn-util-visualization)
  - [finn.util.vivado]                        (finn-util-vivado)