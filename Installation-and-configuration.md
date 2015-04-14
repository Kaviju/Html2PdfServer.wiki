This application requires GUI access so it need to be launched in a Aqua context (with a window server access). Settings are read from NSUserDefaults, you may set them there or as launch arguments using the syntaxt `-settingName value`. Launching the application from the Finder with no settings will starty the server with defaults configuration.

### Server settings

* **numberOfRenderers** [int] Specify the number of renderer process to create, by default 0 meaning 1 renderer per logic CPU core.
* **listenAddress** Specify the ip address the server should bind to, by default localhost only. Uses * for all local addresses.
* **listenPort** [int] Specify the port number the server should bind to, by default 1453.

### Auto start for a real server setup

Auto start is done using a system wide LaunchAgent configured to start the server in the LoginWindow and Aqua context. This also means it will be killed everytime the windows server quit (when a user login on the console or goes back to the login window). [Here is a sample launchd config file](com.kaviju.html2pdfserver.plist), install it in the `/Library/LaunchAgents` directory with root as owner and wheel as group. This file specify the default settings and start the app installed in the /Application folder.

To install, download and customize the launchd config file and install it with these commands:

```
cd directoryWhereTheLaunchdFileIsSaved
sudo mkdir /Library/LaunchAgents
sudo mv com.kaviju.html2pdfserver.plist /Library/LaunchAgents/
sudo chown root:wheel /Library/LaunchAgents/com.kaviju.html2pdfserver.plist
```
