## Element Overview:

| Element Name | Description | Element Value | Optional? |
|--------------|-------------|---------------|-----------|
| button | An interactive element, displays the panel element when tapped, or activates a URL. | Contains sub-elements | yes |

## Element Attributes:

| Attribute Name | Description | Possible Values | Optional? | If Omitted... |
|----------------|-------------|-----------------|-----------|---------------|
| mode | Defines the style and function of the button. Big mode is for use as an image as a button, phone is for calling phone numbers, email is to compose a new email to a specified address, url is for web links, allurl is a special case to copy or share all the url buttons in a page. | big, url, phone, email, allurl | yes | The standard button style is used. |
| color | Alters the color of the text | Hex value with optional alpha value on the end | yes | Default color used (white in most cases). |

## Generic Style Attributes:
Note: these attributes are used for adjustment for almost all elements, for some elements, however these are not adjustable, so they may not all work with `<button>`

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
 * [`<image>`](image)
 * [`<panel>`](panel)