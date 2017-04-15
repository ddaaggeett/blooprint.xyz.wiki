The `whiteSocket.stretch()` algorithm uses a quadratic to precisely align input image to output orientation. The mathematics are empirical and cannot be reduced to simpler variables.

This algorithm is the image pixel diff generator. The output image is composed of the previous image version plus the applied diffed (written or erased) pixels.