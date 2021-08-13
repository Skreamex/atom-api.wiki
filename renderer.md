# Methods
## Text
### void Text(bool bVertCenter, bool bHorCenter, float X, float Y, float Width, float Height, Color color, string text)

## Set Font Size
### void SetFontSize(float f) 

_note: this function sets global variable, dont forget to restore it (default size = 14)_

## Get Text Size
### GetTextSize(float font_size, float max_width, string text)
### this function will return object CTextSize

# CTextSize class
## Methods
### float W() - returns actual width
### float H() - returns actual height



## Line
### void Line(x0, y0, x1, y1, Color c, float thickness)
## Simple rect
### void Rect(float x, float y, float width, float height, Color c, float rounding float thickness)
## Rect Filled
### void RectF(float X, float Y,float Width, float Height, const Color& c, float rounding, float thickness)

## Rect Filled Multi Colored
### void RectFMC(float X, float Y, float Width, float Height, const Color& c1, const Color& c2,  const Color& c3, const Color& c4)

# Images
## CLuaImage LoadImageFromGame(string path)
### returns an instance to image
# Methods
## void Draw(float X, float Y, float Width, float Height, float Rounding, Color c)
## int Width()
## int Height()

# Example
intitialize

`local image = renderer.LoadImageFromGame("panorama/images/spellicons/abaddon_aphotic_shield_alliance_png.vtex_c")`

render

## void Draw(float X, float Y, float Width, float Height, float Rounding, const Color& c)

`image:Draw(150, 350, 150, 150, 0, Color)`
