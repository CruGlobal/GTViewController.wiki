##  Welcome to the GTViewController wiki!

This and the subsquent pages outline (hopefully in simple terms) how to create interactive booklet elements for our God Tools mobile app.
If you have experience with HTML, or XML, this should be very easy. If not, don't worry, we designed it with you in mind. It will probably be best to start with some existing pages, then just modify it to see how it works.
Very basically, things go like this:

`<elementname attribute1="true" attribute2="34">Element Value</elementname>`

## Element Structure:

Below are links to each element, formatted in their heirarchy...
The first element in every page is the `<page>` element.
`<title>`, `<button>`, `<text>`, `<image>` and `<question>` elements then go inside the `<page>` element, and so on.
This nesting structure is strict, if elements are not inside the correct elements they won't work.

***

[`<page>`](page)<br />
&nbsp;&nbsp;&nbsp;&nbsp;[`<title>`](title)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<heading>`](heading)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<number>`](number)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<peekpanel>`](peekpanel)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<subheading>`](subheading)<br />
&nbsp;&nbsp;&nbsp;&nbsp;[`<button>`](button)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<buttontext>`](buttontext)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<image>`](image)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<panel>`](panel)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<button>`](button)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<image>`](image)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`<text>`](text)<br />
&nbsp;&nbsp;&nbsp;&nbsp;[`<text>`](text)<br />
&nbsp;&nbsp;&nbsp;&nbsp;[`<image>`](image)<br />
&nbsp;&nbsp;&nbsp;&nbsp;[`<question>`](question)<br />

## A Note On Page Design:

We have designed the XML elements to be as simple to set up as possible; to require no complex parameters to create a simple, effective interactive booklet.
However, we realise that in some cases, the automatic layout will not be sufficient, or you may want to tweak the page design.
So we have created the attributes below, which can be applied to almost all elements, to adjust the size and position of the element.
You may have to use a bit of trial-and-error to get it looking the way you like, but until we make a graphic page design utility, it is the only method to do so.
Thanks for your patience, and feel free to send any questions about the XML or page/content creation to [mobile.apps@cru.org](mailto:mobile.apps@cru.org).
-Tom & Harro.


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