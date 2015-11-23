## LongRunningTaskRemoteNotificationExample

A minimized project that demonstrates how use Apple Push Notifications as remote notifications to implement long running tasks.  The project has two major pieces:
- a python webserver program run on a host accessible to your iOS device
- an xcode project that will be deployed and run on your iOS device

### Configuring python webserver program

The webserver program `notify.py` needs a great deal of customization to work:
- a `...Cert.pem` file must be created and in same directory as `notify.py`
- a `...Key.pem` file must be created and in same directory as `notify.py`
- a token given to the iOS app at runtime and displayed in the console log output must be added to `notify.py`

The creation of the `.pem` files is non-trivial:
- create a certificate signing request using OSX's Keychain Access tool                                                            
- create a new app via the iOS Developer Center                                                                                    
- create a development SSL certificate for app via the iOS Developer Center                                                        
- download the development SSL certificate to your OSX machine                                                                     
- create an SSL certificate `.pem` file via openssl and the SSL certificate you download on your OSX machine (this is the `...Cert.pem` file)
- create a private key `.pem` file via the certificate signing request, and .pem SSL certificate (this is the `...Key.pem` file)
an excellent tutorial on how to set up the `.pem` files can be found [here](http://www.raywenderlich.com/32960/apple-push-notification-services-in-ios-6-tutorial-part-1).

### Running the python webserver program
Once the `notify.py` file has been configured correctly a run of the program looks like this:

    bowsprit:PyAPNS bdugan$ python notify.py
    Creating APNS
    Registering response listener
    Sending notification
    Enter PEM pass phrase:
    Waiting for program to end (takes about a minute to timeout)

As a result of running the program a notification will be sent to the iOS app `edu.stonehill.LongRunningTaskRemoteNotificationExample` running on your iOS device.  You can view this notification outside of the app by looking here:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskRemoteNotificationExample/Screenshot.png" height=500/>

The xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback) or standalone after deployed to an iOS device. After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskFetchExample/Screenshot.png" height=500/>

- `State`: Ready, Fetching
- `Time(s)`: time elapsed since background fetch began
- `URL`: enter the domain name or IP address of the web server you will upload the file to
- `Data`: the server response from the fetch request

To start the long running task background fetch use the xcode `Debug -> Simulate Background Fetch`.  This will put the application in the background and invoke `UIApplicationDelegate -> application:performFetchWithCompletionHandler:` which will start the background fetch.  

**NOTE:** do not put the application in the background manually (e.g. via the home button on the iOS device).  If you do this then the xcode `Debug -> Simulate Background Fetch` will not work.

To get feedback about the background fetch you can use a network proxy via OSX terminal window command `rvictl -s [your ios device UDID]` and Wireshark (on network device rvi0) to watch network traffic you can see the data task upload is occurring.  Tell Wireshark to filter only traffic between the phone, the ip address of the server you are uploading the document to, and the port the server is listening on:
<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskFetchExample/Wireshark.png" height=500/>

When you see the HTTP Response (200) and fin,ack (from the background fetch task running on the ios device) appear in the Wireshark capture the background fetch task is complete.

After `UIApplicationDelegate -> application:performFetchWithCompletionHandler:` completes and the background fetch task completes the following methods are called (in this order):
- `NSURLSessionDataDelegate -> URLSession:dataTask:didReceiveResponse:completionHandler:`
- `NSURLSessionDataDelegate -> URLSession:dataTask:didReceiveData:`
- `NSURLSessionTaskDelegate -> URLSession:task:didCompleteWithError:`

The user interface is updated with a new status and a string version of the response from the server.

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskFetchExample/ScreenshotII.png" height=500/>

Additionally output from the console during the execution of the app looks like this:

    2015-11-17 11:13:27.204 LongRunningTaskFetchExample[206:6560] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-17 11:13:27.271 LongRunningTaskFetchExample[206:6560] -[AppDelegate applicationDidBecomeActive:]
    2015-11-17 11:13:34.730 LongRunningTaskFetchExample[206:6560] -[AppDelegate applicationWillResignActive:]
    2015-11-17 11:13:34.735 LongRunningTaskFetchExample[206:6560] -[AppDelegate applicationDidEnterBackground:]
    2015-11-17 11:13:35.774 LongRunningTaskFetchExample[206:6560] -[AppDelegate application:performFetchWithCompletionHandler:] begin fetch
    2015-11-17 11:13:35.779 LongRunningTaskFetchExample[206:6560] State: Background, BackgroundTimeRemaining: 28.954397
    2015-11-17 11:13:35.798 LongRunningTaskFetchExample[206:6560] State: Background, BackgroundTimeRemaining: 28.942942
    2015-11-17 11:13:35.799 LongRunningTaskFetchExample[206:6560] -[AppDelegate application:performFetchWithCompletionHandler:] end fetch
    2015-11-17 11:13:36.273 LongRunningTaskFetchExample[206:6690] -[AppDelegate URLSession:dataTask:didReceiveResponse:completionHandler:]: <NSHTTPURLResponse: 0x165c7870> { URL: http://10.157.239.129:42000/ } { status code: 200, headers {
    "Content-Length" = 101;
    "Content-Type" = "text/html";
    Date = "Tue, 17 Nov 2015 16:13:36 GMT";
    Server = "BaseHTTP/0.3 Python/2.7.10";
    } }
    2015-11-17 11:13:36.277 LongRunningTaskFetchExample[206:6690] -[AppDelegate URLSession:dataTask:didReceiveData:]: <html><head><title>GET RESPONSE</title></head><body><p>The fetch data was uploaded.</p></body></html>
    2015-11-17 11:13:36.279 LongRunningTaskFetchExample[206:6690] State: Background, BackgroundTimeRemaining: 28.453642
    2015-11-17 11:13:36.286 LongRunningTaskFetchExample[206:6690] -[AppDelegate URLSession:task:didCompleteWithError:] succeeded with response: <NSHTTPURLResponse: 0x165c7870> { URL: http://10.157.239.129:42000/ } { status code: 200, headers {
    "Content-Length" = 101;
    "Content-Type" = "text/html";
    Date = "Tue, 17 Nov 2015 16:13:36 GMT";
    Server = "BaseHTTP/0.3 Python/2.7.10";
    } }

Results of experimentation show that your iOS app has **30 seconds** from the moment `UIApplicationDelegate -> application:performFetchWithCompletionHandler:` is invoked to complete the fetch and process the response from the server.