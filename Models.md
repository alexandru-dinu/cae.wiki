| Model | Latent shape | Compressed size|
| ------------- |:-------------:| -----:|
| `model_ae_conv_16x8x8_zero_pad_bin`      | 16x8x8   | 7.5KB |
| `model_ae_conv_16x8x8_refl_pad_bin`      | 16x8x8   | 7.5KB |
| `model_ae_conv_16x16x16_zero_pad_bin`    | 16x16x16 | 30KB  |
|`model_ae_conv_32x32x32_zero_pad_bin`     | 32x32x32 | 240KB |

Latent representation is binary. Number of bits per patch is given by the latent shape.

Compressed size is `60 * bits_per_patch / 8 / 1024` kilobytes.