## Frequently Asked Questions

* Who has created the Tapster bot ?
  * Have a look on [Tapster ](http://tapster.io/ "Tapster.io website")

* Why use Appium?
  * Appium has been created by the same person who created Tapster
  * Appium is quite powerful is we want to deal with mobile native or web apps with only one script
  * Appium makes possible the retrievement of coordinates of contact points during the calibration process

* How Appium can get the contents?
  * For Android, Appium will use a _bootstrap.jar_ and the _UI Automator_
  * For iOS, Appium will use a _Web Driver Agent Runner_ which will use _XCUITest_

* How the bot and the computer can communicate?
  * The bot possesses an [Arduino Uno](https://store.arduino.cc/arduino-uno-rev3 "Arduino's homepage") board
  * The bot and the computer are linked with a USB connection
  * The [Firmata](http://firmata.org/wiki/Main_Page "Firmata's wiki") protocol is used so as to make the communication. It has been flashed in the Arduino board, and embedded with [Johnny-Five](http://johnny-five.io/ "J5's homepage") in the computer side.

* I sent a "tap" command to the bot: it moves to (x,y) but did not hit the screen, why?
  * Check the Z value defined in you calibraiton used fiven as a parameter to the server
  * The system will use the lowest value between the Z of the contact point, the Z of the point1 and the Z on the point2, so you can make contactPoint.z lower in this JSON file

* How can I reach my bot available at xxx.xxx.xxx.xxx:yyyy?
  * Define the IP address and the port in the client you use
  * Run the bot's server with the dedicated parameters (--address and --port)

* I cannot start the server.js script, an exception related to johnny-five or the board occurs.
  * Be sure you can use the port on which the robot has been plugged.
  * You can run the Arduino IDE, and get the port in use. For example on Ubuntu it may be _dev/ttyACM0_
  * Then according to this [post](http://arduino-er.blogspot.fr/2014/08/arduino-ide-error-avrdude-seropen-cant.html), you may allow the use of this port using the commands:
  ```shell
    sudo usermod -a -G dialout <username>;
    sudo chmod a+rw <port>;
  ```

* Who worked on this fork and ows the intellectual propperty
  * This work is the Orange fork. It was expected to publish it in opensource around year 2018, but troubles with internal processes and developers moves made this fork forgotten. In addition, main contributor of this fork worked also on it as side project on leisure time. Thus, because the topic of this project came back, the fork has been done with less content and more focused on what was done at Orange side. An [older fork has been done](https://github.com/pylapp/tapsterbot) few years ago, with rewritten history because of Git troubles.
  * The main maintainer of the fork, worked on the project on its his free time, and open source referent and GitHub administrator too made the operation to complete the open source process (even if the tracker ticket for this operation were ost due to tools migrations)
  * Consider this fork as the Orange fork.