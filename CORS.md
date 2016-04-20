CORS or [Cross Origin Resource Sharing](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing) is a browser security policy that prevents javascript from loading data from a server with a different base URL than the server that served up the javascript file.  This situation frequently happens because the WADO server is often different than the server that serves up the web app.  For example - you may be using Orthanc to serve DICOM P10 running on one machine or port (e.g. http://localhost:8042/wado/...) but your web app is running under a different web server on a different machine or port (e.g. http://localhost:8080/myCoolWebApp).  

To identify if this is the problem, check your browser console for a console warning related to CORS.  

Workarounds:

1. Add support for CORS to your WADO server
2. Run a CORS Proxy
3. Start your web browser with CORS disabled
4. Run your web app from your WADO Server
