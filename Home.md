***
# AngleArc
```py
def AngleArc(hdc: HDC, x: int, y: int, r: int, StartAngle: float, SweepAngle: float) -> bool:
    ...
```
## Description:
Draws a line segment and an arc.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_x_ int
>    X coordinate of the center of the circle
#
_y_ int
>    Y coordinate of the center of the circle
#
_r_ int
>    The radius of the circle
#
_StartAngle_ float
>    The start angle in degrees, relative to the x-axis
#
_SweepAngle_ float
>    The sweep angle in degrees, relative to the starting angle


***
# Arc
```py
def Arc(hdc: HDC, x1: int, y1: int, x2: int, y2: int, x3: int, y3: int, x4: int, y4: int) -> bool:
    ...
```
## Description:
Draws an elliptical arc.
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
>    X coordinate of the ending point of the radial line defining the starting point of the arc.
#
_y3_ int
>    Y coordinate of the ending point of the radial line defining the starting point of the arc.
#
_x4_ int
>    X coordinate of the ending point of the radial line defining the ending point of the arc.
#
_y4_ int
>    Y coordinate of the ending point of the radial line defining the ending point of the arc.


***
# ArcTo
```py
def ArcTo(hdc: HDC, left: int, top: int, right: int, bottom: int, xr1: int, yr1: int, xr2: int, yr2: int) -> bool:
    ...
```
## Description:
Draws an elliptical arc.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_left_ int
>    X coordinate of the upper-left corner of the bounding rectangle
#
_top_ int
>    Y coordinate of the upper-left corner of the bounding rectangle
#
_right_ int
>    X coordinate of the lower-right corner of the bounding rectangle
#
_bottom_ int
>    Y coordinate of the lower-right corner of the bounding rectangle
#
_xr1_ int
>    X coordinate of the endpoint of the radial defining the starting point of the arc
#
_yr1_ int
>    Y coordinate of the endpoint of the radial defining the starting point of the arc
#
_xr2_ int
>    X coordinate of the endpoint of the radial defining the ending point of the arc
#
_yr2_ int
>    Y coordinate of the endpoint of the radial defining the ending point of the arc


***
# Beep
```py
def Beep(freq: int, duration: int) -> bool:
    ...
```
## Description:
Generates simple tones on the speaker. The function is synchronous; it performs an alertable wait and does not return control to its caller until the sound finishes.
## Parameters:
_freq_ int
>    The frequency of the sound, in hertz. This parameter must be in the range 37 through 32,767
#
_duration_ int
>    The duration of the sound, in milliseconds.


***
# BeginPath
```py
def BeginPath(hdc: HDC) -> bool:
    ...
```
## Description:
Opens a path bracket in the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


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
# CancelDC
```py
def CancelDC(hdc: HDC) -> bool:
    ...
```
## Description:
Cancels any pending operation on the specified device context.
## Parameters:
_hdc_ HDC
>    A handle to a device context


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
# CreateCompatibleBitmap
```py
def CreateCompatibleBitmap(hdc: HDC, cx: int, cy: int) -> HBITMAP:
    ...
```
## Description:
Returns a bitmap compatible with the device that is associated with the specified device context.
## Parameters:
_hdc_ HDC
>    A handle to a device context
#
_cx_ int
>    The bitmap width, in pixels
#
_cy_ int
>    The bitmap height, in pixels


***
# CreateCompatibleDC
```py
def CreateCompatibleDC(hdc: HDC) -> HDC:
    ...
```
## Description:
Creates a memory device context compatible with the specified device.
## Parameters:
_hdc_ HDC
>    Handle to the device context, or None


***
# CreateEllipticRgn
```py
def CreateEllipticRgn(x1: int, y1: int, x2: int, y2: int) -> HRGN:
    ...
```
## Description:
Creates an elliptical region.
## Parameters:
_x1_ int
>    X coordinate of the upper-left corner of the bounding rectangle of the ellipse
#
_y1_ int
>    Y coordinate of the upper-left corner of the bounding rectangle of the ellipse
#
_x2_ int
>    X coordinate of the lower-right corner of the bounding rectangle of the ellipse
#
_y2_ int
>    Y coordinate of the lower-right corner of the bounding rectangle of the ellipse


***
# CreateEllipticRgnIndirect
```py
def CreateEllipticRgnIndirect(rgnTuple: tuple) -> HRGN:
    ...
```
## Description:
Creates an elliptical region from a tuple.
## Parameters:
_rgnTuple_ tuple
>    A tuple of 4 integers containing the X coordinate of the upper-left corner of the bounding rectangle of the ellipse, Y coordinate of the upper-left corner of the bounding rectangle of the ellipse, X coordinate of the lower-right corner of the bounding rectangle of the ellipse and Y coordinate of the lower-right corner of the bounding rectangle of the ellipse.


***
# CreateHatchBrush
```py
def CreateHatchBrush(iHatch: int, color: int) -> HBRUSH:
    ...
```
## Description:
Creates a logical brush that has the specified hatch pattern and color.
## Parameters:
_iHatch_ int
>    The hatch style of the brush.
#
_color_ int
>    The foreground color of the brush that is used for the hatches. To create a color value, use the RGB function.


***
# CreatePen
```py
def CreatePen(iStyle: int, cWidth: int, color: int) -> HPEN:
    ...
```
## Description:
Creates a logical pen that has the specified style, width, and color.
## Parameters:
_iStyle_ int
>    The pen style. It can be any one of the following values; ``PS_SOLID, PS_DASH, PS_DOT, PS_DASHDOT, PS_DASHDOTDOT, PS_NULL or PS_INSIDEFRAME``
#
_cWidth_ int
>    The width of the pen
#
_color_ int
>    The color of the pen, commonly returned from the RGB function


