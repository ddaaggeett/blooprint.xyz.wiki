Obviously these docs need to be **detailed further**.  The links currently don't go anywhere.

Refer to [Blooprint.java](https://github.com/blooprint/blooprint-api/blob/master/src/xyz/blooprint/Blooprint.java) for details.

###`Blooprint.stretch()`

Usage: `[xOUT,yOUT] = stretch(xIN,yIN)` - xyIN coords are coords per input camera image whereas xyOUT coords are relative to blooprint image the changes are being made to.

###`Blooprint.bloop()`

Renders xyOUT pixels per `stretch()` as color-specified

###`Blooprint.Erase()`

Renders xyOUT pixels per `stretch()` output as white

###`Blooprint.Calibrate()`

Locates corner pixel coords of projector light area within input image. Calibration data feeds `stretch()` to function.
