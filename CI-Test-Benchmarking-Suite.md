### Overview
This page documents the current state of the FINN+ CI suite. It is executed on our local infrastructure via GitLab CI pipelines based on a mirror of this repository.

Automatic testing of the FINN+ compiler is based on three pillars:

- PyTest unit test suite
- Regression tests on example models (see [Example models documentation](Example-Models))
- Micro-benchmarks of individual back-end components

Planned improvements/extensions are tracked in [this issue](https://github.com/eki-project/finn-plus/issues/76).

### What runs when?
| Suite (regression test suites defined in `ci/cfg/`)                                                                                                                       | Push to dev/main | PR to dev | Only manually |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------:|:---------:|:-------------:|
| Full PyTest suite on Vitis/Vivado 2024.2                                                                                                                                    |         x        |     x     |               |
| Full PyTest suite on Vitis/Vivado 2022.2                                                                                                                                    |         x        |           |               |
| Basic set of regression tests ([regression_basic.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/regression_basic.yml))                                     |         x        |     x     |               |
| Extended set of regression tests ([regression_extended.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/regression_extended.yml))                            |         x        |           |               |
| Regression tests for Transformer models ([regression_transformer.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/regression_transformer.yml))               |         x        |           |               |
| Basic set of micro-benchmarks ([microbenchmark_basic.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/microbenchmark_basic.yml))                              |         x        |           |               |
| Extended set of micro-benchmarks (TODO)                                                                                                                                    |                  |           |       x       |
| Live FIFO-Sizing for end2end models and synthetic non-linear models ([live_fifosizing.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/live_fifosizing.yml)) |                  |           |       x       |
| Any custom experiment config that is not defined within the repository (`ci/cfg/`)                                                                                        |                  |           |       x       |


### Regression Test Features
| Suite       | Model                                | Dataset                   | Target   | Flow<br>verification | On-board<br>validation | On-board<br>measurement | Issues                                                                   |
|-------------|--------------------------------------|---------------------------|----------|----------------------|------------------------|-------------------------|--------------------------------------------------------------------------|
| basic       | VGG-10*                              | RadioML 2018              | RFSoC2x2 | No                   | No                     | Yes                     |                                                                          |
| basic       | MNv1*                                | ImageNet 2012             | RFSoC2x2 | No                   | No                     | Yes                     |                                                                          |
| basic       | Cybersecurity (MLP)*                 | UNSW-NB15                 | RFSoC2x2 | No                   | No                     | Yes                     |                                                                          |
| extended    | BNN-PYNQ tfc*<br>(3 variants)        | MNIST                     | RFSoC2x2 | No                   | No                     | Yes                     |                                                                          |
| extended    | BNN-PYNQ cnv*<br>(3 variants)        | CIFAR-10                  | RFSoC2x2 | No                   | No                     | Yes                     |                                                                          |
| extended    | GTSRB (cnv-w1a1)*                    | GTSRB                     | RFSoC2x2 | No                   | No                     | Yes                     |                                                                          |
| extended    | KWS (MLP)*                           | Google Speech Commands v2 | RFSoC2x2 | No                   | No                     | Yes                     | Broken (see [#101](https://github.com/eki-project/finn-plus/issues/101)) |
| extended    | RN-50*                               | ImageNet 2012             | U250     | No                   | No                     | No                      | Disabled<br>(to be replaced with new generic ResNet flow)                |
| transformer | Transformer dummy<br>(2 variants)    | N/A                       | RFSoC2x2 | Yes                  | No                     | Yes                     |                                                                          |
| transformer | New Transformer dummy<br>(1 variant) | N/A                       | RFSoC2x2 | Yes                  | No                     | Yes                     | Broken<br>(new streamlining WIP)                                         |
| transformer | Transformer GPT<br>(4 variants)      | TinyStories               | U250     | Yes                  | No                     | No                      | See [#84](https://github.com/eki-project/finn-plus/issues/84)            |
| transformer | Transformer RadioML<br>(5 variants)  | RadioML 2018              | RFSoC2x2 | Yes                  | No                     | Yes                     | See [#84](https://github.com/eki-project/finn-plus/issues/84)            |
| transformer | Conformer RadioML<br>(1 variant)     | RadioML 2018              | U250     | Yes                  | No                     | No                      |                                                                          |

_\* based on [finn-examples](https://github.com/Xilinx/finn-examples/tree/dev/build)_