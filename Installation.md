## Prerequisites

Since App Inventor extensions are written in Java, you need to have the Java JDK version 8 or above installed on your system. To make sure you have the correct version of JDK installed, run `java -version` in your favorite terminal app. You should see an output similar to this:
```.sh
$ java -version
  java version "1.8.0_121"
```

## Windows (64 bit)

* Download the Rush installer (`rush-init-win64.exe`) from the [latest release](https://github.com/ShreyashSaitwal/rush-cli/releases) (v1.1.0).
* Double click the downloaded EXE to run it.
* Select the directory in which you wish to install Rush.
* Once everything is downloaded and you get the success message, copy the path after the line that says, "Now, update your PATH environment variable by adding the following path to it:". Paste it somewhere (or don't), we'll need it ahead.
* Next, in `File Explorer` right-click on the `This PC` icon, then click `Properties` -> `Advanced System Settings` -> `Environmental Variables`.
* Under `System Variables` select `Path`, then click `Edit`. 
* Add a new entry by pasting the path we copied earlier.
* Click `OK` to save.
* Verify the installation by running `rush -v`.

## macOS and Linux

* Download the Rush installer (`rush-init-<your_os>`) from the [latest release](https://github.com/ShreyashSaitwal/rush-cli/releases) (v1.1.0).
* Fire up the terminal in the directory where it is stored and then run following two commands:
  ```.sh
  chmod +x ./rush-init-<your_os>
  ./rush-init-<your_os>
  ```
* It will then ask you to enter the path to the directory you wish to install Rush. Enter it, and it will download the necessary files to your machine.
* Once you see the success message, run the two more commands the installer asks you to.
* After that's done, verify the installation by running `rush -v`.
