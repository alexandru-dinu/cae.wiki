`cae_32x32x32_zero_pad_bin` trained on a smaller, random subset of YouTube dataset

- `num_epochs: 5, batch_size: 1, learning_rate: 1e-05`
- [dataset download](https://mega.nz/#!XU8EDCII!ZsCVLwobtZ8cWAOqRWr1qLAnn_NgVUvFhACs51EZiX8) - 2286 frames
- [weights download](https://mega.nz/#!3Ak0EKyJ!6tDVan92-h8YffGlAHxYxy4ZJCzCFFqH8Hrq0wEBIr4)

## Results

3k optimization steps @ epoch 1
![](https://i.imgur.com/WyLTpu1.jpg)

75k optimization steps @ epoch 1
![](https://i.imgur.com/wkfYKHc.jpg)

140k optimization steps @ epoch 2
![](https://i.imgur.com/RERAe36.jpg)

212k optimization steps @ epoch 2
![](https://i.imgur.com/eB0R5tO.jpg)

277k optimization steps @ epoch 3
![](https://i.imgur.com/hCNLCIL.jpg)

349k optimization steps @ epoch 3
![](https://i.imgur.com/ZcGEdxF.jpg)

414k optimization steps @ epoch 4
![](https://i.imgur.com/Zv7fZKU.jpg)

486k optimization steps @ epoch 4
![](https://i.imgur.com/RzhTYMe.jpg)

551k optimization steps @ epoch 5
![](https://i.imgur.com/E6lq8zS.jpg)

623k optimization steps @ epoch 5
![](https://i.imgur.com/IcTu2jQ.jpg)

662k optimization steps @ epoch 5
![](https://i.imgur.com/3SxSX5c.jpg)

683k optimization steps @ epoch 5
![](https://i.imgur.com/NNmfn4B.jpg)

**Note**: Some slight artifacts can be seen where patches connect. This is what `smoothing.py` fixes.