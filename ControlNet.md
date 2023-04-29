## Using ControlNet

[ControlNet](https://github.com/Mikubill/sd-webui-controlnet) is used to control image generation by adding extra conditions

<br>

In order to use it, install the [sd-webui-controlnet](https://github.com/Mikubill/sd-webui-controlnet) extension first  

Once the installation is complete, the `ControlNet` tab should be visible inside mov2mov

<br>

ControlNet can be used in the same way as in txt2img and img2img, the only difference is that in the case of mov2mov, no image should be selected for ControlNet  

Simply check the `Enable` checkbox and select a `Preprocessor` along with a `Model` in the `ControlNet` tab  

The mov2mov extension will automatically send each video frame to the enabled ControlNet input (or inputs) as it processes the video frame-by-frame