***
# CreatePenIndirect
```py
def CreatePenIndirect(penProperties: tuple) -> HPEN:
    ...
```
## Description:
Creates a logical pen that has the specified style, width, and color from a tuple.
## Parameters:
_penProperties_ tuple
>    The touple should contain the pen style, the width of the pen as a tuple of two integers, and the color of the pen.


***
# CreatePolygonRgn
```py
def CreatePolygonRgn(points: tuple, mode: int) -> HRGN:
    ...
```
## Description:
Creates a polygon region using the specified vertices.
## Parameters:
_points_ tuple
>    Tuple of coordinates to be made into a polygon, example ((100, 100), (200, 100), (150, 200)) for a triangle
#
_mode_ int
>    ALTERNATE or WINDING


***
# CreateRectRgn
```py
def CreateRectRgn(x1: int, y1: int, x2: int, y2: int) -> HRGN:
    ...
```
## Description:
Creates a rectangular region.
## Parameters:
_x1_ int
>    X coordinate of the upper-left corner of the bounding rectangle of the rectangle
#
_y1_ int
>    Y coordinate of the upper-left corner of the bounding rectangle of the rectangle
#
_x2_ int
>    X coordinate of the lower-right corner of the bounding rectangle of the rectangle
#
_y2_ int
>    Y coordinate of the lower-right corner of the bounding rectangle of the rectangle.


***
# CreateRectRgnIndirect
```py
def CreateRectRgnIndirect(rgnTuple: tuple) -> HRGN:
    ...
```
## Description:
Creates a rectangular region from a tuple.
## Parameters:
_rgnTuple_ tuple
>    A tuple of 4 integers containing the X coordinate of the upper-left corner of the bounding rectangle of the rectangle, Y coordinate of the upper-left corner of the bounding rectangle of the rectangle, X coordinate of the lower-right corner of the bounding rectangle of the rectangle and Y coordinate of the lower-right corner of the bounding rectangle of the rectangle.


***
# CreateRoundRectRgn
```py
def CreateRoundRectRgn(x1: int, y1: int, x2: int, y2: int, w: int, h: int) -> HRGN:
    ...
```
## Description:
Creates a rounded rectangular region.
## Parameters:
_x1_ int
>    X coordinate of the upper-left rectangle.
#
_y1_ int
>    Y coordinate of the upper-left rectangle.
#
_x2_ int
>    X coordinate of the down-right rectangle.
#
_y2_ int
>    Y coordinate of the down-right rectangle.
#
_w_ int
>    Horizontal strength of the roundness.
#
_h_ int
>    Vertical strength of the roundness.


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
# DrawIcon
```py
def DrawIcon(hdc: HDC, x: int, y: int, icon: HICON) -> bool:
    ...
```
## Description:
Draws an icon or cursor into the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    The X-position to draw the icon at
#
_y_ int
>    The Y-position to draw the icon at
#
_icon_ HICON
>    The icon to be drawn


***
# DrawIconEx
```py
def DrawIconEx(hdc: HDC, x: int, y: int, icon: HICON, width: int, height: int, frame: int, brush: HBRUSH, diFlags: int) -> bool:
    ...
```
## Description:
Draws an icon or cursor into the specified device context performing the specified raster operations, and stretching or compressing the icon or cursor as specified.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    The X-position to draw the icon at
#
_y_ int
>    The Y-position to draw the icon at
#
_icon_ HICON
>    The icon to be drawn
#
_width_ int
>    The logical width of the icon or cursor.
#
_height_ int
>    The logical height of the icon or cursor.
#
_frame_ int
>    The index of the frame to draw, if hIcon identifies an animated cursor. This parameter is ignored if the icon argument does not identify an animated cursor.
#
_brush_ HBRUSH
>    A handle to a brush that the system uses for flicker-free drawing, or None.
#
_diFlags_ int
>    Additional flags


***
# Ellipse
```py
def Ellipse(left: int, top: int, right: int, bottom: int) -> bool:
    ...
```
## Description:
Draws an ellipse using the current brush on the specified device context.
## Parameters:
_left_ int
>    Left offset of ellipse
#
_top_ int
>    Top offset of ellipse
#
_right_ int
>    Right offset of ellipse
#
_bottom_ int
>    Bottom offset of ellipse


***
# EndPath
```py
def EndPath(hdc: HDC) -> bool:
    ...
```
## Description:
Closes a path bracket and selects the path defined by the bracket into the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# EnumChildWindows
```py
def EnumChildWindows(hwnd: HWND, callback: FunctionType, lParam: AnyType) -> NoneType:
    ...
```
## Description:
Enumerates the child windows that belong to the specified parent window by passing the handle to each child window, in turn, to the specified callback function. The callback function should look like this; ``def callback(hwnd, lparam)``.
## Parameters:
_hwnd_ HWND
>    Handle to a window to enumerate, or None
#
_callback_ FunctionType
>    Callback function to be called for every child window found with two arguments commonly named ``hWnd, lParam``.
#
_lParam_ AnyType
>    [optional] This argument will be passed as the lParam value for the callback function, default is set to None.


***
# EqualRgn
```py
def EqualRgn(rgn1: HRGN, rgn2: HRGN) -> bool:
    ...
```
## Description:
Checks whether two regions are equal to each other.
## Parameters:
_rgn1_ HRGN
>    The first region to be compared
#
_rgn2_ HRGN
>    The second region to be compared


***
# ExitWindows
```py
def ExitWindows() -> bool:
    ...
```
## Description:
Calls the ExitWindowsEx function to log off the interactive user.

