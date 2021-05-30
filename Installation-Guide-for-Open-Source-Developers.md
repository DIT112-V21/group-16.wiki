## Installation Guide for Open Source Developers
## 1. Install an IDE
In the section below there are IDE alternatives suited for those who wish to develop smartcar logic.
- Download and Install [Arduino IDE](https://www.arduino.cc/en/software)
- Dowload and Install  [PlatformIO](https://platformio.org/)

***

## 2. Installing SMCE-gd
The SMCE-gd emulator is the necessary environement which you will need in order to run the TDM vehicle.
- Download and Install [SMCE](https://github.com/ItJustWorksTM/smce-gd/releases)

### Install dependencies and set Up SMCE 
- [Debian-based GNU/Linux](https://github.com/ItJustWorksTM/smce-gd/wiki/Debian-based-Linux-setup)
- [Windows](https://github.com/ItJustWorksTM/smce-gd/wiki/Windows-setup)
- [MacOs](https://github.com/ItJustWorksTM/smce-gd/wiki/MacOS-setup)

_Tip:_ _- You can do you first sketch base on_ [this example.](https://github.com/ItJustWorksTM/smce-gd/wiki/Compiling-a-sketch)
2
***

## 3. Install TDM app 
TDM is an android based application and therefore you'll need to download android studios in order to run the application. 
- Download and Install [Android Studio](https://developer.android.com/studio)
- Install [SDK 11](https://developer.android.com/about/versions/11/setup-sdk)

***

## 4. MQTT
Back and forth communication between the TDM emulator and the app is enabled through the MQTT protocol, with that also comes our camera streaming service along with being able to send motorfunctional commands from the joystick. It is highly recommended that you install a local MQTT broker on your PC and configure both the TDM emulator and the app to connect to "localhost".

- Download and Install [MQTT](https://mosquitto.org/download

***

## 5. Get started 
- You need to clone the Repository, you can do so by either invoking this command line in your terminal `git clone git@github.com:DIT112-V21/group-16.git` or by clicking the following link [group-16](https://github.com/DIT112-V21/group-16)
- Create a new project in Android Studio 
 1. From version control by inserting the repository URL
 2. Importing project and choosing a directory where the repository is located on your computer
- Open Android Studio simulator and run the application.
- Open and run the smartCar.ino sketch in the SMCE emulator.

**Enjoy your Cleaning!**

***
## SmartCar Library 
TDM is a cleaning smartcar which utilizes the available capabilities of the Smartcar Shield Library. In this section below you'll find links that contain more information about the SmartCar platform and Smartcar Shield Library and all its available functionalites. 

* [SmartCar Platform](https://www.hackster.io/platisd/getting-started-with-the-smartcar-platform-1648ad)
* [SmartCar Shield Library](https://www.arduinolibraries.info/libraries/smartcar-shield)

### There are several built-in sensors for the car in the emulator which you can check the example implementation down here
- [gyroscope](https://github.com/platisd/smartcar_shield/tree/master/examples/sensors/gyroscope)
- [infrared](https://github.com/platisd/smartcar_shield/tree/master/examples/sensors/infrareds)
- [odometer](https://github.com/platisd/smartcar_shield/tree/master/examples/sensors/odometer)
- [ultrasounds](https://github.com/platisd/smartcar_shield/tree/master/examples/sensors/ultrasounds)

### Documentation 
- Please check the documentation for the SmartCar Shield by following [this link](https://github.com/platisd/smartcar_shield/tree/master/docs)