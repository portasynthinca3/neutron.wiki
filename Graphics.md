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
**nlib name**: `_gfx_println_verbose`\
**Takes**:\
`rsi` (`p0`): pointer to a null-terminated string\
**Returns**:\
0 on success\
1 if verbose mode is turned off

### 1 - Get screen resolution
**nlib name**: `_gfx_get_res`\
**Takes**:\
nothing\
**Returns**:\
serialized `p2d_t` (the screen resolution)

### 2 - Flip buffers
All graphics operations are being applied to the secondary buffer. This operation transfers data in the secondary buffer to the main display buffer.\
**nlib name**: `_gfx_flip`\
**Takes**:\
nothing\
**Returns**:\
nothing

### 3 - Fill
Fills the entire buffer with one color\
**nlib name**: `_gfx_fill`\
**Takes**:\
`rsi` (`p0`): serialized `color32_t` (color to fill the screen with)\
**Returns**:\
nothing

### 4 - Fill rectangle
Fills a rectangle with one color\
**nlib name**: `_gfx_fill_rect`\
**Takes**:\
`rsi` (`p0`): serialized `color32_t` (color to fill the rectangle with)\
`rdx` (`p1`): serialized `p2d_t` (coordinate of the top-left corner of the rectangle)\
`r8` (`p2`): serialized `p2d_t` (size of the rectangle)\
**Returns**:\
nothing

### 5 - Draw rectangle
Draws a rectangle border with one color\
**nlib name**: `_gfx_draw_rect`\
**Takes**:\
`rsi` (`p0`): serialized `color32_t` (color to draw the rectangle with)\
`rdx` (`p1`): serialized `p2d_t` (coordinate of the top-left corner of the rectangle)\
`r8` (`p2`): serialized `p2d_t` (size of the rectangle)\
**Returns**:\
nothing

### 6 - Draw raw image
Draws a raw image\
**nlib name**: `_gfx_draw_raw`\
**Takes**:\
`rsi` (`p0`): serialized `p2d_t` (coordinate of the top-left corner of the image)\
`rdx` (`p1`): serialized `p2d_t` (size of the image)\
`r8` (`p2`): pointer to the raw image data\
**Returns**:\
nothing

### 7 - Text bounds
Calculates a bounding box for the supplied UTF-8 string\
**nlib name**: `_gfx_text_bounds`\
**Takes**:\
`rsi` (`p0`): pointer to the null-terminated string\
**Returns**:\
serialized `p2d_t` (bounding box of the text)

### 8 - Print string
Prints a UTF-8 string\
**nlib name**: `_gfx_draw_str`\
**Takes**:\
`rsi` (`p0`): pointer to the null-terminated string\
`rdx` (`p1`): serialized `p2d_t` (position of the top-left corner)\
`r8` (`p2`): upper 32 bits: serialized `color32_t` (foreground color), lower 32 bits: serialized `color32_t` (background color)\
**Returns**:\
serialized `p2d_t` (bounding box of the text)