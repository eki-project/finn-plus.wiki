# Folding Constraints

Which parallelization parameters each layer type has, and what values are legal. Use this when
hand-writing a `folding_config_file` — see [Folding](Folding) for how folding works and how to set
it.

Violating a constraint fails the build, so every value you write must divide the corresponding
dimension exactly.

## Per-layer parameters and constraints

| Layer | Parameters | Constraint |
|---|---|---|
| Addstreams | PE | `inp_channels % PE == 0` |
| ChannelwiseOp | PE | `channels % PE == 0` |
| ConvolutionInputGenerator | SIMD | `inp_channels % SIMD == 0` |
| DuplicateStreams | PE | `channels % PE == 0` |
| StreamingEltwise | PE | `inp_channels % PE == 0` |
| FMPadding | SIMD | `inp_channels % SIMD == 0` |
| FMPadding_Pixel | SIMD | `inp_channels % SIMD == 0` |
| Globalaccpool | PE | `channels % PE == 0` |
| Labelselect | PE | `num_labels % PE == 0` |
| MatrixVectorActivation (MVAU) | PE & SIMD | `MH % PE == 0` and `MW % SIMD == 0` |
| Pool | PE | `inp_channels % PE == 0` |
| Thresholding | PE | `MH % PE == 0` |
| Upsampler | SIMD | `inp_channels % SIMD == 0` |
| VectorVectorActivation (VVAU) | PE & SIMD | `k_h * k_w % SIMD == 0` and `channels % PE == 0` |

Scaled dot-product attention uses `EmbFold` and `SeqFold` instead, folding the embedding and
sequence dimensions respectively.

## Couplings between layers

Some parameters are not independent:

* **Depthwise convolution (VVAU).** The producing `ConvolutionInputGenerator`'s `SIMD` must equal the
  VVAU's `PE` when the sliding-window generator runs in window-parallel mode, because of the
  depthwise data layout. In practice `PE` should be fully unfolded before raising `SIMD`.
* **Dense convolution (MVAU).** `SIMD` and `PE` can be set independently, though unfolding `SIMD`
  first is recommended. Full parallelism means `SIMD = MW = C_in * K` and `PE = MH = C_out`.

## Implementation-style limits

The achievable values are further limited by which variant a layer specializes into. The RTL
sliding-window generator in particular selects between a "default" and a "parallel" implementation
style depending on the requested parallelism, and not every combination is supported — see
[Implementation Details](Internals#rtl-convolutioninputgenerator).

## See also

* [Folding](Folding) — what these parameters do and how to configure them
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation)
* [Implementation Details](Internals) — `mem_mode` and RTL SWG behaviour
