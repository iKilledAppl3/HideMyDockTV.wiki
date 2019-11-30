# Tweak.xm
_The fun part the actual code of the tweak._ 

tvOS processes hook very similar to iOS processes do. So if you coded an iOS tweak this should be a cinch.

Here's a screenshot I will explain it as much as possible.
![Screenshot](https://github.com/iKilledAppl3/HideMyDockTV/blob/master/screenshots/tweakcodescreenshot.png)

So I import the header file I need this will let the tweak know what the type of subclass the class I'm hooking is.

_%hook HBUIMainAppDockGridView_
I hook this class because this is the dock view on tvOS. 

I then look for a method to modify in this case it's the method _-(void)layoutSubviews_. 

Since I have a preference panel for the user to toggle the tweak on and off I check to see if it's enabled or not. 
(_if (kEnabled)_) if the tweak is enabled then I modify the dock to hide it. 

You want to make sure you call the original method so I then use the logos operator %orig to call the original value, We do this that way we don't cause issues when our tweak is running. 
I then call _[self removeFromSuperview];_ since the class I'm hooking is a subclass of _UICollectionReusableView_ and that view is a subclass of **_UIView_** that has a method called **removeFromSuperView** which removes the view in this case the dock view. We use self because we want to modify that class. 

If the tweak isn't enabled it will default back to the way it was before it was enabled. 

Then we have a method called **loadPrefs()** which is a void statement we want to make sure the preference changes are loaded after a respring so we call this method in the _%ctor method (constructor)_ that way tweak knows that it's been updated.
