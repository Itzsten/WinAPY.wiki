***
# BitBlt
```py
def BitBlt(HDC: hdcDst, int: x, int: y, int: cx, int: cy, HDC: hdcSrc, int: x1, int: y1, int: rop) -> bool:
    ...
```
## Description:
Bit-block transfer of the color data from a rectangle of pixels from hdcSrc into hdcDst using the specified raster operation.
## Parameters:
_HDC_ hdcDst
>    Handle to the destination device context
#
_int_ x
>    Rectangles left offset
#
_int_ y
>    Rectangles top offset
#
_int_ cx
>    Rectangles right offset
#
_int_ cy
>    Rectangles bottom offset
#
_HDC_ hdcSrc
>    Handle to the source device context
#
_int_ x1
>    Source device context's rectangles left
#
_int_ y1
>    Source device context's rectangles top
#
_int_ rop
>    The raster operation code


***
# Chord
```py
def Chord(hdc: HDC, x1: int, y1: int, x2: int, y2: int, x3: int, y3: int, x4: int, y4: int) -> bool:
    ...
```
## Description:
Draws a chord outlined by using the current pen and filled by using the current brush.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_x1_ int
>    X coordinate of the upper-left corner of the bounding rectangle
#
_y1_ int
>    Y coordinate of the upper-left corner of the bounding rectangle
#
_x2_ int
>    X coordinate of the lower-right corner of the bounding rectangle
#
_y2_ int
>    Y coordinate of the lower-right corner of the bounding rectangle
#
_x3_ int
>    X coordinate of the endpoint of the radial defining the beginning of the chord
#
_y3_ int
>    Y coordinate of the endpoint of the radial defining the beginning of the chord
#
_x4_ int
>    X coordinate of the endpoint of the radial defining the end of the chord
#
_y4_ int
>    Y coordinate of the endpoint of the radial defining the end of the chord


***
# CreateSolidBrush
```py
def CreateSolidBrush(color: int) -> HBRUSH:
    ...
```
## Description:
Creates a new HBRUSH with the specified color.
## Parameters:
_color_ int
>    The color of the brush


***
# DeleteDC
```py
def DeleteDC(HDC: hdc) -> bool:
    ...
```
## Description:
Frees up memory allocated by the specified device context and closes its handle.
## Parameters:
_HDC_ hdc
>    Handle to a device context to deallocate and close.


***
# DeleteObject
```py
def DeleteObject(object: HGDIOBJ) -> bool:
    ...
```
## Description:
Deletes the object and frees its memory.
## Parameters:
_object_ HGDIOBJ
>    The object to delete, can be a brush, a pen etc.


***
# Ellipse
```py
def Ellipse(left:: Left, top:: Top, right:: Right, bottom:: Bottom) -> bool:
    ...
```
## Description:
Draws an ellipse using the current brush on the specified device context.
## Parameters:
_left:_ Left
>    Left offset of ellipse
#
_top:_ Top
>    Top offset of ellipse
#
_right:_ Right
>    Right offset of ellipse
#
_bottom:_ Bottom
>    Bottom offset of ellipse


***
# GetBValue
```py
def GetBValue(color: int) -> int:
    ...
```
## Description:
Get the B value from the specified color.
## Parameters:
_color_ int
>    Color to retrieve the B value from


***
# GetDC
```py
def GetDC(hwnd: int) -> HDC:
    ...
```
## Description:
Retrieves a handle to a device context (DC) for the client area of a specified window or for the entire screen. You can use the returned handle in subsequent GDI functions to draw in the DC.
## Parameters:
_hwnd_ int
>    Handle to the window to retrieve the Device Context from or None


***
# GetDCBrushColor
```py
def GetDCBrushColor(hdc: HDC) -> int:
    ...
```
## Description:
Returns the current brush color for the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to the device context


***
# GetDCOrgEx
```py
def GetDCOrgEx(hdc: HDC) -> (int, int):
    ...
```
## Description:
Returns the final translation origin for a specified device context as a point.
## Parameters:
_hdc_ HDC
>    Handle to the device context


***
# GetDCPenColor
```py
def GetDCPenColor(hdc: HDC) -> int:
    ...
```
## Description:
Returns the current pen color for the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to the device context


***
# GetDesktopWindow
```py
def GetDesktopWindow() -> HWND:
    ...
```
## Description:
Retrieves a handle to the desktop window.

***
# GetDeviceCaps
```py
def GetDeviceCaps(hdc: HDC, index: int) -> int:
    ...
```
## Description:
Returns device-specific information for the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_index_ int
>    The item to be returned


***
# GetGValue
```py
def GetGValue(color: int) -> int:
    ...
```
## Description:
Get the G value from the specified color.
## Parameters:
_color_ int
>    Color to retrieve the G value from


***
# GetLastError
```py
def GetLastError() -> int:
    ...
```
## Description:
Retrieves the last error code caused by a WinAPY function.

