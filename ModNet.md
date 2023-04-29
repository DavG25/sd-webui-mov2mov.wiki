## Using MODNet

[MODNet](https://github.com/ZHKKKe/MODNet) is used for portrait matting and comes pre-installed with mov2mov

In order to use it, check the `Enabled` checkbox and select a `Model` in the dropdown under the `ModNet for mov2mov` tab

<br>

There are five modes available:
- Clear
  - Removes the background around the character, replacing it with a transparent (white) background
- Origin
  - Replaces the background around the character with the same background from the input video
- Green
  - Replaces the background around the character with a green background
- Image
  - Replaces the background around the character with the provided image
- Movie
  - Replaces the background around the character with the provided video, processing each frame separately

Processing of the background is done in the output video, the movie frames should be the same as the input video frames for optimal results