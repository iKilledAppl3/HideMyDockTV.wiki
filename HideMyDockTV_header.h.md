# HideMyDockTV_header.h
This file is important to how this tweak functions.
Yes I know one could literally just put all the functions in the Tweak.xm file but It's good practice to separate certain things into another file.

This file contains things like private interfaces needed to be modified by the tweak, statically call the preferences PLIST so the tweak knows where to save the users settings, statically calling things like the BOOL values of the tweak.

The rest is self-explanatory.