***
# GetObjectType
```py
def GetObjectType(h: int) -> int:
    ...
```
## Description:
Retrieves the type of the specified object.
## Parameters:
_h_ int
>    Handle to the object


***
# GetPixel
```py
def GetPixel(hdc: HDC, x: int, y: int) -> int:
    ...
```
## Description:
Gets the specified pixel's color on a device context.
## Parameters:
_hdc_ HDC
>    The device context to retrieve the pixel of.
#
_x_ int
>    The x coordinate of the pixel
#
_y_ int
>    The y coordinate of the pixel


***
# GetRGBValues
```py
def GetRGBValues(color: int) -> tuple:
    ...
```
## Description:
Returns the RGB values of a color, as a tuple of three integers.
## Parameters:
_color_ int
>    Color to retrieve the RGB values from


***
# GetRValue
```py
def GetRValue(color: int) -> int:
    ...
```
## Description:
Get the R value from the specified color.
## Parameters:
_color_ int
>    Color to retrieve the R value from


***
# GetStretchBltMode
```py
def GetStretchBltMode(hdc: HDC) -> int:
    ...
```
## Description:
Gets the current stretching mode of the specified device context.
## Parameters:
_hdc_ HDC
>    The device context to retrieve the stretching mode of


***
# GetSystemMetrics
```py
def GetSystemMetrics(int: nIndex) -> int:
    ...
```
## Description:
Retrieves the specified system metric or system configuration setting.
## Parameters:
_int_ nIndex
>    The system metric or configuration setting to be retrieved.


***
# PatBlt
```py
def PatBlt(HDC: hdc, int: x, int: y, int: w, int: h, int: rop) -> bool:
    ...
```
## Description:
Paints a rectangle on the specified device context by mixing the current brush with existing colors according to the rop argument.
## Parameters:
_HDC_ hdc
>    Handle to the device context
#
_int_ x
>    Rectangles left offset
#
_int_ y
>    Rectangles top offset
#
_int_ w
>    Rectangles right offset
#
_int_ h
>    Rectangles bottom offset
#
_int_ rop
>    The raster operation code


***
# RGB
```py
def RGB(r: int, g: int, b: int) -> int:
    ...
```
## Description:
Converts the specified RGB color to an integer passable to WinAPY functions.
## Parameters:
_r_ int
>    The R Value
#
_g_ int
>    The G value
#
_b_ int
>    The B value


***
# Rectangle
```py
def Rectangle(left:: Left, top:: Top, right:: Right, bottom:: Bottom) -> bool:
    ...
```
## Description:
Draws a rectangle using the current brush on the specified device context.
## Parameters:
_left:_ Left
>    Left offset of rectangle
#
_top:_ Top
>    Top offset of rectangle
#
_right:_ Right
>    Right offset of rectangle
#
_bottom:_ Bottom
>    Bottom offset of rectangle


***
# SelectObject
```py
def SelectObject(object: int) -> int:
    ...
```
## Description:
Sets the specified device context's current object of that objects type the specified object.
## Parameters:
_object_ int
>    Handle to the object to select


***
# SetPixel
```py
def SetPixel(hdc: HDC, x: int, y: int, color: int) -> int:
    ...
```
## Description:
Sets the specified pixel on a device context.
## Parameters:
_hdc_ HDC
>    The device context to change the pixel of.
#
_x_ int
>    The x coordinate of the pixel
#
_y_ int
>    The y coordinate of the pixel
#
_color_ int
>    The new color of the pixel


***
# SetStretchBltMode
```py
def SetStretchBltMode(hdc: HDC, int: iMode) -> int:
    ...
```
## Description:
Sets the bitmap stretching mode in the specified device context.
## Parameters:
_hdc_ HDC
>    The device context to change the stretching mode of
#
_int_ iMode
>    The new stretching mode


***
# StretchBlt
```py
def StretchBlt(hdcDest: HDC, xDest: int, yDest: int, wDest: int, hDest: int, hdcSrc: HDC, xSrc: int, ySrc: int, wSrc: int, hSrc: int, rop: int) -> bool:
    ...
```
## Description:
Copies a bitmap from a source rectangle into a destination rectangle, stretching or compressing the bitmap to fit the dimensions of the destination rectangle.
## Parameters:
_hdcDest_ HDC
>    Handle to destinations device context
#
_xDest_ int
>    Left offset of the destinations rectangle
#
_yDest_ int
>    Top offset of the destinations rectangle
#
_wDest_ int
>    Right offset of the destinations rectangle
#
_hDest_ int
>    Bottom offset of the destinations rectangle
#
_hdcSrc_ HDC
>    Handle to sources device context
#
_xSrc_ int
>    Left offset of the sources rectangle
#
_ySrc_ int
>    Top offset of the sources rectangle
#
_wSrc_ int
>    Right offset of the sources rectangle
#
_hSrc_ int
>    Bottom offset of the sources rectangle
#
_rop_ int
>    The raster operation