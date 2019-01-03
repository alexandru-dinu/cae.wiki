| Model | Latent size | Compressed size|
| ------------- |:-------------:| -----:|
| `cae_16x8x8_zero_pad_bin`      | 16x8x8   | 7.5KB |
| `cae_16x8x8_refl_pad_bin`      | 16x8x8   | 7.5KB |
| `cae_16x16x16_zero_pad_bin`    | 16x16x16 | 30KB  |
| `cae_32x32x32_zero_pad_bin`    | 32x32x32 | 240KB |


All models implement stochastic binarization [1], that is, the encoded representation is in binary format. 
The number of bits per patch is given by the latent shape, and the compressed size will be `60 * bits_per_patch / 8 / 1024` KB.

The benefits of stochastic binarization, as mentioned in [1], are:

> (1) bit vectors are trivially serializable/deserializable for image transmission over the wire, 

> (2) control of the network compression rate is achieved simply by putting constraints on the bit allowance

> (3) a binary bottleneck helps force the network to learn efficient representations compared to standard floating-point layers, which may have many redundant bit patterns that have no effect on the output.

Since the best performing model is `cae_32x32x32_zero_pad_bin`, we only describe its (high-level) architecture.
Output shapes and block descriptions can be found in the code.

    encoder:
    x => conv1 --> conv2 --> enc_block1 --> (+) --> enc_block2 --> (+) --> enc_block3 --> (+) --> conv3 (tanh) => enc
                     |-----------------------^   |------------------^   |------------------^

    decoder:
    enc => up_conv1 --> dec_block1 --> (+) --> dec_block2 --> (+) --> dec_block3 --> (+) --> up_conv2 --> up_conv3 (tanh) => x
               |------------------------^   |------------------^   |------------------^

[1] http://arxiv.org/abs/1511.06085