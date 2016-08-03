* [Xamarin and ADBMobile plugin](#xamarin-and-adbmobile-plugin)
  * [How it works](#how-it-works)
  * [ADBMobile plugin 4.4.2](#adbmobile-plugin-442)
  * [Adobe Mobile Services Link Acquisition Tracking](#adobe-mobile-services-link-acquisition-tracking)

# Xamarin and ADBMobile plugin

## How it works

The xamarin plugin is simply a wrapper around the SDK.  In order for a xamarin app to use the methods in the SDK, they must be exposed in the wrapper. This means that each version of the Xamarin plugin for ADBMobile has a wrapper that expose methods introduce up to a specific Adobe Mobile Services SDK 4.x.x. 

## ADBMobile plugin 4.4.2

The current distribution of the xamarin plugin  includes version [4.4.2](https://github.com/Adobe-Marketing-Cloud/mobile-services/tree/v4.4.2-Xamarin) of the SDK - methods up to that version have been exposed.  It is perfectly fine to put a newer version of the the SDK into your xamarin app (see below for steps), but the wrapper has not exposed any methods introduced after 4.4.2, and they therefore will not be callable. 

## Adobe Mobile Services Link Acquisition Tracking

Adobe Mobile Services provides several version of link acquisition tracking and each version requires a minimum version of the Adobe Mobile Services SDK to function.

See [documentation](https://marketing.adobe.com/resources/help/en_US/mobile/c_acquisition_prerequisites.html)

| SDK Version | Legacy Acquisition Builder |	Manual Links Building | Marketing Links Builder |
| :---: | :---: | :---: | :---: |
|4.1 to 4.5|	**Yes** |	No|	No|
|4.6 to 4.9|	**Yes**|	**Yes**|	No|
|4.9 or later|	**Yes**|	**Yes**|	**Yes**|

This means that the XAMARIN ADBMobile plugin 4.4.2 can only use Legacy Link Acquisition if you are using the dll provided on Adobe Mobile Services github.

**Solution:**

Since there aren’t any methods that you need to call to get v3 of acquisition, we think it is possible to use this version of acquisition link in XAMARIN APP, if you update the SDK to the latest one and if you regenerate the dll with this new SDK.

