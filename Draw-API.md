**Notice:** This library is currently not finished. Expect bugs! Functions may also be changed in the future.
## Functions
### nil `draw.setColors(int text, int background`
Sets the text and background colors to their specified values.
### string `draw.overflow(string text, int limit)`
Checks if text is overflowing the specified `limit`. If so, the last 3 characters will be replaced with `...`.
### nil `draw.drawBorder(int x, int y, int width, int height, int borderColor)`
Draws a border with special characters at the specified `x` position and the specified `y` position, width the dimensions of the specified `width` and `height`, and with the color of the border being set to `borderColor`. 
### nil `draw.overflowWrite(string text, int limit`
Gets overflow text for `text` and `limit`,  and then writes it to the screen.