This is a .net console application that will read the Emirates ID using the official SDK provided by the related authority. it will read it in JSON format, and push it to the windows clipboard and close. I will not go through the process in details, and I will suppose you know that. you can go through the code to understand it in details.

After loading the project in visual studio, build it to get the executable and the related files. Please note that this requires you to install the [EID SDK](https://www.ica.gov.ae/en/sdk-downloads.aspx).

after getting the EXE files and its related DLLs, you need to register that exe with chrome, so a chrome extension can call it. Chrome cannot call an EXE without having few steps done.

## How to register an application with chrome?
Add a Key to the registry by running the file `install_host.bat`. This key will have a unique name of your application, and it will point to a json file

    REG ADD "HKLM\Software\Google\Chrome\NativeMessagingHosts\ae.eid.chrome" /ve /t REG_SZ /d "%~dp0ae.eid.chrome.json" /f
> %~dp0 is the current folder from where you run the command.

so here we are saying: 
> Hey chrome... you can run the application `ae.eid.chrome`, and to know how please check the file `ae.eid.chrome.json`.

### so what is there in the `ae.eid.chrome.json`?
Two values are important to us here:
1. `path` to specify the exe file
1. `allowed_origins` to specify which chrome extension can call this exe. this is the chrome extension id.

# Summary
1. user click on the button in the web page
1. button will raise an event
1. content_script will listen to this event and send message to background process
1. background process will receive the message and ask chrome to run `ae.eid.chrome`
1. chrome will identify the application, and open `ae.eid.chrome.json`
1. chrome will check whether the caller is allowed or not
1. if allowed, chrome will the run the exe listed in the `path` attribute.
1. exe will run, read Emirates ID, copy the data to the clipboard and close.
1. background process will see that exe finish, read the clipboard and send it as a message to content_script
1. content_script will parse the JSON message, and push the data properly into the fields of the web page.
