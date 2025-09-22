#Html2PdfServer documentation

See the side bar for a complete list of pages.


## Download

Binary releases are available in the [release section](https://github.com/Kaviju/Html2PdfServer/releases) of the project.

For server installation, see this [wiki page](https://github.com/Kaviju/Html2PdfServer/wiki/Installation-and-configuration)



## Basic Usage

This server application can be used with anything able to produce HTML content. The only requirement is the HTML source and required resources need to be accessible from the server via url loading. The basic usage is to send a GET request with the url of the source as parameter to get back a PDF file of the rendered source.

For exemple opening `http://localhost:1453/?url=http%3A%2F%2Fwww.apple.com` in a browser on a computer running the server with default setting will display a PDF of the apple.com home page.

Add `&withRendererInfos=1` to request the debug informations page. This page will be added at the end of the document.

## Server status query

To retrieve the current server status formatted in json, fetch this url (adjust with your server config) `http://localhost:1453/status`