***
# ExitWindowsEx
```py
def ExitWindowsEx(flags: int, reason: int) -> bool:
    ...
```
## Description:
Logs off the interactive user, shuts down the system, or shuts down and restarts the system. It sends the WM_QUERYENDSESSION message to all applications to determine if they can be terminated.
## Parameters:
_flags_ int
>    The shutdown type.
#
_reason_ int
>    The reason for initiating the shutdown.


***
# ExtCreatePen
```py
def ExtCreatePen(style: int, cWidth: int, logBrush: tuple, pstyle: tuple) -> HPEN:
    ...
```
## Description:
Creates a logical cosmetic or geometric pen that has the specified style, width, and brush attributes.
## Parameters:
_style_ int
>    The type can be ``PS_GEOMETRIC or PS_COSMETIC``, combine it with the OR operator with the style that can be any of the following values; ``PS_ALTERNATE, PS_SOLID, PS_DASH, PS_DOT, PS_DASHDOT, PS_DASHDOTDOT, PS_NULL, PS_USERSTYLE, PS_INSIDEFRAME``, combine it with the OR operator if the pen type is geometric with any of the following values (end cap); ``PS_ENDCAP_ROUND, PS_ENDCAP_SQUARE, PS_ENDCAP_FLAT``, if it is geometrical you should also combine it with the OR operator with any of the following values (join); ``PS_JOIN_BEVEL, PS_JOIN_MITER, PS_JOIN_ROUND``.
#
_cWidth_ int
>    The width of the pen. If the pen type is ``PS_COSMETIC`` it should be set to 1.
#
_logBrush_ tuple
>    Tuple containing 3 elements; style, color and a hatch brush.
#
_pstyle_ tuple
>    Tuple of maximum 16 ints that specifies an user-defined style, or None.


***
# FillRect
```py
def FillRect(hdc: HDC, rect: tuple, hbr: HBRUSH) -> HWND:
    ...
```
## Description:
Fills a rectangle by using the specified brush.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_rect_ tuple
>    Rectangle to be filled; tuple of 4 integers (x1, y1, x2, y2)
#
_hbr_ HBRUSH
>    Brush to paint the rectangle with


***
# FillRgn
```py
def FillRgn(hdc: HDC, rgn: HRGN, brush: HBRUSH) -> bool:
    ...
```
## Description:
Fills the specified region using the given brush.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_rgn_ HRGN
>    Region to be filled
#
_brush_ HBRUSH
>    Brush to paint the region with


***
# FlattenPath
```py
def FlattenPath(hdc: HDC) -> bool:
    ...
```
## Description:
Transforms any curves in the path that is selected into the current device context, turning curves into sequences of lines.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# FrameRgn
```py
def FrameRgn(hdc: HDC, rgn: HRGN, hbr: HBRUSH, w: int, h: int) -> bool:
    ...
```
## Description:
Draws a border around the specified region by using the specified brush.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_rgn_ HRGN
>    Handle to a region to be drawn a border around it
#
_hbr_ HBRUSH
>    Brush to paint the border with
#
_w_ int
>    Width of vertical brush strokes.
#
_h_ int
>    Height of horizontal brush strokes.


***
# GdiGetBatchLimit
```py
def GdiGetBatchLimit() -> int:
    ...
```
## Description:
Returns the maximum number of function calls that can be accumulated in the calling thread's current batch.

***
# GdiSetBatchLimit
```py
def GdiSetBatchLimit(val: int) -> int:
    ...
```
## Description:
Sets the maximum number of function calls that can be accumulated in the calling thread's current batch.
## Parameters:
_val_ int
>    The number of maxiumum number of function calls that can be accumulated in the calling thread's current batch


***
# GetArcDirection
```py
def GetArcDirection(hdc: HDC) -> int:
    ...
```
## Description:
Returns the current arc direction for the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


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
# GetBkColor
```py
def GetBkColor(hdc: HDC) -> int:
    ...
```
## Description:
Returns the current background mix mode for a specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# GetBkMode
```py
def GetBkMode(hdc: HDC) -> int:
    ...
```
## Description:
Returns the current background mix mode for a specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# GetClientRect
```py
def GetClientRect(hdc: HDC) -> tuple:
    ...
```
## Description:
Returns the coordinates of a window's client area as a tuple of four integers.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# GetCursorInfo
```py
def GetCursorInfo() -> (int, HCURSOR, (int, int)):
    ...
```
## Description:
Returns information about the global cursor.

***
# GetCursorPos
```py
def GetCursorPos() -> bool:
    ...
```
## Description:
Returns the position of the mouse cursor, in a tuple of screen coordinates (x, y).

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
# GetStockObject
```py
def GetStockObject(i: int) -> HGDIOBJ:
    ...
```
## Description:
Returns a handle to one of the stock pens, brushes, fonts, or palettes.
## Parameters:
_i_ int
>    The type of stock object to be retrieved.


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
# GetTextAlign
```py
def GetTextAlign(hdc: HDC) -> int:
    ...
```
## Description:
Returns the text-alignment setting for the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# GetTextColor
```py
def GetTextColor(hdc: HDC) -> int:
    ...
```
## Description:
Returns the text color for the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# GetTopWindow
```py
def GetTopWindow(hWnd: HWND) -> HWND:
    ...
```
## Description:
Examines the Z order of the child windows associated with the specified parent window and retrieves a handle to the child window at the top of the Z order.
## Parameters:
_hWnd_ HWND
>    A handle to the parent window whose child windows are to be examined, or None.


