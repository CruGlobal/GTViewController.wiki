## Element Overview:

| Element Name | Description | Element Value | Optional? |
|--------------|-------------|---------------|-----------|
| title | A highly visible element placed at the top of a page. Contains elements such as number, heading and subheading. Can employ an optional peekpanel for extra text in a slide-out panel. | Contains sub-elements | yes |

## Element Attributes:

| Attribute Name | Description | Possible Values | Optional? | If Omitted... |
|----------------|-------------|-----------------|-----------|---------------|
| mode | Defines the style of the title and its contents. Single/Double refers to how many corners are rounded. Note: A peek mode title is double rounded and places the heading and subheading next to each other with a vertical line between. Peek mode also includes a smart-sizing algorithm for the heading and subheading (see satisfied-en) to minimise titular size impact. | plain, single, double, straight, clear, peek | yes | Double rounded style is used. |

## Generic Style Attributes:
Note: these attributes are used for adjustment for almost all elements, for some elements, however these are not adjustable, so they may not all work with `<title>`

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
 * [`<number>`](number)
 * [`<heading>`](heading)
 * [`<subheading>`](subheading)
 * [`<peekpanel>`](peekpanel)