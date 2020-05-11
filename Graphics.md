## Structures and their serialization

### 2D point
```c
typedef struct {
  int32_t x; //X coordinate of the point
  int32_t y; //Y coordinate of the point
} __attribute__((packed)) p2d_t;
```
**Serialization**: `(x << 32) | y`

### RGBA32 color
```c
typedef struct {
  uint8_t r; //Red value of the color
  uint8_t g; //Green value of the color
  uint8_t b; //Blue value of the color
  uint8_t a; //Alpha (transparency) value of the color
} __attribute__((packed)) color32_t;
```
**Serialization**: `(r << 0) | (g << 8) | (b << 16) | (a << 24)`

## System call subfunction numbers

### 0 - Print a string in verbose mode
Neutron by default has this mode turned on, but it can be turned on and off. This mode is designed to print boot logs, crash logs, etc.\
**Takes**:\
`rdx` (`p1`): pointer to a null-terminated string\
**Returns**:\
0 on success\
1 if verbose mode is turned off

### 1 - Get screen resolution
**Takes**:\
nothing\
**Returns**:\
serialized `p2d_t` (the screen resolution)

### 2 - Flip buffers
All graphics operations are being applied to the secondary buffer. This operation transfers data in the secondary buffer to the main display buffer.\
**Takes**:\
nothing\
**Returns**:\
nothing

### 3 - Fill
Fills the entire buffer with one color\
**Takes**:\
`rdx` (`p1`): serialized `color32_t` (color to fill the screen with)\
**Returns**:\
nothing

### 4 - Fill rectangle
Fills a rectangle with one color\
**Takes**:\
`rdx` (`p1`): serialized `color32_t` (color to fill the rectangle with)\
`r8` (`p2`): serialized `p2d_t` (coordinate of the top-left corner of the rectangle)\
`r9` (`p3`): serialized `p2d_t` (size of the rectangle)\
**Returns**:\
nothing

### 5 - Draw rectangle
Draws a rectangle border with one color\
**Takes**:\
`rdx` (`p1`): serialized `color32_t` (color to draw the rectangle with)\
`r8` (`p2`): serialized `p2d_t` (coordinate of the top-left corner of the rectangle)\
`r9` (`p3`): serialized `p2d_t` (size of the rectangle)\
**Returns**:\
nothing

### 6 - Draw raw image
Draws a raw image\
**Takes**:\
`rdx` (`p1`): serialized `p2d_t` (coordinate of the top-left corner of the image)\
`r8` (`p2`): serialized `p2d_t` (size of the image)\
`r9` (`p3`): pointer to the raw image data\
**Returns**:\
nothing

### 7 - Text bounds
Calculates a bounding box for the supplied UTF-8 string\
**Takes**:\
`rdx` (`p1`): pointer to the null-terminated string\
**Returns**:\
serialized `p2d_t` (bounding box of the text)

### 8 - Print string
Prints a UTF-8 string\
**Takes**:\
`rdx` (`p1`): pointer to the null-terminated string\
`r8` (`p2`): serialized `p2d_t` (position of the top-left corner)\
`r9` (`p3`): upper 32 bits: serialized `color32_t` (foreground color), lower 32 bits: serialized `color32_t` (background color)\
`r10` (`p4`): pointer to the null-terminated string\
**Returns**:\
serialized `p2d_t` (bounding box of the text)

### 9 - Switch verbose mode
Enables or disables verbose mod
**Takes**:\
`rdx` (`p1`): 1 to enable, 0 to disable verbose mode\
**Returns**:\
0 on success, 1 if the value supplied is neither 1 or 0