***
# GetWindowPlacement
```py
def GetWindowPlacement(hwnd: HWND) -> (int, int, (int, int), (int, int), (int, int, int, int)):
    ...
```
## Description:
Returns the show state and the restored, minimized, and maximized positions of the specified window.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowRect
```py
def GetWindowRect(hwnd: HWND) -> (int, int, int, int):
    ...
```
## Description:
Returns the dimensions of the bounding rectangle of the specified window.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowText
```py
def GetWindowText(hwnd: HWND) -> str:
    ...
```
## Description:
Returns the specified windows' title bar text, as an UTF-16 string.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowTextA
```py
def GetWindowTextA(hwnd: HWND) -> str:
    ...
```
## Description:
Returns the specified windows' title bar text, as an ASCII string.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowTextLength
```py
def GetWindowTextLength(hwnd: HWND) -> int:
    ...
```
## Description:
Returns the length of the specified windows' title bar text, measured from an UTF-16 string.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowTextLengthA
```py
def GetWindowTextLengthA(hwnd: HWND) -> int:
    ...
```
## Description:
Returns the length of the specified windows' title bar text, measured from an ASCII string.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowTextLengthW
```py
def GetWindowTextLengthW(hwnd: HWND) -> int:
    ...
```
## Description:
Returns the length of the specified windows' title bar text, measured from an UTF-16 string.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWindowTextW
```py
def GetWindowTextW(hwnd: HWND) -> str:
    ...
```
## Description:
Returns the specified windows' title bar text, as an UTF-16 string.
## Parameters:
_hwnd_ HWND
>    Handle to a window


***
# GetWorldTransform
```py
def GetWorldTransform(hdc: HDC) -> (float, float, float, float, float, float):
    ...
```
## Description:
Returns the current world-space to page-space transformation.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# InitiateSystemShutdown
```py
def InitiateSystemShutdown(machine: str, message: str, displayTime: int, bForceAppsClosed: bool, bRebootAfterShutdown: bool) -> bool:
    ...
```
## Description:
Initiates a shutdown and optional restart of the specified computer.
## Parameters:
_machine_ str
>    The network name of the computer to be shut down, or None to shut down the current machine.
#
_message_ str
>    The message to display before shutdown, or None.
#
_displayTime_ int
>    The length of time that the shutdown dialog box should be displayed, in seconds.
#
_bForceAppsClosed_ bool
>    Whether applications should be force closed or not.
#
_bRebootAfterShutdown_ bool
>    Whether the machine should restart or not.


***
# InitiateSystemShutdownA
```py
def InitiateSystemShutdownA(machine: str, message: str, displayTime: int, bForceAppsClosed: bool, bRebootAfterShutdown: bool) -> bool:
    ...
```
## Description:
Initiates a shutdown and optional restart of the specified computer.
## Parameters:
_machine_ str
>    The network name of the computer to be shut down, or None to shut down the current machine.
#
_message_ str
>    The message to display before shutdown, or None.
#
_displayTime_ int
>    The length of time that the shutdown dialog box should be displayed, in seconds.
#
_bForceAppsClosed_ bool
>    Whether applications should be force closed or not.
#
_bRebootAfterShutdown_ bool
>    Whether the machine should restart or not.


***
# InitiateSystemShutdownW
```py
def InitiateSystemShutdownW(machine: str, message: str, displayTime: int, bForceAppsClosed: bool, bRebootAfterShutdown: bool) -> bool:
    ...
```
## Description:
Initiates a shutdown and optional restart of the specified computer.
## Parameters:
_machine_ str
>    The network name of the computer to be shut down, or None to shut down the current machine.
#
_message_ str
>    The message to display before shutdown, or None.
#
_displayTime_ int
>    The length of time that the shutdown dialog box should be displayed, in seconds.
#
_bForceAppsClosed_ bool
>    Whether applications should be force closed or not.
#
_bRebootAfterShutdown_ bool
>    Whether the machine should restart or not.


***
# InvalidateRect
```py
def InvalidateRect(hwnd: HWND, rect: tuple, erase: bool) -> bool:
    ...
```
## Description:
Returns a handle to one of the stock pens, brushes, fonts, or palettes.
## Parameters:
_hwnd_ HWND
>    Handle to a window, or None
#
_rect_ tuple
>    Rectangle with coordinates to be redrawn (x1, y1, x2, y2), or None
#
_erase_ bool
>    Whether the background within the update region is to be erased when the update region is processed.


***
# InvertRgn
No documentation provided yet.

***
# LineTo
```py
def LineTo(hdc: HDC, x: int, y: int) -> bool:
    ...
```
## Description:
Draws a line from the current position up to, but not including, the specified point.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    X-coordinate of the line
#
_y_ int
>    Y-coordinate of the line


***
# LoadCursor
```py
def LoadCursor(hInstance: HINSTANCE, cursor: int) -> HCURSOR:
    ...
```
## Description:
Loads the specified cursor resource from the executable (.EXE) file associated with an application instance.
## Parameters:
_hInstance_ HINSTANCE
>    A handle to an instance of the module whose executable file contains the cursor to be loaded, or None.
#
_cursor_ int
>    The name of the cursor resource to be loaded.


***
# LoadCursorA
```py
def LoadCursorA(hInstance: HINSTANCE, cursor: int) -> HCURSOR:
    ...
```
## Description:
Loads the specified cursor resource from the executable (.EXE) file associated with an application instance.
## Parameters:
_hInstance_ HINSTANCE
>    A handle to an instance of the module whose executable file contains the cursor to be loaded, or None.
#
_cursor_ int
>    The name of the cursor resource to be loaded.


