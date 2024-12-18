# Maven Central (automated and reconmended)
### 1.0 build.gradle
The only file that we need to edit will simply tell Gradle to go out and download TweetyBird from Maven Central.

For FTC, the file we should edit is in the root directory and called `build.dependancies.gradle`, but for most other projects edit the `build.gradle` file.

Look for the `repositories {}` block and ensure that `mavenCentral()` is listed within the block.

Next scroll down to the `dependancies {}` block and add the following line:
```
implementation 'dev.narlyx:tweetybird:<Target version here>'
```
Replace `<Target version here>` with the desired version of TweetyBird, this can be found <a href="https://github.com/narlyx/TweetyBird/releases">here</a>. For example, at the time of writing this guide, the newest release is `0.1.0` so the line added should look like `implementation 'dev.narlyx:tweetybird:0.1.0'`

### 1.1 Sync the project
Finally, we need to sync the project, make sure you are connected to the internet and run Gradle Sync. If you are using Android Studio, you will have a prompt by now to sync the project, you can also sync the project in the waffle menu of Android Studio. Once the sync is done, you are ready to setup and use TweetyBird!

If any errors occur durring the build related to TweetyBird, feel free to submit an issue <a href="https://github.com/narlyx/TweetyBird/issues">here!</a>

# Manually
### 2.0 Downloading
First you will need to download the repository, if you are experienced with Github, all you need to do is clone the repository, download a branch, or download a release. For this guide, we will simply download the master branch by clicking <a href="https://github.com/narlyx/TweetyBird/archive/refs/heads/master.zip">here</a>.

In our case, TweetyBird will be downloaded as a zip, depending on your OS, you need to extract the zip. On Windows this can be done by right clicking on the file and pressing "Extract".

<b>IMPORTANT:</b> Take note of the folder name, in our case, the folder should be named "TweetyBird-master", this will be needed in the following steps and must be case sensitive.

### 2.1 Planting the folder
For Java to recognise that we are trying to use a new library, the folder we downloaded (and maybe extracted) must be placed in the root directory of the Java SDK. For FTC, this means the TweetyBird folder must be placed alongside "TeamCode" and "FtcRobotController".

### 2.2 settings.gradle
Next, we need to make sure Gradle (the compiler that TweetyBird and the FTC SDK uses) knows where TweetyBird is at.

In the root directory of your SDK, edit the file named `settings.gradle` and add the following to the end:
```java
include ':<Your TweetyBird folder name>'
```
And of course replace `<Your TweetyBird folder name>` with the name of your TweetyBird folder that was downloaded, in our case this line should look like `include ':TweetyBird-master'`

### 2.3 build.gradle
The next file we need to edit will tell Gradle to implement TweetyBird allowing us to actually use the code.

For FTC, the file we should edit is in the root directory and called `build.dependancies.gradle`, but for most other projects edit the `build.gradle` file.

Scroll down to the `dependancies {}` block and add the following line:
```java
implementation project(path: ':<Your TweetyBird folder name>')
```
Replace `<Your TweetyBird folder name>` with the name of your TweetyBird folder that was added to your SDK, in our case this line should look like `implementation project(path: ':TweetyBird-master')`

### 2.4 Sync the project
Finally, we need to sync the project, make sure you are connected to the internet and run Gradle Sync. If you are using Android Studio, you will have recived many prompts by now to sync the project, you can also sync the project in the waffle menu of Android Studio. Once the sync is done, you are ready to setup and use TweetyBird!

If any errors occur durring the build related to TweetyBird, feel free to submit an issue <a href="https://github.com/narlyx/TweetyBird/issues">here!</a>
