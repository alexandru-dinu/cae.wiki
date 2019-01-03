| Model | Latent shape | Compressed size|
| ------------- |:-------------:| -----:|
| `model_ae_conv_16x8x8_zero_pad_bin`      | 16x8x8   | 7.5KB |
| `model_ae_conv_16x8x8_refl_pad_bin`      | 16x8x8   | 7.5KB |
| `model_ae_conv_16x16x16_zero_pad_bin`    | 16x16x16 | 30KB  |
| `model_ae_conv_32x32x32_zero_pad_bin`     | 32x32x32 | 240KB |

Latent representation is binary. Number of bits per patch is given by the latent shape.

Compressed size is `60 * bits_per_patch / 8 / 1024` kilobytes.

All models implement stochastic binarization [1], that is, the encoded representation is in binary format.
The benefits of this technique are ([1]):

> (1) bit vectors are trivially serializable/deserializable for image transmission over the wire, 

> (2) control of the network compression rate is achieved simply by putting constraints on the bit allowance

> (3) a binary bottleneck helps force the network to learn efficient representations compared to standard floating-point layers, which may have many redundant bit patterns that have no effect on the output.

[1] http://arxiv.org/abs/1511.06085