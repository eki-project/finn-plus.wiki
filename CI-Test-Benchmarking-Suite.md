### Overview
This page documents the current state of the FINN+ CI suite. It is executed on our local infrastructure via GitLab CI pipelines based on a mirror of this repository.

Automatic testing of the FINN+ compiler is based on three pillars:

- PyTest unit test suite
- Regression tests on example models (see [Example models documentation](Example-Models))
- Micro-benchmarks of individual back-end components

Planned improvements/extensions are tracked in [this issue](https://github.com/eki-project/finn-plus/issues/76).

### What runs when?
| Suite (regression test suites defined in `ci/cfg/`)                                                                                                                                 | Push to dev/main | PR to dev | Only manually |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------:|:---------:|:-------------:|
| Full PyTest suite on Vitis/Vivado 2024.2 (`TEST_SUITE=full_ci`, default)                                                                                                             |         x        |     x     |               |
| Quick PyTest suite on Vitis/Vivado 2024.2 (`TEST_SUITE=quicktest_ci`)                                                                                                                |                  |           |       x       |
| Regression tests on standard nodes ([regression_small.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/regression_small.yml))                                           |         x        |     x     |               |
| Regression tests on large nodes ([regression_large.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/regression_large.yml))                                              |         x        |     x     |               |
| Basic set of micro-benchmarks ([microbenchmark_basic.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/microbenchmark_basic.yml)), also re-fits the QoR estimation models |         x        |           |               |
| Live FIFO-Sizing for end2end models and synthetic non-linear models ([live_fifosizing.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/live_fifosizing.yml))           |                  |           |       x       |
| Multi-DNN experiments ([multi_dnn.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/multi_dnn.yml), [multi_dnn_mvau.yml](https://github.com/eki-project/finn-plus/blob/dev/ci/cfg/multi_dnn_mvau.yml)) |                  |           |       x       |
| Any custom experiment config that is not defined within the repository (`ci/cfg/`), selected via `MANUAL_CFG_PATH`                                                                  |                  |           |       x       |

Manual pipelines are started from the GitLab web GUI (or API), where the pipeline variables (`TEST_SUITE`, `MANUAL_CFG_PATH`, Slurm resources, ...) can be adjusted. Setting `MANUAL_CFG_PATH` replaces the regression runs with the selected config. The regression tests are split into two configs because MobileNetV1, ResNet-18 and the language transformer need a larger Slurm node (128 cores, 512 GB) than the rest (32 cores, 256 GB). Every regression run ends with an end-to-end QoR report that compares the estimate reports against synthesis and measurement results.


### Regression Test Features
| Suite | Model                                       | Dataset                   | Target   | Flow<br>verification | On-board<br>validation | On-board<br>measurement | Issues |
|-------|---------------------------------------------|---------------------------|----------|----------------------|------------------------|-------------------------|--------|
| small | VGG-10*                                     | RadioML 2018              | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| small | Cybersecurity (MLP)*                        | UNSW-NB15                 | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| small | BNN-PYNQ cnv*<br>(w1a1, w1a2, w2a2)         | CIFAR-10                  | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| small | BNN-PYNQ tfc*<br>(w1a1, w1a2, w2a2)         | MNIST                     | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| small | GTSRB (cnv-w1a1)*                           | GTSRB                     | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| small | KWS (MLP)*                                  | Google Speech Commands v2 | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| small | Transformer benchmark model**<br>("dummy")  | N/A (synthetic)           | RFSoC2x2 | Yes                  | No                     | Yes                     |        |
| small | Transformer RadioML**                       | RadioML 2018              | RFSoC2x2 | Yes                  | Yes                    | Yes                     |        |
| small | Transformer vision**                        | CIFAR-10                  | RFSoC2x2 | Yes                  | Yes                    | Yes                     |        |
| large | MNv1*                                       | ImageNet 2012             | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| large | ResNet-18 (w3a3)                            | CIFAR-100                 | RFSoC2x2 | No                   | Yes                    | Yes                     |        |
| large | Transformer language (GPT-style)**          | TinyStories               | RFSoC2x2 | Yes                  | Yes                    | Yes                     |        |

_\* based on [finn-examples](https://github.com/Xilinx/finn-examples/tree/dev/build)_

_\*\* based on [finn-transformers](https://github.com/iksnagreb/finn-transformers)_