***
# LoadCursorFromFile
```py
def LoadCursorFromFile(fName: str) -> HCURSOR:
    ...
```
## Description:
Creates a cursor based on data contained in a file.
## Parameters:
_fName_ str
>    The source of the file data to be used to create the cursor. The data in the file must be in either .CUR or .ANI format.


***
# LoadCursorFromFileA
```py
def LoadCursorFromFileA(fName: str) -> HCURSOR:
    ...
```
## Description:
Creates a cursor based on data contained in a file.
## Parameters:
_fName_ str
>    The source of the file data to be used to create the cursor. The data in the file must be in either .CUR or .ANI format.


***
# LoadCursorFromFileW
```py
def LoadCursorFromFileW(fName: str) -> HCURSOR:
    ...
```
## Description:
Creates a cursor based on data contained in a file.
## Parameters:
_fName_ str
>    The source of the file data to be used to create the cursor. The data in the file must be in either .CUR or .ANI format.


***
# LoadCursorW
```py
def LoadCursorW(hInstance: HINSTANCE, cursor: int) -> HCURSOR:
    ...
```
## Description:
Loads the specified cursor resource from the executable (.EXE) file associated with an application instance.
## Parameters:
_hInstance_ HINSTANCE
>    A handle to an instance of the module whose executable file contains the cursor to be loaded, or None.
#
_cursor_ int
>    The name of the cursor resource to be loaded.


***
# LoadIcon
```py
def LoadIcon(hInstance: int, IconName: int) -> HICON:
    ...
```
## Description:
Loads the specified icon resource from the executable (.exe) file associated with an application instance or a predefined icon.
## Parameters:
_hInstance_ int
>    Handle to the instance whose executable file contains the icon to be loaded, or None.
#
_IconName_ int
>    The icon to be loaded, parsed as an UTF-16 string from an integer


***
# LoadIconA
```py
def LoadIconA(hInstance: int, IconName: int) -> HICON:
    ...
```
## Description:
Loads the specified icon resource from the executable (.exe) file associated with an application instance or a predefined icon.
## Parameters:
_hInstance_ int
>    Handle to the instance whose executable file contains the icon to be loaded, or None.
#
_IconName_ int
>    The icon to be loaded, parsed as an ASCII string from an integer


***
# LoadIconW
```py
def LoadIconW(hInstance: int, IconName: int) -> HICON:
    ...
```
## Description:
Loads the specified icon resource from the executable (.exe) file associated with an application instance or a predefined icon.
## Parameters:
_hInstance_ int
>    Handle to the instance whose executable file contains the icon to be loaded, or None.
#
_IconName_ int
>    The icon to be loaded, parsed as an UTF-16 string from an integer


***
# LoadImage
```py
def LoadImage(hInstance: HINSTANCE, name: int/str, type: int, width: int, height: int, fLoad: int) -> HANDLE:
    ...
```
## Description:
Loads an icon, cursor, animated cursor, or bitmap.
## Parameters:
_hInstance_ HINSTANCE
>    A handle to the module of either a DLL or executable (.exe) that contains the image to be loaded, or None.
#
_name_ int/str
>    The image to be loaded.
#
_type_ int
>    The type of image to be loaded.
#
_width_ int
>    The width, in pixels, of the icon or cursor.
#
_height_ int
>    The height, in pixels, of the icon or cursor.
#
_fLoad_ int
>    Any of the following values; ``LR_CREATEDIBSECTION, LR_DEFAULTCOLOR, LR_DEFAULTSIZE, LR_LOADFROMFILE, LR_LOADMAP3DCOLORS, LR_LOADTRANSPARENT, LR_MONOCHROME, LR_SHARED or LR_VGACOLOR``


***
# LoadImageA
```py
def LoadImageA(hInstance: HINSTANCE, name: int/str, type: int, width: int, height: int, fLoad: int) -> HANDLE:
    ...
```
## Description:
Loads an icon, cursor, animated cursor, or bitmap.
## Parameters:
_hInstance_ HINSTANCE
>    A handle to the module of either a DLL or executable (.exe) that contains the image to be loaded, or None.
#
_name_ int/str
>    The image to be loaded.
#
_type_ int
>    The type of image to be loaded.
#
_width_ int
>    The width, in pixels, of the icon or cursor.
#
_height_ int
>    The height, in pixels, of the icon or cursor.
#
_fLoad_ int
>    Any of the following values; ``LR_CREATEDIBSECTION, LR_DEFAULTCOLOR, LR_DEFAULTSIZE, LR_LOADFROMFILE, LR_LOADMAP3DCOLORS, LR_LOADTRANSPARENT, LR_MONOCHROME, LR_SHARED or LR_VGACOLOR``


***
# LoadImageW
```py
def LoadImageW(hInstance: HINSTANCE, name: int/str, type: int, width: int, height: int, fLoad: int) -> HANDLE:
    ...
```
## Description:
Loads an icon, cursor, animated cursor, or bitmap.
## Parameters:
_hInstance_ HINSTANCE
>    A handle to the module of either a DLL or executable (.exe) that contains the image to be loaded, or None.
#
_name_ int/str
>    The image to be loaded.
#
_type_ int
>    The type of image to be loaded.
#
_width_ int
>    The width, in pixels, of the icon or cursor.
#
_height_ int
>    The height, in pixels, of the icon or cursor.
#
_fLoad_ int
>    Any of the following values; ``LR_CREATEDIBSECTION, LR_DEFAULTCOLOR, LR_DEFAULTSIZE, LR_LOADFROMFILE, LR_LOADMAP3DCOLORS, LR_LOADTRANSPARENT, LR_MONOCHROME, LR_SHARED or LR_VGACOLOR``


