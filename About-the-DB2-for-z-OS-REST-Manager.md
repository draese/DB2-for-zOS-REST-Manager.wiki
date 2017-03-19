Recently, IBM added native REST capabilities to DB2 for z/OS in the versions 11 and 12. This allows application developers to invoke stored procedures, execute queries or perform any kind of DML using a HTTP based request. The setup of the REST functionality is fairly simple. It is described well on this [developerWorks article](https://www.ibm.com/developerworks/community/blogs/e429a8a2-b27f-48f3-aa73-ca13d5b69759/entry/DB2_for_z_OS_Native_DDF_REST_services?lang=en).
But to list the available services, register a new one (based on your SQL) or also to drop a service, you have to issue your REST based management calls via whatever test REST client yourself. This can be cumbersome and it might be easy to forget the required JSON keys. That's why I developed this simple MacOS management client. It doesn't have any prerequisite (i.e. JCC) because it by itself uses the DB2 REST functionality to manage the services.
When started, you're asked to provide connect settings. These are the host name and port of your DB2 server - same same values that you get shown by the DISPLAY DDF command output. REST doesn't use any new port - the normal DB2 DDF port now also accepts the REST calls.

![The connect panel](http://www.draese.de/oliver/RESTClient/connect.png)



