Welcome to the PhoneWord wiki!

* Android applications lack of a single entry point. Instead, the operating system (or another application) starts any of the application's registered activities, which in turn starts the process for the application.

* Application blocks: bundled together with any number of app resources -- images, themes, helper classes...

* Activity: A screen with a user interface, similar to a web page.

* Activity state: 
1. Activity Running
2. Paused
3. Stopped/Backgrounded
4. Restarted

* Activity Re-creation in response to configuration changes, such as device is rotated or keyboard is displayed

## OnCreate 
* is the first method to be called when an activity is created. OnCreate is always overridden to perform any startup initializations that may be required by an Activity such as:
1. Creating views
2. Initializing variables
3. Binding static data to lists
* OnCreate takes a Bundle parameter, which is a dictionary for storing and passing state information and objects between activities If the bundle is not null, this indicates the activity is restarting and it should restore its state from the previous instance

## OnStart
* OnStart is always called by the system after OnCreate is finished. Activities may override this method if they need to perform any specific tasks right before an activity becomes visible such as refreshing current values of views within the activity. Android will call OnResume immediately after this method.

## OnResume
* The system calls OnResume when the Activity is ready to start interacting with the user. Activities should override this method to perform tasks such as:
1. Ramping up frame rates (a common task in game building)
2. Starting animations
3. Listening for GPS updates
4. Display any relevant alerts or dialogs
5. Wire up external event handlers
* OnResume is important because any operation that is done in OnPause should be un-done in OnResume, since it's the only lifecycle method that is guaranteed to execute after OnPause when bringing the activity back to life.

## OnPause
* is called when the system is about to put the activity into the background or when the activity becomes partially obscured. Activities should override this method if they need to:
1. Commit unsaved changes to persistent data
2. Destroy or clean up other objects consuming resources
3. Ramp down frame rates and pausing animations
4. Unregister external event handlers or notification handlers (i.e. those that are tied to a service). This must be done to prevent Activity memory leaks.
5. Likewise, if the Activity has displayed any dialogs or alerts, they must be cleaned up with the .Dismiss() method.

There are two possible lifecycle methods that will be called after OnPause:

1. OnResume will be called if the Activity is to be returned to the foreground.
2. OnStop will be called if the Activity is being placed in the background.

## OnStop
* OnStop is called when the activity is no longer visible to the user. This happens when one of the following occurs:
1. A new activity is being started and is covering up this activity.
2. An existing activity is being brought to the foreground.
3. The activity is being destroyed.

## OnDestroy
* OnDestroy is the final method that is called on an Activity instance before it's destroyed and completely removed from memory. In extreme situations Android may kill the application process that is hosting the Activity, which will result in OnDestroy not being invoked. Most Activities will not implement this method because most clean up and shut down has been done in the OnPause and OnStop methods. The OnDestroy method is typically overridden to clean up long running resources that might leak resources. An example of this might be background threads that were started in OnCreate.

* There will be no lifecycle methods called after the Activity has been destroyed.

## OnRestart
* OnRestart is called after your activity has been stopped, prior to it being started again. A good example of this would be when the user presses the home button while on an activity in the application. When this happens OnPause and then OnStop methods are called, and the Activity is moved to the background but is not destroyed. If the user were then to restore the application by using the task manager or a similar application, Android will call the OnRestart method of the activity.

* There are no general guidelines for what kind of logic should be implemented in OnRestart. This is because OnStart is always invoked regardless of whether the Activity is being created or being restarted, so any resources required by the Activity should be initialized in OnStart, rather than OnRestart.

* The next lifecycle method called after OnRestart will be OnStart.

## Bundle State
* The primary option for saving instance state is to use a key/value dictionary object known as a Bundle. Recall that when an Activity is created that the OnCreate method is passed a bundle as a parameter, this bundle can be used to restore the instance state. It is not recommended to use a bundle for more complex data that won't quickly or easily serialize to key/value pairs (such as bitmaps); rather, it should be used for simple values like strings.

* An Activity provides methods to help with saving and retrieving the instance state in the Bundle:

* OnSaveInstanceState – This is invoked by Android when the activity is being destroyed. Activities can implement this method if they need to persist any key/value state items. Save state before destroying.

* OnRestoreInstanceState – This is called after the OnCreate method is finished, and provides another opportunity for an Activity to restore its state after initialization is complete. Save state after creating.

## Bundle Limitations
* Although OnSaveInstanceState makes it easy to save transient data, it has some limitations:

* It is not called in all cases. For example, pressing Home or Back to exit an Activity will not result in OnSaveInstanceState being called.

* The bundle passed into OnSaveInstanceState is not designed for large objects, such as images. In the case of large objects, saving the object from OnRetainNonConfigurationInstance is preferable, as discussed below.

* Data saved by using the bundle is serialized, which can lead to delays.

* Bundle state is useful for simple data that doesn't use much memory, whereas non-configuration instance data is useful for more complex data, or data that is expensive to retrieve, such as from a web service call or a complicated database query. Non-configuration instance data gets saved in an object as needed. The next section introduces OnRetainNonConfigurationInstance as a way of preserving more complex data types through configuration changes.

## Intents
* Another fundamental concept in Android applications is the Intent. Android is designed around the principle of least privilege – applications have access only to the Blocks they require to work, and they have limited access to the Blocks that make up the operating system or other applications. Similarly, Blocks are loosely-coupled – they are designed to have little knowledge of and limited access to other Blocks (even blocks that are part of the same application).

* To communicate, Application Blocks send asynchronous messages called Intents back and forth. Intents contain information about the receiving Block and sometimes some data. An Intent sent from one App component triggers something to happen in another App component, binding the two App components and allowing them to communicate. By sending Intents back and forth, you can get Blocks to coordinate complex actions such as launching the camera app to take and save, gathering location information, or navigating from one screen to the next.

## AndroidManifest.XML
* When you add a Block to the application, it is registered with a special XML file called the Android Manifest. The Manifest keeps track of all Application Blocks in an application, as well as version requirements, permissions, and linked libraries – everything that the operating system needs to know for your application to run. The Android Manifest also works with Activities and Intents to control what actions are appropriate for a given Activity. These advanced features of the Android Manifest are covered in the Working with the Android Manifest guide.

* In the single-screen version of the Phoneword application, only one Activity, one Intent, and the AndroidManifest.xml were used, alongside additional resources like icons. In the multi-screen version of Phoneword, an additional Activity was added; it was launched from the first Activity using an Intent. The next section explores how Intents help to create navigation in Android applications.

* Activities are using intents to pass information, applications are using bundles with saved states to recover information.