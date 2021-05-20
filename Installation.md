## Prerequisites

In order to start building AI2 extensions with Rush, you need to have the **Java JDK version 8** installed on your system. To make sure you have the correct version of JDK installed, run `java -version` in your favorite terminal app. You should see an output similar to this:
```.sh
$ java -version
  java version "1.8.0_121"
```

## Windows (64 bit)

* Download the Rush installer (`rush-init-win.exe`) from the [latest release](https://github.com/shreyashsaitwal/rush-cli/releases/tag/v1.1.2) (v1.1.2).
* Double click the downloaded EXE to run it.
* Select the directory in which you wish to install Rush.
* Once everything is downloaded and you get the success message, copy the path after the line that says, "Now, update your PATH environment variable by adding the following path to it:". Paste it somewhere (or don't), we'll need it ahead.
* Next, in `File Explorer` right-click on the `This PC` icon, then click `Properties` -> `Advanced System Settings` -> `Environmental Variables`.
* Under `System Variables` select `Path`, then click `Edit`.
* Add a new entry by pasting the path we copied earlier.
* Click `OK` to save.
* Verify the installation by running `rush -v`.

## macOS and Linux

* Download the Rush installer (`rush-init-<your_os>`) from the [latest release](https://github.com/shreyashsaitwal/rush-cli/releases/tag/v1.1.2) (v1.1.2).
* Then, fire up your terminal app of choice and run the following command in order to give `rush-init` execution permissions (don't include `<` and `>`):
  ```.sh
  chmod +x <path_to_rush_init>
  ```
* Next, run the installer by running the following command (don't include `<` and `>`):
  ```.sh
  ./<path_to_rush_init>
  ```
* It will then ask you to enter the path to the directory you wish to install Rush. Enter it, and it will download the necessary files to your machine.
* Once you see the success message, add the Rush executable to the PATH environment variable by running the command shown below the success message.
  The command looks like this:
  ```.sh
  export PATH="$PATH:<path-to-rush-bin-dir>"
  ```
* After that's done, verify the installation by running `rush -v`.
