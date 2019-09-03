Please feel free to add any information that will help your fellow developers migrate from v2 to v3

# BREAKING CHANGE LIST

Just as a start here are the notes from the CHANGELOG - I specifically welcome a detail of any return types that people notice are wildly different

* BREAKING CHANGE: Every API call returns a Promise now (and thus no more Android constructor with async boolean argument)
  * This was required to improve module load speed, handle dynamic values, and release the main queue for iOS
* BREAKING CHANGE: Every API call with acronyms ('getIP', 'getABI' etc follows pure camel-case now, e.g. 'getIp', 'getAbi')
  * This naming style is a consensus standard. Previously APIs here were half one way half the other. Now they are consistent
  * isAirPlaneMode -> isAirplaneMode
  * getIPAddress -> getIpAddress
  * getMACAddress -> getMACAddress
  * getAPILevel -> GetApiLevel
  * getBaseOS -> getBaseOs
  * getInstanceID -> getInstanceId
  * getUniqueID -> getUniqueId
  * supportedABIs -> supportedAbis
* BREAKING CHANGE: all events prefixed with 'RNDeviceInfo_' (react-native-community/react-native-device-info/issues/620)
  * This is required as event names are a global namespace and collisions are inevitable otherwise
  * powerStateDidChange -> RNDeviceInfo_powerStateDidChange
  * batteryLevelDidChange -> RNDeviceInfo_batteryLevelDidChange
  * batteryLevelIsLow -> RNDeviceInfo_batteryLevelIsLow
* BREAKING CHANGE: Android getBuildNumber returns string like iOS (react-native-community/react-native-device-info/pull/648)
* BREAKING CHANGE: remove is24Hour, getTimezone, isAutoTimeZone and isAutoDateAndTime, getDeviceLocale, getDeviceCountry, getPreferredLocales
  * This was the result of a survey. It removes API duplication in the react-native-community modules
  * Related PR: react-native-community/react-native-localize/pull/65
  * Use yarn add https://github.com/mikehardy/react-native-localize.git#e062f0d2dc3171dc18fdb7b7139d347ad03933dc to maintain isAutoTimeZone + isAutoDateAndTime until merged
* BREAKING CHANGE: iOS switch deprecated WebView for WebKit / getUserAgent returns Promise (react-native-community/react-native-device-info/pull/757)
  * The change from WebView to WebKit was required as the API is being removed from the iOS platform
* BREAKING CHANGE: if an API is platform-specific, all non-implementing platforms will return standard values of -1, false, or 'unknown' depending on return type
  * This was how most APIs behaved before but it was not 100% - some returned null or empty string before
getPhoneNumber sometimes returned null, now it will be 'unknown' if not known

# Usage Patterns with Promises

Maybe App.js gets some extensions and they are linked here with discussion?

Maybe a quick description of how to load some things sync before rendering the root view by putting the root view render in a .then() after loading your must-have device-info? (I believe the right thing to do is to load device info in index.js and then do AppRegistry.registerComponent(your app root) in a .then block hanging off the device info calls?)