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
# GetDesktopWindow
```py
def GetDesktopWindow() -> HWND:
    ...
```
## Description:
Retrieves a handle to the desktop window.

***
# GetLastError
```py
def GetLastError() -> int:
    ...
```
## Description:
Retrieves the last error code caused by a WinAPY function.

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