***
# MaskBlt
```py
def MaskBlt(hdcDest: hdc, xDest: int, yDest: int, width: int, height: int, hdcSrc: hdc, xSrc: int, ySrc: int, hbmMask: HBITMAP, xMask: int, yMask: int) -> bool:
    ...
```
## Description:
Combines the color data for the source and destination bitmaps using the specified mask and raster operation.
## Parameters:
_hdcDest_ hdc
>    Handle to the destination device context.
#
_xDest_ int
>    The x-coordinate, in logical units, of the upper-left corner of the source rectangle.
#
_yDest_ int
>    The y-coordinate, in logical units, of the upper-left corner of the source rectangle.
#
_width_ int
>    The width, in logical units, of the source rectangle.
#
_height_ int
>    The height, in logical units, of the source rectangle.
#
_hdcSrc_ hdc
>    Handle to the source device context.
#
_xSrc_ int
>    The x-coordinate, in logical units, of the upper-left corner of the source bitmap.
#
_ySrc_ int
>    The y-coordinate, in logical units, of the upper-left corner of the source bitmap.
#
_hbmMask_ HBITMAP
>    A handle to a monochrome bitmap that is used to mask the colors of the source rectangle.
#
_xMask_ int
>    The x-coordinate, in logical units, of the upper-left corner of the monochrome bitmap.
#
_yMask_ int
>    The y-coordinate, in logical units, of the upper-left corner of the monochrome bitmap.


***
# MessageBeep
```py
def MessageBeep(sound: int) -> int:
    ...
```
## Description:
Plays a waveform sound. The waveform sound for each sound type is identified by an entry in the registry.
## Parameters:
_sound_ int
>    The sound to be played. The sounds are set by the user through the Sound control panel application, and then stored in the registry. Any of the Message Box icon values or 0xFFFFFFFF.


***
# MessageBox
```py
def MessageBox(hWnd: HWND, msg: str, title: str, type: int) -> int:
    ...
```
## Description:
Displays a modal dialog box that contains a system icon, a set of buttons, and a brief application-specific message, such as status or error information. The message box returns an integer value that indicates which button the user clicked.
## Parameters:
_hWnd_ HWND
>    The parent window of the Message Box, or None.
#
_msg_ str
>    The message to be displayed, as an UTF-16 string.
#
_title_ str
>    The dialog box title, as an UTF-16 string.
#
_type_ int
>    The contents and behavior of the dialog box.


***
# MessageBoxA
```py
def MessageBoxA(hWnd: HWND, msg: str, title: str, type: int) -> int:
    ...
```
## Description:
Displays a modal dialog box that contains a system icon, a set of buttons, and a brief application-specific message, such as status or error information. The message box returns an integer value that indicates which button the user clicked.
## Parameters:
_hWnd_ HWND
>    The parent window of the Message Box, or None.
#
_msg_ str
>    The message to be displayed, as an ASCII string.
#
_title_ str
>    The dialog box title, as an ASCII string.
#
_type_ int
>    The contents and behavior of the dialog box.


***
# MessageBoxW
```py
def MessageBoxW(hWnd: HWND, msg: str, title: str, type: int) -> int:
    ...
```
## Description:
Displays a modal dialog box that contains a system icon, a set of buttons, and a brief application-specific message, such as status or error information. The message box returns an integer value that indicates which button the user clicked.
## Parameters:
_hWnd_ HWND
>    The parent window of the Message Box, or None.
#
_msg_ str
>    The message to be displayed, as an UTF-16 string.
#
_title_ str
>    The dialog box title, as an UTF-16 string.
#
_type_ int
>    The contents and behavior of the dialog box.


***
# PaintRgn
```py
def PaintRgn(hdc: HDC, rgn: HRGN) -> bool:
    ...
```
## Description:
Paints the specified region by using the brush currently selected into the device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_rgn_ HRGN
>    Region to be painted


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
# PathToRegion
```py
def PathToRegion(hdc: HDC) -> HRGN:
    ...
```
## Description:
Creates a region from the path that is selected into the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# Pie
```py
def Pie(hdc: HDC, left: int, top: int, right: int, bottom: int, xr1: int, yr1: int, xr2: int, yr2: int) -> bool:
    ...
```
## Description:
Draws a pie-shaped wedge bounded by the intersection of an ellipse and two radials. The pie is outlined by using the current pen and filled by using the current brush.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_left_ int
>    X coordinate of the upper-left corner of the bounding rectangle
#
_top_ int
>    Y coordinate of the upper-left corner of the bounding rectangle
#
_right_ int
>    X coordinate of the lower-right corner of the bounding rectangle
#
_bottom_ int
>    Y coordinate of the lower-right corner of the bounding rectangle
#
_xr1_ int
>    X-coordinate of the endpoint of the first radial
#
_yr1_ int
>    Y-coordinate of the endpoint of the first radial
#
_xr2_ int
>    X-coordinate of the endpoint of the second radial
#
_yr2_ int
>    Y-coordinate of the endpoint of the second radial


