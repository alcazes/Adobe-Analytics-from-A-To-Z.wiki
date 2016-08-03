* [Xamarin and ADBMobile plugin](#xamarin-and-adbmobile-plugin)
  * [How it works](#how-it-works)
  * [ADBMobile plugin 4.4.2](#adbmobile-plugin-442)
  * [Adobe Mobile Services Link Acquisition Tracking](#adobe-mobile-services-link-acquisition-tracking)
* [Install Xamarin](#install-xamarin)
* [Adobe Mobile Services](#adobe-mobile-services)
  * [Create an app](#create-an-app)
* [Generate ADBMobile dll with latest SDK](#generate-adbmobile-dll-with-latest-sdk)
* [Create your Xamarin app](#create-your-xamarin-app)
  * [Create android app](#create-android-app)
  * [Add Adobe Mobile Services code](#add-adobe-mobile-services-code)
  * [Update AndroidManifest.xml](#update-androidmanifestxml)

# Xamarin and ADBMobile plugin

## How it works

The xamarin plugin is simply a wrapper around the SDK.  In order for a xamarin app to use the methods in the SDK, they must be exposed in the wrapper. This means that each version of the Xamarin plugin for ADBMobile has a wrapper that expose methods introduce up to a specific Adobe Mobile Services SDK 4.x.x. 

## ADBMobile plugin 4.4.2

The current distribution of the xamarin plugin  includes version [4.4.2](https://github.com/Adobe-Marketing-Cloud/mobile-services/tree/master/sdks/Xamarin) of the SDK - methods up to that version have been exposed.  It is perfectly fine to put a newer version of the the SDK into your xamarin app ([see below for steps](#generate-adbmobile-dll-with-latest-sdk)), but the wrapper has not exposed any methods introduced after 4.4.2, and they therefore will not be callable. 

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

>A default referral receiver (com.adobe.mobile.ReferralReceiver) in the Android SDK was added in version 4.5.1 and above of the Adobe Mobile Services see [AndroidManifest.](#update-androidmanifestxml) : 

# Install Xamarin

Xamarin is now part of [Visual Studio 2015](https://www.xamarin.com/download). Once Installed, you should be able to create Android and IOS project based on Xamarin architecture in Visual Studio 2015.

# Adobe Mobile Services

## Create an app

If you have not created and configured an app in Adobe Mobile Services, do it now.
Follow the steps in the [official documentation](https://marketing.adobe.com/resources/help/en_US/mobile/t_new_app.html).

## Download Android SDK and config file

Once app is fully configured, download the android SDK under Manage App Settings.
Open the zip file and extract the following files in a folder to reuse later:
* ADBMobileConfig.json
* adobeMobileLibrary-4.11.1.jar

>You might have a different version of jar downloaded

# Generate ADBMobile dll with latest SDK

>The steps below will be for ANDROID. For IOS the steps should be similar...

1.] Got to [Adobe Mobile Services github](https://github.com/Adobe-Marketing-Cloud/mobile-services) and download the zip file

2.] Open the zip file downloaded and extract folder Xamarin

3.]Open Xamarin folder, go to ADBMobile\src\ADBMobile.XamarinAndroidBinding

4.]Open file ADBMobile.XamarinAndroidBinding.csproj and edit the following line of code towards the end of the file:

````xml
<ItemGroup>
	<EmbeddedJar Include="Jars\adobeMobileLibrary-4.4.2.jar" />
</ItemGroup>
````

TO

>You might have a different version of the jar downloaded so make sure to put correct version

````xml
<ItemGroup>
	<EmbeddedJar Include="Jars\adobeMobileLibrary-4.11.1.jar" />
</ItemGroup>
````

5.] Do the same steps in file ADBMobile.XamarinAndroidBinding.csproj.bak

6.] Now go to folder Jars : ADBMobile\src\ADBMobile.XamarinAndroidBinding\Jars
Replace the existing adobeMobileLibrary-4.x.x.jar by the one that you have downloaded

7.] Go to the folder: ADBMobile\src and run file AdobeMobileSDKBinding.sln . The project should be opened in Visual Studio 2015

8.] In the solution explorer right click on ADBMobile.XamarinAndroidBinding and click on build
Wait that the new build finish

9.] Go to ADBMobile\src\ADBMobile.XamarinAndroidBinding\bin\Debug, you will find the file ADBMobile.XamarinAndroidBinding.dll . Copy this file in the same folder as ADBMobileConfig.json for use in the app.

# Create your Xamarin app

## Create android app

1.] Open Visual Studio and click on File >> New >> Project

2.] Select Templates >> Visual C# >> Android >> Blank App (Android)

3.] In Solution Explorer, copy file ADBMobileConfig.json downloaded earlier into the folder Assets

4.]In Solution Explorer, click right on References >> Add Reference >> Browse to the location where you put the dll file generated earlier and click on add >> Select the dll and click OK

5.] You should now see the dll referenced in your References

## Add Adobe Mobile Services code

1.] Open File MainActivity.cs

2.] Add the following code in OnCreate
````c#
//Adobe Mobile Services Start
Config.DebugLogging = (Java.Lang.Boolean)true; //Set ADB debug
Config.SetContext(Application.Context); //Start lifecycle tracking
Analytics.TrackState("XAMARIN MAIN",null); //
//Adobe Mobile Services End
````

3.] Add OnResume

