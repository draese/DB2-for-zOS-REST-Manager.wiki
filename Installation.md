You have two options to run the DB2 for z/OS REST Manager on your local Mac...
## 1) Download and run...
- Download the program from [http://www.draese.de/oliver/RESTClient/DB2RESTMgr.zip](http://www.draese.de/oliver/RESTClient/DB2RESTMgr.zip)
- UnZip the archive
- Move the program to your applications folder
- Right-Click (or hold the Cmd Key while clicking) the application
- Chose "Open" from the Context menu.
- When asked, chose to Open the application

![Open Warning](http://www.draese.de/oliver/RESTClient/open.png)

The program is digitally signed. After having it started once, you should be able to start/run it like any other application. (Might depend on your MacOS GateKeeper settings)

## 2) ...or compile and run it on your machine
As an alternative to the download option, you can compile the project yourself. You need to have XCode 8 installed on your local machine to use this option. 
- Via terminal, create a new, empty project directory and cd into it
- Get the source code to your local machine via `git clone https://github.com/draese/DB2-for-zOS-REST-Manager.git`
- Change into the project directory `cd DB2-for-zOS-REST-Manager`
- Run the `xcodebuild` command from within the same directory

After few seconds, the build should succeed. The application bundle will be stored relative to your current path location in `build/Release/DB2 for zOS REST Manager.app`. You can of course also open the project in XCode and trigger the build from there.

    ...
    Signing Identity:     "-"
    
    /usr/bin/codesign --force --sign - --timestamp=none /Users/xyz/Projects/client/DB2-for-zOS-REST-Manager/build/Release/DB2 for zOS REST Manager.app
    
    RegisterWithLaunchServices build/Release/DB2\ for\ zOS\ REST\ Manager.app
        cd /Users/xyz/Projects/client/DB2-for-zOS-REST-Manager
        builtin-lsRegisterURL /Users/xyz/Projects/client/DB2-for-zOS-REST-Manager/build/Release/DB2 for zOS REST Manager.app
    
    ** BUILD SUCCEEDED **

The code by default doesn't store user passwords (as provided on the connection settings panel) for security reasons. You can add a *define* to the active compilation conditions (on the build settings page in XCode) to override this option. Specify `STOREPASSWD` as new variable in your ACC configuration and recompile. Please note, that this isn't recommended because the password will be stored in plain text in the application settings. Only do this if you can ensure that nobody/nothing has access to your machine.