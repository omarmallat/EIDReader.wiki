# How to read Emirates ID data from web application, using JavaScript, Chrome extension, and desktop application?
![](https://www.edcad.ae/Files/EIDFlow.jpg)
So, as you see in the picture:
1. user click on the button in the web page
1. button will raise an event
1. content_script will listen to this event and send message to background process
1. background process will receive the message and ask chrome to run ae.eid.chrome
1. chrome will identify the application, and open ae.eid.chrome.json
1. chrome will check whether the caller is allowed or not
1. if allowed, chrome will the run the exe listed in the path attribute.
1. exe will run, read Emirates ID, copy the data to the clipboard and close.
1. background process will see that exe finish, read the clipboard and send it as a message to content_script
1. content_script will parse the JSON message, and push the data properly into the fields of the web page.