## Element Overview:

| Element Name | Description | Element Value | Optional? |
|--------------|-------------|---------------|-----------|
| question | A block of bold, italic text, located at the bottom of the page. Useful for posing a question to the reader, to transition them to the content of the next page. Normal page elements are automatically distributed evenly between the top of the question and the bottom of the title. | Text | yes |

## Element Attributes:

| Attribute Name | Description | Possible Values | Optional? | If Omitted... |
|----------------|-------------|-----------------|-----------|---------------|
| mode | Defines the style of the question element. The only option is straight, which renders the question with a white background, and coloured, centered, bold, non-italic text. | straight, clear | yes | clear style is used |
| modifier | Defines the style of the text. | normal, bold, italics, bold-italics | yes | The style is normal, unmodified text. |
| align | Alters the position of the element's box on the page | left, center, right | yes | The default position is used (offsets will still apply). |
| textalign | Alters the position of the text within the element's box on the page | left, center, right | yes | left alignment will be used. |
| color | Alters the color of the text | Hex value with optional alpha value on the end | yes | Default color used (white in most cases). |

## Generic Style Attributes:
Note: these attributes are used for adjustment for almost all elements, for some elements, however these are not adjustable, so they may not all work with `<question>`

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