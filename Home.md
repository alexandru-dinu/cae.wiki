Welcome to the cae wiki!

These models are inspired from [1].

As input, we have raw 720p images from [YouTube-8M dataset](https://research.google.com/youtube8m/) (credit goes to [gsssrao](https://github.com/gsssrao/youtube-8m-videos-frames) for the downloader and frames generator scripts). 
The dataset consists of 121,827 frames.

The images are padded to 1280x768 (i.e. 24,24 height pad), 
so that they can be split into 60 128x128 patches.
The model only gets to see a singular patch at a time; 
the loss is computed as `MSELoss(orig_ij, out_ij)` (thus, there are 60 optimization steps per image).

**TODO**
* Training conditions 
* Dataset size
* Results replication

[1] https://arxiv.org/abs/1703.00395