````c#
protected override void OnResume()
{
	base.OnResume();
	//Adobe Mobile Services Start
	Config.CollectLifecycleData(this); //Resume lifecycle tracking
}
````

4.] Add OnPause

````c#
protected override void OnPause()
{
	base.OnPause();
	//Adobe Mobile Services Start
	Config.PauseCollectingLifecycleData(); //Pause lifecycle tracking
	//Adobe Mobile Services End
}
````

5.] Add using Com.Adobe.Mobile;

6.] Final code
````c#
using System;
using Android.App;
using Android.Content;
using Android.Runtime;
using Android.Views;
using Android.Widget;
using Android.OS;
using Com.Adobe.Mobile;

namespace TestXamarin
{
    [Activity(Label = "TestXamarin", MainLauncher = true, Icon = "@drawable/icon")]
    public class MainActivity : Activity
    {
        int count = 1;

        protected override void OnCreate(Bundle bundle)
        {
            base.OnCreate(bundle);
            //Adobe Mobile Services Start
            Config.DebugLogging = (Java.Lang.Boolean)true; //Set ADB debug
            Config.SetContext(Application.Context); //Start lifecycle tracking
            Analytics.TrackState("XAMARIN MAIN",null);
            //Adobe Mobile Services End

            // Set our view from the "main" layout resource
            SetContentView(Resource.Layout.Main);

            // Get our button from the layout resource,
            // and attach an event to it
            Button button = FindViewById<Button>(Resource.Id.MyButton);

            button.Click += delegate { button.Text = string.Format("{0} clicks!", count++); Analytics.TrackAction("XAMARIN trackAction button",null); };
        }

        protected override void OnResume()
        {
            base.OnResume();
            //Adobe Mobile Services Start
            Config.CollectLifecycleData(this); //Resume lifecycle tracking
        }

        protected override void OnPause()
        {
            base.OnPause();
            //Adobe Mobile Services Start
            Config.PauseCollectingLifecycleData(); //Pause lifecycle tracking
            //Adobe Mobile Services End
        }
    }
}
````

## Update AndroidManifest.xml

1.] Open AndroidManifest.xml

2.] Add the following

````xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<receiver android:name="com.adobe.mobile.ReferralReceiver" android:exported="true">
	<intent-filter>
		<action android:name="com.android.vending.INSTALL_REFERRER" />
	</intent-filter>
</receiver>
````

>NOTE: You might have to add additional code if you are using additional features like In app messaging

## Test your app

>These steps consider that you have an android device to test, otherwise use emulator

1.]Plug in your Android device to your computer

2.]Click on play icon, it should detect your android device automatically and install your app

3.] Check the output logs and you should see Adobe Analytics image request being sent.