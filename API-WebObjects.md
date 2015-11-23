The [Html2PDFService class](https://github.com/Kaviju/Html2PdfServer/blob/master/SampleWebObjectsApp/Sources/html2pdfserver/sampleapp/Html2PDFService.java) is provided in the sample WebObjects application.

### Properties required

- **html2pdfReadTimeout** : an int that set the timeout for the server connection in ms. By default 15000 ms.

- **html2pdfServers** : A list of available server URLs. By default only "http://localhost:1453/".

If multiple servers are specified, the second one is only used if the first one is not available or timeout, the third one of the second fail, ... 


### Usage

A Html2PDFService.Request object is used to specify the commands required to create the final document.

All command methods returns the request object to allow commands chainning.

```java
Request pdfRequest = Html2PDFService.createRequest();
pdfRequest.addComponent(currentPage);
```
Can be put on a single line
```java
Request pdfRequest = Html2PDFService.createRequest().addComponent(currentPage);
```
To create a PDF of the current page:

```java
public WOActionResults pdfVersionOfCurrentPage() {
	WOComponent currentPage = context().page();
		return Html2PDFService.createRequest().addComponent(currentPage).createInlineViewResponse(currentPage.name()+".pdf");
	}
```

#### Server command methods

```public Request addComponent(WOComponent component)```  
Append a component response to the final document.

```public Request addDirectAction(String actionName, NSDictionary<String, Object> params)```  
Append a direct action response to the final document.

```public Request addPdfFromResource(String filename)```
```public Request addPdfFromResource(String filename, String framework)```
Append a pdf document from the application or framework resources to the final document.

```public Request setCurrentPageNumber(int pageNumber)```  
Set the current page number for the next source.

```public Request ensureEvenPageCount()```  
Make sure the next document begin on an odd page (front side of paper) when assembling a batch duplex print job.

```public Request addBlankPage()```  
Add a blank page to the final document.

```public Request addRendererInfos()```  
Add the renderer infos to the final document.

```public Request fetchPdfFromServer()```  
Send the request to the server and wait for the pdf data. This method is optional, it will be executed automatically when required.

#### Getting pdf data methods

```public byte[] getPdfData()```  
Get the pdf as raw data.

```public ERXResponse createInlineViewResponse(String fileName)```  
Create a response for displaying the PDF inside the browser window.

```public ERXResponse createDownloadResponse(String fileName)```  
Create a response for downloading the PDF document.


