# Methods
## Text
### void AddText(bool bVertCenter, bool bHorCenter, float X, float Y, float Width, float Height, Color color, string text)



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
## void Draw(float x, float y)
## void DrawF(float x, float y, floaw width, float height)
## int Width()
## int Height()

# Example
intitialize

`local image = renderer.LoadImageFromGame("panorama/images/spellicons/abaddon_aphotic_shield_alliance_png.vtex_c")`

render

`image:Draw(150, 350)`
