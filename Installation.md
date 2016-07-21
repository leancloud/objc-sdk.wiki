There are several ways to integrate LeanCloud Objective-C SDK to your project.

## CocoaPods

CocoaPods is a popular dependency manager for Cocoa. You can install it with the following command:

```sh
$ gem install cocoapods # Maybe sudo permission is required.
```

**CocoaPods 0.39.0+** is required to integrate LeanCloud Swift SDK. Please check the version after installation.

Then, specify `AVOSCloud` or other modules in your Podfile:

```rb
use_frameworks! # LeanCloud Swift SDK can only be integrated as a dynamic framework.

pod 'AVOSCloud'                  # The foundation module
pod 'AVOSCloudIM'                # The IM module
pod 'AVOSCloudCrashReporting'    # The crash reporting module
```

Finally, run the following command to integrate:

```sh
$ pod install
```

## Integrate with Framework

If you do not want to use CocoaPods, you can manually integrate SDK using the pre-built frameworks.

Firstly, download frameworks in [releases page](https://github.com/leancloud/objc-sdk/releases) according to the platforms your app supported and the features you need. For example, if you want to enjoy IM on macOS, you should download the `AVOSCloudIM-macOS.framework.zip`.

Drag frameworks in your project, and add them in "Linked Frameworks and Libraries" build phase.

Then, add the system frameworks and libraries which SDK depends on:

* libz
* libc++
* libicucore
* libsqlite3
* SystemConfiguration.framework
* MobileCoreServices.framework
* CoreTelephony.framework
* CoreLocation.framework

Set `-ObjC` flag in "Other Linker Flags" build setting.

Enjoy our SDK!