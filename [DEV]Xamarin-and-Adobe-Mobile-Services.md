* [Xamarin and ADBMobile plugin](#xamarin-and-adbmobile-plugin)
  * [How it works](#how-it-works)
  * [ADBMobile plugin 4.4.2](adbmobile-plugin-4\.4\.2)

# Xamarin and ADBMobile plugin

## How it works

The xamarin plugin is simply a wrapper around the SDK.  In order for a xamarin app to use the methods in the SDK, they must be exposed in the wrapper. This means that each version of the Xamarin plugin for ADBMobile has a wrapper that expose methods introduce up to a specific Adobe Mobile Services SDK 4.x.x. 

## ADBMobile plugin 4.4.2

Our current distribution of the xamarin plugin includes version 4.4.2 of the SDK - methods up to that version have been exposed.  It is perfectly fine to put a newer version of the the SDK into your xamarin app, but the wrapper has not exposed any methods introduced after 4.4.2, and they therefore will not be callable. 

Since there aren’t any methods that you need to call to get v3 of acquisition, we think it is possible to use this version of acquisition link in XAMARIN APP, if you update the SDK to the latest one and if you regenerate the dll with this new SDK.

