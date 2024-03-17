This application requires GUI access so it need to be launched in a Aqua context (with a window server access). Settings are read from NSUserDefaults, you may set them there or as launch arguments using the syntaxt `-settingName value`. Launching the application from the Finder with no settings will starty the server with defaults configuration.

### Server settings

* **numberOfRenderers** [int] Specify the number of renderer process to create, by default 0 meaning 1 renderer per logic CPU core.
* **listenAddress** Specify the ip address the server should bind to, by default localhost only. Uses * for all local addresses.
* **listenPort** [int] Specify the port number the server should bind to, by default 1453.
* **applyPdfPostFilter** [bool] By default will send the result pdf to an external filter before returning it.
* **pdfPostFilter** [string] External filter invocation, should use full path form command, expect the input pdf in stdin and return the result on stdout.

### Post filter samples
Acrobat DC refuse to open some raw files and the program will embed full resolution images. To solve this problem, we can clean the file using ps2pdf from the ghostscript package will clean up and reduce file size. The package is easily installed with mac brew using the command ```brew install gs```. Here are the recommended post filter commands to use for ps2pdf:
- ```/opt/homebrew/bin/ps2pdf -dPDFSETTINGS=/printer - -``` on Apple silicon Mac
- ```/usr/local/bin/ps2pdf -dPDFSETTINGS=/printer - -``` on Intel Mac

### Auto start for a real server setup

Auto start is done using a system wide LaunchAgent configured to start the server in the LoginWindow and Aqua context. This also means it will be killed everytime the windows server quit (when a user login on the console or goes back to the login window). [Here is a sample launchd config file](com.kaviju.html2pdfserver.plist), install it in the `/Library/LaunchAgents` directory with root as owner and wheel as group. This file specify the default settings and start the app installed in the /Application folder.

To install, download and customize the launchd config file and install it with these commands:

```
cd directoryWhereTheLaunchdFileIsSaved
sudo mkdir /Library/LaunchAgents
sudo mv com.kaviju.html2pdfserver.plist /Library/LaunchAgents/
sudo chown root:wheel /Library/LaunchAgents/com.kaviju.html2pdfserver.plist
```
