# Flutter Setup on Arch

Although this pertains particularly to Arch, it can be used as a good reference
for other operating systems, as it describes various dependencies and
requirements.

## Android

For detailed documentation of Android development on Arch Linux, refer to the [Arch Wiki page](https://wiki.archlinux.org/title/android).

1. Ensure you have Java installed\
   Something simple, like `yay -S jdk-openjdk` will probably suffice. Use the `archlinux-java` tool to check your installation and select from any other installed versions. Reference the [Arch Wiki
   page](jdk-openjdk)

2. Install [Android Studio](https://aur.archlinux.org/packages/android-studio/)\
   Despite any editor being available for Android development, Google only
   officially supports Android Studio. Additionally, Android Studio will install
   all the necessary SDK packages. To make life easy, this will be used. If you
   have success with other editors, add instructions here.

   ```bash
   yay -S android-studio
   ```

3. Setup Android Studio (and SDK)\
   Running through Android Studio's setup wizard will install all the necessary
   Android SDK, emulator, and tools into `~/Android/Sdk/...` . These can also be
   directly installed via the AUR and a custom Android Studio installation with
   their wizard.

   <img src="./images/flutter-notes/android_sdk_install.png" width="400"/>

   The _cmdline-tools_ are also necessary. From the Android Studio home screen, click on Customize, click on All Settings, then, navigate to Appearance \& Behaviour > System Settings > Android SDK. Now, click on the SDK Tools tab and check "Android SDK Command-line Tools (latest)". Once you hit Ok, it should download that.

4. Flutter Android Studio Plugin
   Navigate to _Plugins_ and install the Flutter plugin. You may also want the IdeaVim plugin.

   [[/images/flutter-notes/flutter_plugin.png]]

5. Setup Chrome\
   Flutter requires Google Chrome for web development. I've had luck with
   exporting the `CHROME_EXECUTABLE` environment variable to my chromium based
   Brave browser, but since we don't plan on doing anything on the web, it's
   probably fine to skip this.

   Ex.

   ```bash
   export CHROME_EXECUTABLE=/usr/bin/brave
   ```

   Can also just install Google chrome with:

   ```bash
   yay -S google-chrome
   ```

6. Add the command-line tools to your PATH\
   This is both for flutter to find, and for you to use. These were installed by Android Studio.

   ```bash
   fish_add_path $HOME/Android/Sdk/cmdline-tools/latest/bin # fish
   export PATH=$PATH:$HOME/Android/Sdk/cmdline-tools/latest/bin # POSIX shells
   ```

7. Install flutter\
   Now that all of the optional dependencies and configurations have been made, get 'er.

   ```bash
    yay -S flutter
   ```

8. Configure Flutter Installation

   a. Add user to _flutterusers_ group to use flutter as non-root user.

   ```sh
   sudo gpasswd -a $USER flutterusers
   ```

   b. Re-login to terminal with following command, or logout \& login to session to activate new group assignment.

   ```bash
   newgrp flutterusers
   ```

   c. Point flutter to Android SDK:

   ```bash
   flutter config --android-sdk "$HOME/Android/Sdk"
   ```

   d. Accept Android Licences.\
   Make sure to accept them all when prompted.

   ```bash
   flutter doctor --android-licenses
   ```

   e. Evaluate flutter installation and configuration.

   ```bash
   flutter doctor
   ```

9. Point Android Studio to Flutter SDK

   When creating a new Flutter project or opening an existing one in Android Studio, you must reference where the Flutter SDK is installed. `/opt/flutter` is where it's installed by the AUR flutter package.

10. Try it out!

    Create a new Flutter project in Android Studio. An example project will be
    created, not a blank one. [This reference](https://docs.flutter.dev/get-started/test-drive) contains an example.

    Notes:

    - You will need to create a new AVD with the AVD Manager
    - An Android image will need to be installed which occupies like 9GB of disk.
    - You need to start the virtual device, and then you can run the application.
    - On the first invocation, the Gradle task in the background will likely download more SDK tools, which takes a while before the application will run on your selected AVD.

Congratulations. With only an entire hard-drive full of tools and all of your
internet bandwidth, you too can create Flutter mobile apps.

## iOS

I have no clue, yet. Prolly only on Mac - thx apple.

# Flutter Setup on MacOS

1. Get Android Studio
    - Go [here](https://developer.android.com/studio) to download Android Studio.
    - Open the DMG file
    - Drag Android Studio icon into Applications folder
    - Open Android Studio from Launchpad
    - Do not send usage statistics to Google
    - Select Dracula as your theme, along with all other default settings

2. Open the project in Android Studio

# Flutter Setup on FCS Computers

1. Get Android Studio
    - Go [here](https://developer.android.com/studio) to download Android Studio.
    - Extract the TAR file
    - Change into the `android-studio` directory that you have just extracted
    - Run the `./bin/studio.sh` command to initialize various configuration files
    - Optionally, add the `{install_location}/android-studio/bin` directory to your PATH variable to run all android studio tools from anywhere
    - Select the option to *not* send usage statistics to Google
    - Follow the installation wizard with default settings (ensuring Dracula is set for the theme)
    - Pray that the computer has enough storage to install the SDK
