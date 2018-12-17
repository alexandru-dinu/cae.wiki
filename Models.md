 * `model_ae_conv_32x32x32_zero_pad_bin` - latent size is `32x32x32` bits/patch (i.e. compressed size: 240KB)
 * `model_ae_conv_16x8x8_zero_pad_bin` - latent size is `16x8x8` bits/patch (i.e. compressed size: 7.5KB)
 * `model_ae_conv_16x8x8_refl_pad_bin` - same as above, only that reflection pad is used (as opposed to zero pad)
 * `model_ae_conv_16x16x16_zero_pad_bin` - latent size is `16x16x16` bits/patch (i.e. compressed size: 30KB)

Compressed size is `60 * latent_size / 8 / 1024` kilobytes.