***
# PlgBlt
```py
def PlgBlt(hdcDst: hdc, points: tuple, hdcSrc: hdc, xSrc: int, ySrc: int, width: int, height: int, bitmap: HBITMAP, xMask: int, yMask: int) -> bool:
    ...
```
## Description:
Performs a bit-block transfer of the bits of color data from the specified rectangle in the source device context to the specified parallelogram in the destination device context. If the given bitmask handle identifies a valid monochrome bitmap, the function uses this bitmap to mask the bits of color data from the source rectangle.
## Parameters:
_hdcDst_ hdc
>    Handle to the destination device context.
#
_points_ tuple
>    Tuple of three tuples of two ints that identify the parallelogram. Example ``((-10, 10), (20, 0), (10, -10))``.
#
_hdcSrc_ hdc
>    Handle to the source device context.
#
_xSrc_ int
>    The x-coordinate, in logical units, of the upper-left corner of the source rectangle.
#
_ySrc_ int
>    The y-coordinate, in logical units, of the upper-left corner of the source rectangle.
#
_width_ int
>    The width, in logical units, of the source rectangle.
#
_height_ int
>    The height, in logical units, of the source rectangle.
#
_bitmap_ HBITMAP
>    None or a handle to a monochrome bitmap that is used to mask the colors of the source rectangle.
#
_xMask_ int
>    The x-coordinate, in logical units, of the upper-left corner of the monochrome bitmap.
#
_yMask_ int
>    The y-coordinate, in logical units, of the upper-left corner of the monochrome bitmap.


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
def Rectangle(left: int, top: int, right: int, bottom: int) -> bool:
    ...
```
## Description:
Draws a rectangle using the current brush on the specified device context.
## Parameters:
_left_ int
>    Left offset of rectangle
#
_top_ int
>    Top offset of rectangle
#
_right_ int
>    Right offset of rectangle
#
_bottom_ int
>    Bottom offset of rectangle


***
# RedrawWindow
```py
def RedrawWindow(hwnd: HWND, rect: tuple, region: HRGN, flags: int) -> bool:
    ...
```
## Description:
Redraws a portion or the entire specified window.
## Parameters:
_hwnd_ HWND
>    Handle to a window, or None
#
_rect_ tuple
>    Rectangle with coordinates to be redrawn (x1, y1, x2, y2), or None
#
_region_ HRGN
>    Handle to a region to be redrawn, or None
#
_flags_ int
>    [optional] Redrawing flags. Default are RDW_ALLCHILDREN, RDW_ERASE and RDW_INVALIDATE


***
# ReleaseDC
```py
def ReleaseDC(hwnd: HWND, hdc: HDC) -> bool:
    ...
```
## Description:
Releases a device context, making it available to other applications.
## Parameters:
_hwnd_ HWND
>    Handle to a window to be released
#
_hdc_ HDC
>    A handle to a device context to be released


***
# RestoreDC
```py
def RestoreDC(hdc: HDC, nSavedDC: int) -> bool:
    ...
```
## Description:
Restores a device context to the specified state returned from the SaveDC function.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_nSavedDC_ int
>    The state to be restored


***
# RoundRect
```py
def RoundRect(hdc: HDC, x1: int, y1: int, x2: int, y2: int, w: int, h: int) -> bool:
    ...
```
## Description:
Draws a rectangle with rounded corners.
## Parameters:
_hdc_ HDC
>    Handle to a device context.
#
_x1_ int
>    X coordinate of the upper-left rectangle.
#
_y1_ int
>    Y coordinate of the upper-left rectangle.
#
_x2_ int
>    X coordinate of the down-right rectangle.
#
_y2_ int
>    Y coordinate of the down-right rectangle.
#
_w_ int
>    Horizontal strength of the roundness.
#
_h_ int
>    Vertical strength of the roundness.


***
# SaveDC
```py
def SaveDC(hdc: HDC) -> int:
    ...
```
## Description:
Saves the current state of the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to the device context


***
# SelectClipPath
```py
def SelectClipPath(hdc: HDC, mode: int) -> bool:
    ...
```
## Description:
Selects the current path as a clipping region for a device context, merging the new region with any existing clipping region using the specified mode.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_mode_ int
>    RGN_AND, RGN_COPY, RGN_DIFF, RGN_OR or RGN_XOR


***
# SelectClipRgn
```py
def SelectClipRgn(hdc: HDC, hrgn: HRGN) -> int:
    ...
```
## Description:
Selects a region as the current clipping region for the specified device context.
## Parameters:
_hdc_ HDC
>    A handle to a device context
#
_hrgn_ HRGN
>    A handle to a region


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
# SelectPalette
```py
def SelectPalette(hdc: HDC, hPal: HPALLETE, forceBkgd: bool) -> HPALLETE:
    ...
```
## Description:
Selects the specified logical palette into a device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_hPal_ HPALLETE
>    Handle to the logical palette to be selected
#
_forceBkgd_ bool
>    [Optional] Specifies whether the logical palette is forced to be a background palette


***
# SetArcDirection
```py
def SetArcDirection(hdc: HDC, dir: int) -> int:
    ...
```
## Description:
Sets the drawing direction to be used for arc and rectangle functions.
## Parameters:
_hdc_ HDC
>    Handle to the device context
#
_dir_ int
>    AD_COUNTERCLOCKWISE (Figures drawn counterclockwise) or AD_CLOCKWISE (Figures drawn clockwise)


***
# SetBkColor
```py
def SetBkColor(hdc: HDC, mode: int) -> bool:
    ...
```
## Description:
Sets the background mix mode of the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_mode_ int
>    OPAQUE or TRANSPARENT


***
# SetBkMode
```py
def SetBkMode(hdc: HDC, mode: int) -> bool:
    ...
```
## Description:
Sets the background mix mode of the specified device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_mode_ int
>    OPAQUE or TRANSPARENT


***
# SetCursorPos
```py
def SetCursorPos(x: int, y: int) -> bool:
    ...
```
## Description:
Moves the cursor to the specified screen coordinates.
## Parameters:
_x_ int
>    The new X-coordinate of the cursor
#
_y_ int
>    The new Y-coordinate of the cursor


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
# SetPixelV
```py
def SetPixelV(hdc: HDC, x: int, y: int, color: int) -> int:
    ...
