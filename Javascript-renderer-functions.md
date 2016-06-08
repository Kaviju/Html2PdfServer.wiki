The renderer create a **Html2PdfRenderer** bridge object to receive commands from Javascript inside the page.

This object is accessible using ```window.Html2PdfRenderer```

To uses the same code for browser and PDF rendering, encapsulate the calls inside a block that verify the presence of the object before using it like this:

```
if (typeof window.Html2PdfRenderer !== 'undefined') {
	window.Html2PdfRenderer.startRenderingManually();
}
```

The Renderer also replace window.requestAnimationFrame by a javascript timeout because requestAnimationFrame is not called when the WebView is offscreen. This substitution should works transparently but may be less efficient than the native code.


###Supported functions

- **startRenderingManually()**  
Notify renderer the page will start the rendering process. Note that a maximum of 1.0 second is given before the rendering will start automatically anyway.

- **startRendering()**  
Tells the renderer the page is ready to render.

- **logMessage(aMessage)**  
Add a message to the renderer Infos.


## Sample usage to gave 100ms for rendering

Somewhere is the page, add this script:

```
if (typeof window.Html2PdfRenderer !== 'undefined') {
	window.Html2PdfRenderer.startRenderingManually();
}
```

In your onload handler:
```
if (typeof window.Html2PdfRenderer !== 'undefined') {
	setTimeout(function(){window.Html2PdfRenderer.startRendering();}, 100);
}
```
