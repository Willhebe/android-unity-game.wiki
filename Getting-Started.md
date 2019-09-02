# About the project
A reminder that this is intended for collaboration between myself (Willhebe), Chris and Lou.
We know who we are

# Recommended places to start
## Get familiar with GitHub
0. If you are familiar with GitHub skip these steps :)
1. Check out [GitHub Guides](https://guides.github.com/)
2. Try Hello World example get used to creating projects, merging pull, requests etc.
3. Learn How to use markdown. This will help with the wiki where I hope people will write documentation

## Try editing the wiki
1. Introduce yourself in Showing Interest section

## Work on the project itself
1. Try creating a fork and working on own copy of the project (I "Willhebe" have called my branch AndroidUnityGameWillsCopy)
2. Try solving one of the issues 
3. Or try adding documentation to the wiki. Just by showing interest you have contributed something.

## Copying the game into Unity and running the application on your phone
1. Download and install unity I (Willhebe) am using version 2018.4.7f1 Personal
2. Make sure Android SDK is downloaded (I used Android Studio to do this)
3. Open Unity and create a 2D project (remember the name so you can find its folder)
4. Download a ZIP file of the branch of the project you want Extract it (and remember where you put it)
5. Copy extracted folders (Prefabs, Scenes, ScriptableObjects, Scripts, Sprites) to the Unity folder called Assets
I deleted the sample scene before doing this or you can overwrite it. not that it matters. I'm not using it.
6. Unity should auto detect the folders and put them into assets
7. Go to Edit Player Settings in Unity. Edit -> Project Settings -> Player (in Windows 10)
Change the CompanyName and ProjectName to what you want.
Change the package Name to com.whatYouCalledCompanyName.whatYouCalledProjectName
8. Go to External Tools Preferences. Edit -> Preferences -> External Tools (in Windows 10)
Change the Android SDK to the folder where you installed it 
9. Make sure your Android Phone is connected to your computer. 
10. Go to Build Settings. File -> Build Settings (in Windows 10)
11. Change the platform to Android
12. Press Switch Platform button
13. Once its done its thing Switch to the scene you want to appear first on the phone (IntroScene) and click Add Open Scenes
14. Make sure the scene that appears is ticked
15. Do the same for second scene (MenuScene2)
16. Do same for third scene (GameScene)
17. Do Same for any other scenes want to test
18. Click Build and run. Give apk file a name and save and wait (quite a long time) for everything to be built
19. The program should appear automatically on your phone. As long as have enabled developer settings on phone. (Google it)
