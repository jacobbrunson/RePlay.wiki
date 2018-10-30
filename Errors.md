# Overview 

This page lists a host of errors we may encounter while working with Visual Studio and provides possible solutions for resolving them. This page can be updated as we find more errors and possible solutions to those problems.  

## General Builds (Release or Debug)

In general, a good first thing to try if you are finding unexpected build errors is to make a fresh clone of the repository in a different location (for example, you can make a temporary folder on your desktop and clone the repo into there), `git checkout` the branch you were previously working on, and build again.

The name "Resource" does not exist in the current context: [solution](https://stackoverflow.com/questions/23819974/the-name-resource-does-not-exist-in-the-current-context)

## Release Builds 

No matching ABIs: [solution](https://forums.xamarin.com/discussion/88273/no-matching-abis-only-in-release-only-on-windows)  
Possible solution to a generic release build problem: [solution](https://stackoverflow.com/questions/49279506/release-build-of-xamarin-android-app-fails-debug-build-succeeds)  
 
## Android Versioning 
 
Changing target Android version: [solution](https://stackoverflow.com/questions/39266788/how-to-change-target-api-version-in-visual-studio-xamarin)  
 
## MonoGame 
 
MonoGame latest version possibly not being downloaded: [solution](https://www.reddit.com/r/monogame/comments/9bznwj/why_hasnt_monogame_been_updated_since_march_2017/)  


## Activities

Transitioning between activities gives Java.Lang.NullPointerException: [solution](https://stackoverflow.com/questions/31320905/run-android-activity-from-c-sharp-codei-use-xamarin-with-monogame)  
