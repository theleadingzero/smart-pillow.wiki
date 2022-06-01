In summary, you need to install the Arduino IDE and then add the board support to recognise the Adafruit QT Py, and then two Arduino libraries - the first to talk to the Trill sensor and the second to make your Arduino look like a USB keyboard to your computer.

# 1. Install the Arduino IDE
It is recommended that you use the Arduino IDE for this project. Visit the [Arduino website](https://www.arduino.cc/en/software) and download and install the desktop application for your computer operating system. At the time this was written, the current version was 1.8.19.

# 2. Install QT Py Board Support
You need to add the Adafruit board library to your Arduino IDE so that the sketches can be compiled and uploaded to the QT Py. 

Visit the full [Adafruit instructions](https://learn.adafruit.com/adafruit-qt-py/arduino-ide-setup) if you have problems.

## 2a. Add URL to Preferences
Once the Arduino IDE is installed, open the application and go to the **Preferences** menu. On Windows or Linux you can find it under the **File menu** and under the **Arduino menu** on OS X.

![screenshot by Adafruit of preferences menu](https://cdn-learn.adafruit.com/assets/assets/000/041/549/medium800/flora_prefs.png?1494204209)

A window like the one below will appear.

![Screenshot by Adafruit of Arduino Preferences dialog window](https://cdn-learn.adafruit.com/assets/assets/000/108/456/medium800/trinket_arduino-preferences.png?1643387643)

You are going to add an URL to the Additional Boards Manager URLs field. If you have any URLs there already, just add this one to the list, separating each URL with a comma. This tells your Arduino IDE where to find the support tools to understand how to compile a sketch for the QT Py and other Adafruit boards.

Add the following URL to the **Additional Boards Manager URLs** field:

**https://<span></span>adafruit.github.io/arduino-board-index/package_adafruit_index.json**

## 2b. Add SAMD Support via the Boards Manager

Now you can open the **Boards Manager** by going to the **Tools->Board menu**.
![Screenshot by Adafruit of boards management menu ](https://cdn-learn.adafruit.com/assets/assets/000/028/791/medium800/adafruit_products_boardmanager.png?1448652571)

When the Board Manager opens, click on the drop down menu on the top left hand side of the window and select All.

Search for **Arduino SAMD** in the Boards Manager and click install.

Search for **Adafruit SAMD** in the Boards Manager and click install.

![Screenshot by Adafruit of Boards Manager](https://cdn-learn.adafruit.com/assets/assets/000/028/792/medium800/adafruit_products_arduinosamd162.png?1448652786)

Quit and reopen the Arduino IDE.

## 2c. Testing the Install
Open the Arduino IDE (quit and reopen if you haven't done that since adding the board support). Go to **Tools>Board**. You should be able to select the Adafruit QT Py M0 as your board.

![Screenshot of updated boards list](https://github.com/theleadingzero/smart-pillow/blob/main/wiki-images/qt-py-board.png)


# 3. Install the Arduino Libraries
You are next going to download two zip files and put the contents of both of those folders in the same place. They will go in the **Arduino>Libraries** folder in your **Documents** (or wherever you've told Arduino to put your sketchbook).

## 3a. Trill Library
Visit the full documentation for the [Trill Arduino library installation](https://learn.bela.io/using-trill/trill-and-arduino/#installing-the-trill-library) if you have problems.

Go to the [library's GitHub page](https://github.com/BelaPlatform/Trill-Arduino) and download the zip file of the code.

![Screenshot of where to click to download the Trill library](https://github.com/theleadingzero/smart-pillow/blob/main/wiki-images/trill-download.png)

Unzip the downloaded folder and move it to **Documents>Arduino>libraries**.

## 3b. Testing
Restart the Arduino IDE and you should see a new collection of examples in the **File>Examples>Trill** menu.

Open the `craft-print` example and upload it to your board. Be sure to select the QT Py as the board and to select the port in the **Tools>Board** and **Tools>Port** menus.

Once the sketch has finished uploading, open the serial monitor/plotter (the magnifying glass icon in the upper right of the Arduino IDE window). A series of 0000 should scroll by. Touch the electrodes on the Trill board and you should see the numbers change.

![Screenshot of craft-print serial output](https://github.com/theleadingzero/smart-pillow/blob/main/wiki-images/craft-print.png)

NOTE: If you get an error trying to upload to the board, try double clicking the small button the QT Py. A green LED should stay on. This means the board is in a mode forcing it to listen for new sketches.

### Optional Additional Testing 
If you are familiar with Processing, you can install the Trill Processing Library as well for extra debugging assistance. If you are new to Processing, it is recommended to skip this step as it is not necessary and might just get in your way.

Follow the [Processing visualisation library installation steps](https://learn.bela.io/using-trill/trill-and-arduino/#visualising-touches).

Once the QT Py board support, Trill Arduino Library, and Trill Processing Library are all installed, upload the `craft-settings` example Arduino sketch to your board. In Processing, open the `craft-settings` example Processing sketch. You may need to change the port number in line 7 of the Processing sketch.

Run the Processing sketch and you should see the black bars appear and react to your touch. The `diff` mode is recommended.


## 3b. HID Project Library
You are going to follow broadly the same steps and install a second Arduino library.

The final libary to install is the [HID Project](https://github.com/NicoHood/HID), which will make the QT Py look like a USB keyboard to a computer. 

You will repeat the same process as you did for the other Arduino library. Go to the [HID Project](https://github.com/NicoHood/HID) and download the zip file of the code. Unzip it and move the contents to **Arduino>libraries**. Restart Arduino and then you are ready to test that everything works.

![Screenshot of zip download of the HID Project](https://github.com/theleadingzero/smart-pillow/blob/main/wiki-images/hid-download.png)

## 3c. Testing the Install
You are now ready to check that you can detect touches from the Trill Craft and then send a keypress to your laptop.

Copy the ['print-test-example.ino'](https://github.com/theleadingzero/smart-pillow/blob/main/Arduino-code/print-test-example/print-test-example.ino) into a new Arduino sketch. Make sure you have selected the correct board and port in your Arduino IDE and then upload the sketch. Open the Serial Monitor and touch each of your electrodes. You should see the change in values appear on the Serial Monitor. Your board will now be sending key presses like it is a USB keyboard, that means you should be aware of where your cursor is. If you click in the top text field of the Serial Monitor, you can see the key presses from your board be entered there.

![Screenshot of Serial Monitor when the print-test-example is running](https://github.com/theleadingzero/smart-pillow/blob/main/wiki-images/final-test.png)