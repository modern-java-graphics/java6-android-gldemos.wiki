Device requirements: Android 5.0+ / OpenGL ES 3.0+ 

IDE requirements: Android Studio 1.0.1 / build tools: 21.1.2

Android SDK requirements: v4 support and v7 appcompat both 21.0.3 (install by SDK manager)

These samples require the latest Android Studio developer setup. To install Android Studio please <a href="http://developer.android.com/sdk/index.html" target="_blank">download it here</a>

If you have an older version of Android Studio you might be best served simply reinstalling it. 

This installation guide more or less has been quickly assembled and better details will be provided soon. 

It is relatively important to follow the steps below as Android Studio while recently marked as "1.0" still has plenty of quirks. Order more or less matters for a smooth check out and build process to succeed.

Step 1: Create a directory to download both repos to (<a href="https://github.com/typhonrt/modern-java6-android-glframework" target="_blank">modern-java6-android-glframework</a> & <a href="https://github.com/typhonrt/modern-java6-android-gldemos" target="_blank">modern-java6-android-gldemos</a>). Perhaps name it "ModernGLDemos".

Step 2: Open Android Studio 1.0.1 

Step 3: Select "Check out project from Version Control" then select "Github" in the list.

![Check out VCS](http://i.imgur.com/NESozPS.png "Check out VCS")

Step 4: You may have to enter in a password for Android Studio (make one up and write it down):

![AS master password](http://i.imgur.com/plEZRBl.png "AS master password")

Step 5: Enter in the "https" github URL for the <a href="https://github.com/typhonrt/modern-java6-android-glframework" target="_blank">modern-java6-android-glframework</a> repo. The URL you need is:

https://github.com/typhonrt/modern-java6-android-glframework.git

![Checkout glframework](http://i.imgur.com/OpveMMi.png "Checkout glframework")

Step 6: (no image) Hit "yes" to open the project. 

Step 7: Verify that "Use default gradle wrapper (recommended)" is selected.

![Import Gradle](http://i.imgur.com/wQzOZnj.png "Import Gradle")

Step 8: Gradle will start chugging along, but this dialog may pop up asking you to restart Android Studio... Do not click on it as Gradle is still working in the background. You can click "no". 

![Just say no!](http://i.imgur.com/hZX7I74.png "Just say no!")

Step 9: Gradle will finish processing and compile the project and if you click the "project" tab on the upper left side the left pane window will open and you should see 5 modules. You can close this project now as it is just the GL framework code. Next you will check out the demos codebase essentially repeating step 3 - 9 with a different repo URL. First close the existing project as that will take you back to the initial Android Studio starting console.

![glframework done](http://i.imgur.com/W4JRwyT.png "glframework done")

-----------------

Step 10: Repeat checking out the <a href="https://github.com/typhonrt/modern-java6-android-demoframework" target="_blank">modern-java6-android-demoframework</a> repo essentially starting from "step 3" above, but use the following URL:

https://github.com/typhonrt/modern-java6-android-demoframework

-----------------

Step 11: Repeat checking out the <a href="https://github.com/typhonrt/modern-java6-android-gldemos" target="_blank">modern-java6-android-gldemos</a> repo essentially starting from "step 3" above, but use the following URL:

https://github.com/typhonrt/modern-java6-android-gldemos.git

Step 12: Select yes to open the project and essentially repeat step 6, 7, and you may see step 8 (don't reload the project) as Gradle is still chugging along. However what is different with the gldemos repo is that it references the glframework repo and you'll see quickly flashing in the upper right a green dialog mentioning an "unregistered VCS root detected" This is the glframework root which is referenced by gldemos. This is what the dialog looks like and you must quickly hit "Configure":

![register VCS root](http://i.imgur.com/X2l9fJZ.png "register VCS root")

Step 13: You must hit the "add root" link which is notated in red and on the right. It may be hard to see since the dialog can't be resized easily. You need to add both glframework and demoframework roots. 

![add VCS root](http://i.imgur.com/bMeReeS.png "add VCS root")

Step 14: You'll see the VCS root added for the glframework and demoframework repo which you just checked out. 

![add VCS root success](http://i.imgur.com/I0u35lu.png "add VCS root success")

Step 15: Almost there. Let Gradle finish and expand the "project" tab on the upper right. The top module "java6-android-gldemos" is the only module of the gldemos repo and the rest are references from the glframeworks repo. You can now connect an Android device and hit the "play" button seen in the upper right of this image:

![gldemos ready!](http://i.imgur.com/AnXJ1Vw.png "gldemos ready!")

If all has worked then you'll hopefully be compiling the source code and soon be deploying to a device. If you haven't enabled developer mode on your device yet follow <a href="http://developer.android.com/tools/device.html#device-developer-options" target="_blank">this tutorial</a>.

Enjoy the demo code as there is more coming soon!