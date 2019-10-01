The server implements a basic HTTP server to receive commands and returns PDF documents.

The server listen to the ip address and port specified in the launch arguments (or NSUserDefaults preferences). 

There is two level of raw HTTP API. The first is very easy to integrate using only GET requests. The full version uses POST request and support all features.

The HTML source are always fetched using URLs, `file:` is supported.

The response is the PDF file.

### Simple API

The simple API is a GET request and support only a single html source. 

The server supports these GET params:

- **url=[urlEncodedURL]** Specify the location of the html source to fetch.
- **withRendererInfos=1** Request the addition of the rendered logs and informations. These are appended in the PDF in new pages.

The request to get a PDF of your GitHub home page on the default server configuration is : (works in local browser)

```
http://localhost:1453/?url=http%3A%2F%2Fwww.github.com
```
With renderer information:  

```
http://localhost:1453/?withRendererInfos=1&url=https%3A%2F%2Fwww.github.com
```


### Full API

The full API is based on a POST requests that contains a list of commands separated by a new line `\n`. The  `Content-Length` header is mandatory in the request. 

To save a pdf version of your GitHub home page with curl:

```
curl -o github.pdf -d 'renderPdfAtUrl:https://www.github.com' http://localhost:1453
```
With renderer information:  

```
curl -o github.pdf -d $'renderPdfAtUrl:https://www.github.com\naddRendererInfos' http://localhost:1453
```

#### Supported commands

- **renderPdfAtUrl:*completeUrlOfTheSource***  
Add the rendered PDF of the source to the final document.

- **appendPdfAtUrl:*completeUrlOfTheDocument***  
Add a PDF to the final document.

- **ensureEvenPageCount**  
Make sure the next document begin on an odd page (front side of paper) when assembling a batch duplex print job.

- **insertBlankPage**  
Add a blank page to the final document.

- **setCurrentPageNumber:*pageNumber***  
Specify the current page number. The initial page number can also be overided in the html body attribute `firstPageNumber`. 

- **setOutputFilter:*filterName***  
Apply a Quartz filter to the final PDF before returning it. Filter name is the .qfilter file name without exensios. Filter are searched inside app resources then in '/Library/Filters/' then in '/System/Library/Filters/'. Included filters in app are 75avg, 75low, 110avg, 150avg, 150low, 300avg, 300low where the first part is the reduced dpi and the second part if the jpeg quality used.

- **addRendererInfos**  
Add the renderer information pages to the final document.

- **sendBasicResponse**  
This command may only appear one time, command processing stop after the response is sent. The server will automatically add this command if absent from the request.


