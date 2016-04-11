## Element Overview:

| Element Name | Description | Element Value | Optional? |
|--------------|-------------|---------------|-----------|
| page | Defines the page and its style, contains the page elements such as buttons and text. | Contains sub-elements | no |

## Element Attributes:

| Attribute Name | Description | Possible Values | Optional? | If Omitted... |
|----------------|-------------|-----------------|-----------|---------------|
| color | Defines the background color of the page. | Hexadecimal RGB color value | yes | Background color set to horrible yellow. |
| shadows | Sets if the page top and bottom shadows are applied. Useful for the about page. | yes | yes | Shadows are applied. |
| backgroundimage | Defines a .png image to display in the background of the page above the background color. Image files must be .png format: 320x460 (name.png) and 640x920 (name@2x.png) for retina devices, located in Packages/packagename/images. | Filename (.png) | yes | No background image is applied, background color is visible. |
| watermark | Defines a partially transparent .png image to fade into the background of the page above the background color. Included must be .png format: 320x460 (name.png) and 640x920 (name@2x.png) for retina devices, located in Packages/packagename/images. Note: The app does not alter the included image at all - a good watermark image should be completely desaturated, with a black-to-transparent filter applied, and low opacity. | Filename (.png) | yes | No watermark is applied. |

## Generic Style Attributes:
Note: these attributes are used for adjustment for almost all elements, for some elements, however these are not adjustable, so they may not all work with `<page>`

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
 * [`<title>`](title)<br />
 * [`<button>`](button)<br />
 * [`<text>`](text)<br />
 * [`<image>`](image)<br />
 * [`<question>`](question)<br />