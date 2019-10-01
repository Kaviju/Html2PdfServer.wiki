SVG can be added to HTML with img tags but this method created a resterized image and should be avoided to keep the image as vector. 

With latest WebKet (Safari), you can use svg anywhere including img tag and obtains vector images in the pdf. For older versions of WebKit, to obtain vector images in your PDFs, embed svg content directly with `svg` tags or using the object tag like this
`<object type = "image/svg+xml" data="images/tiger.svg" width="200"/>`.

### Tips with SVG files

Some SVG files need some cleanup before they can be easilly used in HTML. 

Make sure the file specify a proper viewBox in the svg node. This allows the image to be rendered on any size specified in css or html properly. The viewbox should only include the image content. If you have large amount of white or empty space around your image, viewbox is probably not properly set.



