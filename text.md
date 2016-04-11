## Element Overview:

| Element Name | Description | Element Value | Optional? |
|--------------|-------------|---------------|-----------|
| text | Places a customisable block of text in the page. To manually add a new line, just add it in the xml, no special characters are required. | Text | yes |

## Element Attributes:

| Attribute Name | Description | Possible Values | Optional? | If Omitted... |
|----------------|-------------|-----------------|-----------|---------------|
| modifier | Defines the style of the text. | normal, bold, italics, bold-italics | yes | The style is normal, unmodified text. |
| alpha | Defines the opacity of the text element. | Percentage value (e.g. `45` for 45%) | yes | The text is opaque, non-transparent. |
| size | Alters the size of the text in the text element. | Percentage of default font size (e.g. `125` for 125% of the default text size) | yes | The default text size for the element is used. |
| align | Alters the position of the element's box on the page | left, center, right | yes | The default position is used (offsets will still apply). |
| textalign | Alters the position of the text within the element's box on the page | left, center, right | yes | left alignment will be used. |
| color | Alters the color of the text | Hex value with optional alpha value on the end | yes | Default color used (white in most cases). |

## Generic Style Attributes:
Note: these attributes are used for adjustment for almost all elements, for some elements, however these are not adjustable, so they may not all work with `<text>`

| Name | Description |
|------|-------------|
| x | Absolute horizontal position, in pixels, relative to the top left corner. |
| y | Absolute vertical position, in pixels, relative to the top left corner. |
| w | Sets the width of the element, in pixels. |
| h | Sets the height of the element, in pixels. |
| xoffset | Adjusts the horizontal position of the element, in pixels, relative to the default position. |
| yoffset | Adjusts the vertical position of the element, in pixels, relative to the default position. |
| size | Sets the element's font size, as a percentage of the default size. |
| alpha | Sets the transparency of the element, as a percentage, where 100 is opaque and 0 is completely transparent. |

## Sub-Elements:
none