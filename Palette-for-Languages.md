# About

The palette should be organized with classes named `ColorScheme`, `Color`, `RgbValue`, an enum `ColorId`.

To get a list of colors of each palette you can use `get_panther_palette` and `get_lynx_palette`. The function names should have proper casing depending on the language. For example on Kotlin it should be `getPantherPalette`.

To get a color directly you can use `get_panther_color` or `get_lynx_color` and pass the `ColorId` to it.

# Code Structure
## Classes
### ColorScheme
|Field|Type|Description|
|--|--|--|
|panther|List of `Color`|A list containing all colors from panther palette|
|lynx|List of `Color`|A list containing all colors from lynx palette|

### Color
|Field|Type|Description|
|--|--|--|
|name|String|The name of the color|
|hex|String|The corresponding hex color|
|rgb|`RgbValue`|An object containing the RGB value|

### RgbValue
|Field|Type|Description|
|--|--|--|
|display|String|The display rgb. Something like `rgb(255,255,255)`|
|r|Int|The red value of the color|
|g|Int|The green value of the color|
|b|Int|The blue value of the color|

### Enums
ColorId
```rust
N0,
N1,
N2,
N3,
N4,
T0,
T1,
T2,
T3,
Red,
Orange,
Yellow,
Green,
NeonGreen,
Cyan,
Blue,
Purple,
Pink,
```

## Functions
|Function|Returns|Description|
|--|--|--|
|get_monocode_scheme()|`ColorScheme`|Returns the color scheme containing both palettes|
|get_panther_palette()|List of `Color`|Returns a list of colors from the panther palette|
|get_lynx_palette()|List of `Color`|Returns a list of colors from the lynx palette|
|get_panther_color(`ColorId`)|`Color`|Returns the color from the panther palette given a ColorId|
|get_lynx_color(`ColorId`)|`Color`|Returns the color from the lynx palette given a ColorId|

# Json
Behind the scenes the color values should come directly from the Json on the [scheme repository](https://github.com/Mono-Code-Scheme/scheme/tree/main/scheme).

# Example
For a more practical example you can check out the [rust](https://github.com/Mono-Code-Scheme/scheme-rs) port.