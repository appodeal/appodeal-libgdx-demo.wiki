First of all Download Plugin [here](https://s3.eu-central-1.amazonaws.com/appodeal-libgdx/Appodeal-libGDX-2.1.0-03082017.zip) and unzip it somewhere.

## Core Module

Copy **com** folder from `core/src` folder to your source folder inside core module. Usually it is named **src** or **java/main**.


## iOS MOE

To use Appodeal iOS SDK with MOE you should follow this steps: 

### 1. Appodeal iOS SDK download 

Download Appodeal iOS SDK [here], unzip and place it under **ios-moe/xcode** folder.

### 2. Source files

Copy contents of `src` folder from `core/src` folder to your source folder inside `ios-moe` module. Usually it is named **src** or **java/main**.

### 3. SDK Integration

To integrate iOS Appodeal SDK to your project you need to follow this steps:

+ Open `ios-moe.xcodeproj` inside `ios-moe/xcode` folder and drag and drop `Appodeal.framework` and `Resorces` folder from finder to xcode project hierarchy under project group and click OK.

+ Move to `Build Settings` of your xcode project, find there `Other Linker Flags`, double click it and add there `-ObjC` flag.

+ Move to `Build Phases` of your xcode project, expand `Link Binary With Libraries` and add there following libraries and frameworks:

```
AdSupport
AudioToolbox
AVFoundation
CFNetwork
CoreGraphics
CoreImage
CoreLocation
CoreMedia
CoreMotion
CoreTelephony
EventKitUI
GLKit
ImageIO
libc++
libsqlite3.dylib
libxml2.2.dylib
libz.dylib
MediaPlayer
MessageUI
MobileCoreServices
QuartzCore
Security
StoreKit
SystemConfiguration
Twitter
UIKit
WebKit
```

+ Open your `Info.plist` inside `ios-moe/xcode/ios-moe` folder and add there following keys:

```
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSAllowsArbitraryLoads</key>
  <true/>
</dict>
```

