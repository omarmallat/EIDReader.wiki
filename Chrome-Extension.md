The Chrome Extension I'm using is having a **content_script** and a **background process**. So why I'm using the background process?

the background process is isolated from the web pages opened in chrome. This means it cannot contact the chrome tabs directly. It has to go through the content_script that can contact both the background process and the pages opened in chrome. Being isolated, this allows it to call and EXE, and read the Clipboard data. Both functions are not allowed directly in Chrome.

# Chrome Extension Structure
 
in my case, the background file is eid.js, the content_script is content_script.js, and since I use jquery, I also add the jquery

### manifest.json
Any Chrome extension will have a manifest.json file. It lists the behavior and the permissions of the extension. In our case, I also specify the content_script files and the background file. You can notice the listing of jquery because I'm using some jquery in the content_script file.

### content_script.js
this file is playing a role of translator. it can listen to whatever happen in your web pages, and transfer these actions to background process. It can also receive messages from background process and transfer it to the web pages again. Keep in mind that your web pages cannot access the background process directly, and it has to be through content_script.

Technically, content_script will contain two listeners: one to receive messages from web pages, and another one to receive messages from background process.

### eid.js
This is where we do the main processes. Here we will call the EXE application, and here is where we read the clipboard. after that, we will send the data back to content_script, which will parse it and send it back to web pages.

Technically, this will have a listener to receive messages from content_script. Once received, it calls the EXE application asynchronously, and will wait until the EXE finish his task (Read Emirates ID, and put it in clipboard). Once finished, an event will be fired, to read the clipboard and send it to content_script to parse it and push it to the web page.

# How to register the extension?
1. Open chrome and type `chrome://extensions/`
1. press on `Load unpacked`
1. select the extension folder
1. chrome will load the extension and give it an id.
> You need the extension id later to allow it to call an exe.