Page headers and footers are supported by creating a page template html document with an iframe that contains the main document content.

This template system is very flexible, it allows fixed content everywhere around the main document. The only restrictions are : 

- The main document zone is rectangle (an iframe)
- It is inside a fixed fixed size bloc element.

### Page template structure:  
![](images/pageTemplate.png)

The iframe height will be adjusted on every page to the computed content height for this page. The iframe need to be inside a fixed dimension block element to ensure constant page template footer position.


### Put everything in one document

Iframe content is normally loaded from another URL but this add unnecessary complexity. A simple work around is to put the iframe content inside an hidden xmp block and add this small script to the page that will copy the content inside the iFrame. Any block element can be used but xmp is recommended because it does not parse their content so any javascript will not be executed before being moved inside the final location. 


```html
	<html>
	<head>
	...
		<script>
			// Copy the content of the hidden div to the iFrame
			function copyContent()
			{
				var headHtml = document.getElementsByTagName("head")[0].innerHTML;
		
				var elemDiv = document.getElementById("PdfContentBlock");
				var contentHTML = elemDiv.innerHTML;
		
				var elemFrame = document.getElementById("contentFrame");
				var doc = elemFrame.contentDocument;
		
				if (doc == undefined || doc == null){
					doc = elemFrame.contentWindow.document;
				}
				doc.open();
				doc.write('<!DOCTYPE HTML><html>');
				doc.write('<head>');
				doc.write(headHtml);
				doc.write('</head><body>');
				doc.write(contentHTML);
				doc.write('</body></html>');
				doc.close();
			}
			window.addEventListener("load", copyContent, false);
		</script>
	...
	</head>
	<body marginTop="20" marginBottom="30" marginLeft="30" marginRight="30" width="100%">
		Page template HTML
		<xmp id = "PdfContentBlock" style = "display:none;">
		</xmp>
	</body>
	</html>
```


### Available variables

Before rendering a page, the server will search elements with special names and replace their innerText with the current value. Usually, a span is used like this `<span class="cssClass" name="pageNumber"></span>`

Supported variables :
- `name = "pageNumber"`
- `name = "lastPageNumber"`

**Warning:** *totalPageNumber* is the last page number of the current html source. Do not use it for document merged from multiple html sources.


### Hide or show content condition
The page template will be scanned to adjust the *display** definition of elements with these **css class** based on the current page number and the document length:

- `class = "showOnFirstPage"`
- `class = "hideOnFirstPage"`
- `class = "showOnLastPage"`
- `class = "hideOnLastPage"`

The server will add `display: none` to the element style when the element should not be visible and set back to it default with visible.

**Warning:** `display: none` completely remove the element from the layout, if you apply this to a bloc element, your layout may change.
