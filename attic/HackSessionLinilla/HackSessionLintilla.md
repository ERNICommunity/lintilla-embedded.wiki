# Introduction

The introduction presentation (30-Oct-2013, Bern): [Hack Sessions - Introduction - Arduino.pptx](attic/HackSessionLinilla/pictures/HackSessions-Introduction-Arduino.pptx)

There is another presentation available (07-March-2014, Barcelona): [ERNI Community.ppt](attic/HackSessionLinilla/pictures/ERNI Community.ppt)

## Code Repositories

### Arduino

**Test Sketches**
* Blink Test Sketch: http://code.google.com/p/ardavr-blink/ (see details here)
* Robot Test Sketch: http://code.google.com/p/ardavr-robottest/
* JSON Test Sketch: https://code.google.com/p/ardavr-jsontest/

**Libraries**
* Timer: https://code.google.com/p/arduino-utils-timer/
* Debounce: http://code.google.com/p/arduino-utils-debounce/
* Blanking: http://code.google.com/p/arduino-utils-blanking/
* Ultrasonic Ranging: http://code.google.com/p/arduino-driver-ultrasonicranging/
* NewPing: https://code.google.com/p/arduino-new-ping/
* MotorPWM: http://code.google.com/p/arduino-driver-motorpwm/
* LCD Keypad: http://code.google.com/p/arduino-display-lcdkeypad/
* aJSON: https://github.com/interactive-matter/ajson


### PC

**Utils**
* Socket To Serial Proxy (Java): https://code.google.com/p/socket-to-serial-proxy/

**Libraries**
* Java IO, RXTX (serial and parallel port)
  * Win Binary Lib, 32bit: http://rxtx.qbang.org/pub/rxtx/rxtx-2.2pre2-bins.zip
  * Win Binary Lib, 64bit: http://mfizz.com/oss/rxtx-for-java
  * Source: http://rxtx.qbang.org/pub/rxtx/rxtx-2.2pre2.zip

### Arduino Resources
Visit the Website http://www.arduino.cc to learn about:
* what Arduino can do
* getting started: http://arduino.cc/en/Guide/HomePage
* Language Reference (Arduino API): http://arduino.cc/en/Reference/HomePage

