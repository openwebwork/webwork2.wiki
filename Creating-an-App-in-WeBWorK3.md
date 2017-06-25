# Creating an App in WeBWorK3

This page explains how to create an app in WeBWorK3.  Currently there are 3 such apps:

* Course Manager
* Admin Tools
* Course Home/Student View

An app has some basic UI elements, (main views, side bars, messages) and each app customizes these.  In addition, this allows modules to be built from an app that can be included.  

## The scope of an app

Any app is a WebPage (i.e. it inherits from this class). A WebPage has the following UI elements:

* A messageView (in the navigation bar)
* A main view (one of a list) 
* A side bar (one of a list) 