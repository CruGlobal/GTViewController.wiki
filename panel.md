## Element Overview:

| Element Name | Description | Element Value | Optional? |
|--------------|-------------|---------------|-----------|
| panel | A panel is the interactive part of a normal-mode or big-mode button. It is a dynamically-sized rectangle which appears and expands when it's button is tapped. It is designed to present the contents of a page in a way that hides it when not required. Only one panel can be open at any time (including peekpanels). Only one panel can be associated with a button. Panel MUST be used for big mode buttons or when no button mode is specified (normal buttons). Panels do not function for url, phone, email, or allurl mode buttons. | Contains sub-elements | yes |

## Element Attributes:

| Attribute Name | Description | Possible Values | Optional? | If Omitted... |
|----------------|-------------|-----------------|-----------|---------------|
| textalign | Alters the position of the text within the element's box. This should be passed down to children | left, center, right | yes | left alignment will be used. |

## Generic Style Attributes:
Note: these attributes are used for adjustment for almost all elements, for some elements, however these are not adjustable, so they may not all work with `<panel>`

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
 * [`<button>`](button)
 * [`<text>`](text)
 * [`<image>`](image)