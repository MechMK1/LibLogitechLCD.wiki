#Warning!
The API is currently very unstable. New features might get added with every update. Be aware of what you're getting into.

***

#Class Reference
##API
API is a static class which represents Logitech's LCD API to the .NET Framework, aka. your application.
The only interaction you'll ever have with this class is calling `Initialize()` when you begin using the API and calling `DeInitialize()` when you're done

###`Initialize()`
This will initialize the API and do all the necessary stuff in the background. This method MUST be called before any other API method calls (properties are fine)! Calling any other method before the API is initialized will result in an Exception. Upon successful initialization, the property `API.IsInitialized` will be set to true.

###`Deinitialize()`
This will deinitialize the API. This method MUST be called after all other cleanup has happened and before the application exits. Calling DeInitialize while there are open connections or the API is not initialized results in an Exception. Upon successful initialization, the property `API.IsInitialized` will be set to false.

###`GetOpenConnections()`
This will return a copy of the internal Connection-IEnumerable.

###`GetOpenConnectionsCount()`
This will return the number of Connections to the API.
***

##Connection
TODO

##Keyboard
TODO

