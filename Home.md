## LongRunningTaskRemoteNotificationExample

A minimized project that demonstrates how use Apple Push Notifications as remote notifications to implement long running tasks.  The project has two major pieces:
- a python webserver program run on a host accessible to your iOS device
- an xcode project that will be deployed and run on your iOS device

### Configuring python webserver program

The webserver program `notify.py` needs a great deal of customization to work:
- a `...Cert.pem` file must be created and in same directory as `notify.py` and code in `notify.py` must be updated with the name of this file.
- a `...Key.pem` file must be created and in same directory as `notify.py` and code in `notify.py` must be updated with the name of this file.
- a token given to the iOS app at runtime and displayed in the console log output must be added to `notify.py` (see **Running the iOS app** below)
- installation of the python Apple Push Notification service framework by David Jacobs

The creation of the `.pem` files is non-trivial:
- create a certificate signing request using OSX's Keychain Access tool                                                            
- create a new app via the iOS Developer Center                                                                                    
- create a development SSL certificate for app via the iOS Developer Center                                                        
- download the development SSL certificate to your OSX machine                                                                     
- create an SSL certificate `.pem` file via openssl and the SSL certificate you download on your OSX machine (this is the `...Cert.pem` file)
- create a private key `.pem` file via the certificate signing request, and .pem SSL certificate (this is the `...Key.pem` file)
an excellent tutorial on how to set up the `.pem` files can be found [here](http://www.raywenderlich.com/32960/apple-push-notification-services-in-ios-6-tutorial-part-1).

In addition you must install David Jacob's python framework for the Apple Push Notification Service located [here](https://github.com/djacobs/PyAPNs.git).  `notify.py` uses this framework.  To keep things easy, I just copied `notify.py` to the root directory of the `PyAPNs` framework.

### Running the python webserver program

NOTE: You will need to run the iOS app first to configure `notify.py` with the id of the token that links the iOS app to Apple's push notificaions (see **Running the iOS app** below).

Once the `notify.py` file has been configured correctly a run of the program looks like this:

    bowsprit:PyAPNS bdugan$ python notify.py
    Creating APNS
    Registering response listener
    Sending notification
    Enter PEM pass phrase:
    Waiting for program to end (takes about a minute to timeout)

As a result of running the program a notification will be sent to the iOS app `edu.stonehill.LongRunningTaskRemoteNotificationExample` running on your iOS device.  Outside of the app, you can use the iOS Notification center to view and manage the remote notifications.

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskRemoteNotificationExample/Screenshot.png" height=500/>

### Running the iOS app

The xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback) or standalone after deployed to an iOS device. After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskRemoteNotificationExample/ScreenshotII.png" height=500/>

- `Remote Notification Received`: a text box that displays the contents of the last remote notification that was received by the app

In addition the following output will appear in the console:

    2015-11-23 16:42:33.569 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-23 16:42:33.618 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate application:didRegisterForRemoteNotificationsWithDeviceToken:]: Copy this token to your server: <7a82c036 1064752f f1c0ba39 a1c1c109 91832ea4 402e6933 1dcfa8d8 bd244fd9>
    2015-11-23 16:42:33.620 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate applicationDidBecomeActive:]

Now follow these steps:
- copy and paste the token displayed to the variable `token_hex` in the webserver program `notify.py`
- make sure that the `...Cert.pem` and `...Key.pem` files have been properly configured and placed in the same directory as `notify.py`
- place the iOS app in the background (e.g. via the home button on the iOS device)
- run `notify.py`

You will see the following iOS app console output (the `notify.py` console output was described earlier):

    2015-11-23 16:42:33.569 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-23 16:42:33.618 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate application:didRegisterForRemoteNotificationsWithDeviceToken:]: Copy this token to your server: <7a82c036 1064752d e1c0ba39 a1c1c109 91832ea4 402e6933 1dcfa8d8 bd244fd9>
    2015-11-23 16:42:33.620 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate applicationDidBecomeActive:]
    2015-11-23 16:48:45.334 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate applicationWillResignActive:]
    2015-11-23 16:48:48.241 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate applicationDidEnterBackground:]
    2015-11-23 16:49:09.056 LongRunningTaskRemoteNotificationExample[530:181891] State: Background, BackgroundTimeRemaining: 29.955943
    2015-11-23 16:49:09.057 LongRunningTaskRemoteNotificationExample[530:181891] -[AppDelegate application:didReceiveRemoteNotification:fetchCompletionHandler:]: {
        aps =     {
            alert = "Watson, come here I need you.";
            badge = 1;
            "content-available" = 1;
        };
    }


Results of experimentation show that an iOS app that processes a remote push notification in the background has **30 seconds** from the moment `UIApplicationDelegate -> application:didReceiveRemoteNotification:fetchCompletionHandler:` is invoked to process the remote notification.

If the app processes the remote push notification in the foreground OR is launched when the user taps on a remote push notification in the iOS notification center, then the app's user interface is updated with a new status and a string version of the notification:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskRemoteNotificationExample/ScreenshotIII.png" height=500/>