Visit also the [Getting started with Arduino](https://wiki.erninet.ch/display/SWi/01+Getting+started+with+Arduino) wiki page.

### Know How
Here you find some resources about the technologies that might be used:

**JSON**
* DZone Refcard: [rc173-010d-JSON_2.pdf](http://refcardz.dzone.com/refcardz/core-json)
* [Lintilla JSON Protocol Specification](https://wiki.erninet.ch/display/SWi/Lintilla+JSON+Protocol+Specification) 

**HTML5**
* DZone Refcardz
  * Basics:  [rc123-010d-html5_1.pdf](http://refcardz.dzone.com/refcardz/html5-new-standards-web-interactivity)
  * Canvas:  [rc151-010d-html5-canvas.pdf](http://refcardz.dzone.com/refcardz/html5-canvas-web-standard)
  * Web:     [rc177-010d-HTML5-webworkers_0.pdf](http://refcardz.dzone.com/refcardz/html5-web-workers)
  * Mobile:  [rc186-010d-html5-mobile_0.pdf](http://refcardz.dzone.com/refcardz/html5-mobile-development)

**Ruby**
* DZone Refcard, Essential Ruby: [rc030-010d-ruby.pdf](http://refcardz.dzone.com/refcardz/essential-ruby)

**REST**
* [RESTful Service Layer](https://wiki.erninet.ch/display/SWi/RESTful+Service+Layer)
* DZone Refcard: [rc129-010d-rest_1.pdf](http://refcardz.dzone.com/refcardz/rest-foundations-restful)
* Sinatra is a domain specific language (DSL) for creating RESTful applications in Ruby: http://www.sinatrarb.com/

**Git**
* DZone Refcardz
  * Getting Started with Git:       [rc094-020d-Git_2.pdf](http://refcardz.dzone.com/refcardz/getting-started-git)
  * Git Patterns and Anti-Patterns: [rc178-010d-git-patterns-antipatterns_1.pdf](http://refcardz.dzone.com/refcardz/git-patterns-and-anti-patterns)

### Hack Sessions Git Repositories
The git repositories we use actually to collaborate within the project are listed here: [Git Repositories](https://wiki.erninet.ch/display/SWi/Git+Repositories).


# Development Environment

## Eclipse and Arduino

The embedded software development environment we will use is based on Eclipse Juno CDT and Arduino 1.5.2 IDE with an Arduino Eclipse Plugin.

This toolchain is already prepared for you and can be simply copied to your PC. You must have a running Java SE 7 environment (not necessarily a JDK) in order to being able to run the tools. To install this toolchain, do the following steps:

1. Download the zip file _**HackSessions.zip**_ from here: [Arduino Tools](https://www.wuala.com/dniklaus/Archiv/Arduino%20Tools/?key=Zt4eOZcV2asT)
2. Unpack the zip file _**HackSessions.zip**_ and copy the folder `HackSessions\HackSessions` into `C:\`
3. Run the program `C:\HackSessions\Tools\eclipse\eclipse.exe`
4. Select or keep already selected workspace `C:\HackSessions\workspace`
5. In the Eclipse Project Explorer select the sole project `ArdAvr_RobotTest` and press the Verify button ![](attic/HackSessionLinilla/pictures/VerifyButton.png)
, this starts the compilation. The notion `Finished building target: ArdAvr_RobotTest` indicates a successful installation.


_Just for your information, the following tools will be used (if the steps above would fail):_
* _Java SE 7 (http://www.oracle.com/technetwork/java/javase/downloads)_
* _Arduino 1.5.2 (http://arduino.cc/en/Main/Software)_
* _Eclipse Juno CDT (eclipse-cpp-juno-SR2-win32.zip,  or for 64bit Win7 installations: eclipse-cpp-juno-SR2-win32-x86_64.zip)_
* _Arduino Eclipse Plugin V2.x (for details how to install, see: http://trippylighting.com/teensy-arduino-ect/arduino-eclipse-plugin/arduino-eclipse-plugin-installation/)_


## Visual Studio and Arduino

As an alternative embedded software development environment the Atmel Studio (which is based on Visual Studio) can be used.

A nice tutorial can be found here: http://www.engblaze.com/tutorial-using-atmel-studio-6-with-arduino-projects/

Hint: I was not able to set the compiler/linker settings for "All Configurations". There was a strange XML error when i tried to save the project properties. Just select the "Release" option instead of "All Configurations" and you are fine...

 
_The following tools will be used:_
* _Atmel Studio 6 (http://www.atmel.com/microsite/atmel_studio6/)_
* _Arduino 1.5.2 (http://arduino.cc/en/Main/Software)_


## Ruby (Rails) Web Client and RESTful Api

A Ruby build will be prepared on memory sticks, which can be copied and used for development. Confirmation of the exact versions to follow.

If you are interested in looking at Rails or Ruby you can down load a copy from here:

http://rubyonrails.org/download

There are some quick starts for rails here:

http://guides.rubyonrails.org/getting_started.html

Rails is fairly easy to follow without knowing the Ruby langauge too well. So please take a look if you would like to get up to speed. We will use Rails for the web application.

For ease of use, we will be developing the RESTFul Api's using a Ruby framework called "Sinatra" (http://www.sinatrarb.com/) and if you would like to learn a little bit more about REST, then please take a look at this article (http://www.andrewhavens.com/posts/20/beginners-guide-to-creating-a-rest-api/).


## Git revision control system

In order to coordinate collaboration and source code versioning  we will use Git as the revision control system. For this, we have to install a Git client. Let's choose TortoiseGit. Follow these steps to install it:

1. Download and run the command line environment installer to be found here: [Git-1.8.5.2-preview20131230.exe](http://code.google.com/p/msysgit/downloads/detail?name=Git-1.8.5.2-preview20131230.exe&can=2&q=)
   1. Keep the pre-selected target path C:\Program Files\Git
   2. Keep the pre-selected components
   3. Keep the pre-selected PATH environment setting _Run Git from the Windows Command Prompt_
   4. Keep the pre-selected line ending conversion setting _Checkout Windows-style, commit Unix-style line endings_
2. Download and run the Windows Shell extension TortoiseGit installer from here: [TortoiseGit-1.8.7.0-32bit.msi](http://download.tortoisegit.org/tgit/1.8.7.0/TortoiseGit-1.8.7.0-32bit.msi) (64bit version: [TortoiseGit-1.8.7.0-64bit.msi](http://download.tortoisegit.org/tgit/1.8.7.0/TortoiseGit-1.8.7.0-64bit.msi))
   1. Keep the pre-selected SSH Client setting _TortoiseGitPLink_
   2. Keep the pre-selected features settings
   3. Keep the install location `C:\Program Files\TortoiseGit`

#  Hardware

The Hardware for the Hack Sessions is ready. We have five robot models available at the teams' disposal. The robot chassis kits were assembled and the motor driver electronics has been soldered with the very appreciated cooperation of Samuel Hänger.

![](attic/HackSessionLinilla/pictures/20131018_151445.jpg)  ![](attic/HackSessionLinilla/pictures/20131018_135930.jpg)
 
## Hardware Resources
### Robot Chassis Kit
* Source: http://hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=26248

### Controller
* Arduino Mega 2560: http://arduino.cc/en/Main/ArduinoBoardMega2560
* Sources:
  * http://hobbyking.com/hobbyking/store/__25085__Arduino_Mega_2560_Microcontroller_Board.html
  * http://shop.boxtec.ch/arduino-mega2560-p-40156.html
  * http://www.adafruit.com/products/191

### Motor Driver IC
* H-Bridge Motor Driver, 1A: TI SN754410
* Datasheet: cdn.boxtec.ch/pub/sparkfun/SN754410.pdf
* Source: http://shop.boxtec.ch/bridge-motor-treiber-sn754410-p-40931.html
* Application Example (with Arduino Code): http://web.ics.purdue.edu/~fwinkler/616/sn754410_Arduino.pdf

### Ultrasonic Sensor HC-SR04
* Source, specs and additional files: http://hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=31136
* NewPing Arduino code: http://code.google.com/p/arduino-new-ping/
* Fritzing project with this sensor: http://fritzing.org/projects/hc-sr04-project

### LCD Keypad Shield
* source, specs and additional files:
  * http://www.hobbyking.com/hobbyking/store/__25087__Arduino_LCD_Keypad_Shield.html
  * http://www.robotshop.com/dfrobot-lcd-keypad-shield-arduino-1.html

### Angular Rate and Acceleration Sensors (6-DOF)
* IMU Digital Combo Board - 6 Degrees of Freedom ITG3200/ADXL345
* source, specs and additional files: https://www.sparkfun.com/products/10121

### Electronic Design
* Fritzing Project: [3WheelerRobot.fzz](attic/HackSessionLinilla/pictures/3WheelerRobot.fzz)
* Fritzing Bread Board View: [3WheelerRobot.pdf](attic/HackSessionLinilla/pictures/3WheelerRobot.pdf)
* Schematic: [3WheelerRobot_Schaltplan.pdf](attic/HackSessionLinilla/pictures/3WheelerRobot_Schaltplan.pdf)

# Architecture Proposal
## Deployment / Network Topology
![](attic/HackSessionLinilla/pictures/LintillaNetworkTopology.png)

## Components
![](attic/HackSessionLinilla/pictures/LintillaComponentspng.png)

Working draft!

Legend:

    blue: available
    green: created as a preparation for the Hack Sessions
    others: to be created