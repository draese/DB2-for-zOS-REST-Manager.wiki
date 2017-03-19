Install the client, using the procedure described on the [Installation page](https://github.com/draese/DB2-for-zOS-REST-Manager/wiki/Installation). When started, you're asked to provide connect settings. These are the host name and port of your DB2 server - same same values that you get shown by the DISPLAY DDF command output. REST doesn't use any new port - the normal DB2 DDF port now also accepts the REST calls.

![The connect panel](http://www.draese.de/oliver/RESTClient/connect.png)

After pressing the "Get registered services" button, the application shows all currently known DB2 user REST services. The REST services from DB2's management API (register/drop/query services) are filtered out of this view.

![The services panel](http://www.draese.de/oliver/RESTClient/services.png)

The table also displays the URL (last column) that can be used by your applications to invoke the registered REST service.
By pressing the "Register new..." button, you can open a sheet that allows to specify the name (must be unique), an optional description and package name as well as the SQL statement that is supposed to be executed when the service is invoked via REST call.

![Register new...](http://www.draese.de/oliver/RESTClient/register.png)

Additional bind options can be specified by pressing the "Bind Options..." button.

![Bind Options](http://www.draese.de/oliver/RESTClient/options.png)

As soon as the "Register" button is pressed, the application tries to register your SQL as new REST service within DB2. The table with all services will be refreshed, also revealing the URL that is required to trigger your new service.
