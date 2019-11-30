# HideMyDockTV.plist

Oh the fun begins! This will look familiar to you if you ever coded an iOS tweak.

This file is auto-generated when you setup your tweak via Theos. (It will be named after your tweak of course).

This file is what you use to determine what you're gonna hook.

Usually it's the Bundle ID of the application, process, or framework you're trying to hook.

**_tvOS' process are different you see on iOS if you're wanting to modify the home screen/lock screen you just modify SpringBoard. (i.e. com.apple.springboard)._**

**_tvOS is a bit different because rather than having one bundle id to modify you have several (at least in my case)._**

**_tvOS has something called HeadBoard, PineBoard, HeadBoardUI(tvOS 13), and PineBoardServices._**

**PineBoard - Basically similar to SpringBoard. It's an application hence why it's located in the /Applications/ Folder.**
**Bundle ID - com.apple.PineBoard**

**PineBoardServices - A framework that PineBoard depends on.**
**Bundle ID - com.apple.PineBoardServices**

**HeadBoard - Not sure what this does. But I know that it's required for some classes. It appears to me that it's a sub app that Apple uses to maintain PineBoard.**
**Bundle ID - com.apple.HeadBoard**

**HeadBoardUI - The user interface framework of HeadBoard.**
**BundleID - com.apple.HeadBoardUI**