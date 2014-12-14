Device requirements: Android 5.0+ / OpenGL ES 3.0+ 

IDE requirements: Android Studio 1.0.1 / build tools: 21.1.2

These samples require the latest Android Studio developer setup. To install Android Studio please <a href="http://developer.android.com/sdk/index.html" target="_blank">download it here</a>

If you have an older version of Android Studio you might be best served simply reinstalling it. 

This installation guide more or less has been quickly assembled and better details will be provided soon. 

It is relatively important to follow the steps below as Android Studio while recently marked as "1.0" still has plenty of quirks. Order more or less matters for a smooth check out and build process to succeed.

Step 1: Create a directory to download both repos to (<a href="https://github.com/typhonrt/modern-java6-android-glframework" target="_blank">modern-java6-android-glframework</a> & <a href="https://github.com/typhonrt/modern-java6-android-glframework" target="_blank">modern-java6-android-glframework</a>). Perhaps name it "ModernGLDemos".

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

Step 9: Gradle will finish processing and compile the project and if you click the "project" tab on the upper left side the left pane window will open and you should see 5 modules. 

![glframework done](http://i.imgur.com/W4JRwyT.png "glframework done")