```
## Description:
Sets the pixel at the specified coordinate to the specified color.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    The X coordinate of the pixel
#
_y_ int
>    The Y coordinate of the pixel
#
_color_ int
>    The new color of the pixel


***
# SetPolyFillMode
```py
def SetPolyFillMode(hdc: HDC, mode: int) -> int:
    ...
```
## Description:
Sets the polygon fill mode for functions that fill polygons
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_mode_ int
>    ALTERNATE or WINDING


***
# SetROP2
```py
def SetROP2(hdc: HDC, rop2: int) -> int:
    ...
```
## Description:
Sets the current foreground mix mode and returns the previous value.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_rop2_ int
>    The mixing mode


***
# SetStretchBltMode
```py
def SetStretchBltMode(hdc: HDC, iMode: int) -> int:
    ...
```
## Description:
Sets the bitmap stretching mode in the specified device context.
## Parameters:
_hdc_ HDC
>    The device context to change the stretching mode of
#
_iMode_ int
>    The new stretching mode


***
# SetTextAlign
```py
def SetTextAlign(hdc: HDC, align: int) -> int:
    ...
```
## Description:
Sets the text-alignment flags for the specified device context and returns the previous value.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_align_ int
>    The text alignment by using a mask.


***
# SetTextCharacterExtra
```py
def SetTextCharacterExtra(hdc: HDC, extra: int) -> int:
    ...
```
## Description:
Sets the intercharacter spacing for the specified device context. Returns the previous intercharacter spacing.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_extra_ int
>    The amount of extra space


***
# SetTextColor
```py
def SetTextColor(hdc: HDC, color: int) -> int:
    ...
```
## Description:
Sets the text color for the specified device context to the specified color.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_color_ int
>    Text color


***
# SetTextJustification
```py
def SetTextJustification(hdc: HDC, extra: int, count: int) -> bool:
    ...
```
## Description:
Sets the amount of space the system should add to the break characters in a string of text.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_extra_ int
>    The extra space
#
_count_ int
>    The number of break characters in the line


***
# ShowWindow
```py
def ShowWindow(hwnd: HWND, nCmdShow: int) -> bool:
    ...
```
## Description:
Sets the specified window's show state.
## Parameters:
_hwnd_ HWND
>    Handle to a window
#
_nCmdShow_ int
>    The new show state.


***
# Sleep
```py
def Sleep(dwMilliseconds: int) -> NoneType:
    ...
```
## Description:
Sleeps for the specified duration, in milliseconds.
## Parameters:
_dwMilliseconds_ int
>    The amount to wait in milliseconds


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


***
# SwitchToThisWindow
```py
def SwitchToThisWindow(hwnd: HWND, bAltTab: bool) -> NoneType:
    ...
```
## Description:
[This function is not made for general use. It can be unavailable in future versions of Windows.] Switches focus to the specified window and brings it to the foreground.
## Parameters:
_hwnd_ HWND
>    Handle to a window
#
_bAltTab_ bool
>    Specifies whether the window is being switched to using the Alt/Ctl+Tab key sequence or not.


***
# TextOut
```py
def TextOut(hdc: HDC, x: int, y: int, string: str) -> bool:
    ...
```
## Description:
Writes a string at the specified location, using the currently selected font, background color, and text color.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    The x-position where the text should be drawn at
#
_y_ int
>    The y-position where the text should be drawn at
#
_string_ str
>    The text that should be drawn, in UTF-16


***
# TextOutA
```py
def TextOutA(hdc: HDC, x: int, y: int, string: str) -> bool:
    ...
```
## Description:
Writes a string at the specified location, using the currently selected font, background color, and text color.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    The x-position where the text should be drawn at
#
_y_ int
>    The y-position where the text should be drawn at
#
_string_ str
>    The text that should be drawn, in ASCII


***
# TextOutW
```py
def TextOutW(hdc: HDC, x: int, y: int, string: str) -> bool:
    ...
```
## Description:
Writes a string at the specified location, using the currently selected font, background color, and text color.
## Parameters:
_hdc_ HDC
>    Handle to a device context
#
_x_ int
>    The x-position where the text should be drawn at
#
_y_ int
>    The y-position where the text should be drawn at
#
_string_ str
>    The text that should be drawn, in UTF-16


***
# UnrealizeObject
```py
def UnrealizeObject(h: HGDIOBJ) -> bool:
    ...
```
## Description:
Resets the origin of a brush or resets a palette.
## Parameters:
_h_ HGDIOBJ
>    Handle to an object to be reset


***
# UpdateColors
```py
def UpdateColors(hdc: HDC) -> bool:
    ...
```
## Description:
Updates the client area of the specified device context by remapping the current colors in the client area to the currently realized logical palette.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# WindowFromDC
```py
def WindowFromDC(hdc: HDC) -> HWND:
    ...
```
## Description:
Returns a handle to the window associated with the specified display device context.
## Parameters:
_hdc_ HDC
>    Handle to a device context


***
# WindowFromPhysicalPoint
```py
def WindowFromPhysicalPoint(point: tuple) -> HWND:
    ...
```
## Description:
Returns a handle to the window that contains the specified physical point.
## Parameters:
_point_ tuple
>    The point to be checked, as a tuple of two integers (x, y).


***
# WindowFromPoint
```py
def WindowFromPoint(point: tuple) -> HWND:
    ...
```
## Description:
Returns a handle to the window that contains the specified point. Returns a handle to the window if it exists at the specified point, otherwise None.
## Parameters:
_point_ tuple
>    The point to be checked, as a tuple of two integers (x, y).


***
# rand
```py
def rand() -> int:
    ...
```
## Description:
Generates a random integer.