## Paper size and orientation

Paper size, orientation and margins are specified as attributes of the body element.

`<body paperSize="Leter" paperOrientation="Portrait" marginTop="36" ...>`

### Supported paper sizes

Name   | Size in point
----   | -------------
Leter  |  612 X 792
Legal  |  612 X 1008
Tabloid|  792 X 1224
A4  |  595.44 X 841.68
A3  |  841.68 X 1190.88

### Supported paper orientation

- Portrait
- Landscape

### Margins
Margins are defined in paper point (1/72 of an inch). By default they are all set to 20 pt. Here is a list of possible margins:

- marginTop
- marginLeft
- marginBottom
- marginRight
- marginOffsetForEvenPages

The special margin *marginOffsetForEvenPages* is used to replicate the mirror margins of Word; it specify an offset in pt to apply on even pages (move the content to the left x pt). For duplex, you specify the correct margins for the odd pages and the offset to apply on even pages.

#### A warning about margins

Mac OS X printing does not allows to render outside the imageable area defined by the printer. If you specify a left or top margin bellow the printer minimal margins, the printer margins will be used and the resulting PDF will be offset to the right and/or bottom.

VipRiser, a virtual PDF printer has no minimum margins defined If this printer is found on the system, it will be used to make sure the specified margin are used.

It is strongly recommended to install this driver to make sure you do not experience a margin problem. [https://onflapp.wordpress.com/vipriser/](https://onflapp.wordpress.com/vipriser/)

## Scaling

A Letter page with 20 pt margins offers a printable width of 672 pt. With a 1 paper pt = 1 web px, this is way too small for most usages. The renderer will look at the content and adjust a scale to fit the rendered HTML with inside the defined printable area like most browser now do when printing.

The CSS standard is based on 96 dpi but the traditional printing is based on 72 dpi for the point definition. For optimal result and easier coordination with graphic designer, it is better to scale the HTML down to 75% when printing. This way, a pt in CSS is the same size as a pt in Illustrator or inDesign. 

By default the renderer will size the HTML view to 1.33 times the printable area of the paper with margins to force this optimal scale. If you do not want to compute and define a fixed body size, you may use a width of 100% to use the default computed width. `<body width="100%">`

How paper size, margin and scale play together:  
![](https://github.com/Kaviju/Html2PdfServer/wiki/images/paperAndMargins.png)