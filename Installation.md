It is recommended that you use the Arduino IDE for this project.

# 1. Install QT Py Board Support
You need to add the Adafruit board library to your Arduino IDE so that the sketches can be compiled and uploaded to the QT Py. Follow the [Adafruit instructions](https://learn.adafruit.com/adafruit-qt-py/arduino-ide-setup).

### Testing the Install
Follow the [Adafruit instructions](https://learn.adafruit.com/adafruit-qt-py/using-with-arduino-ide) to check that you can successfully upload a blink sketch to your board. This has nothing to with the touch sensor part yet. That's next.

# 2. Install Arduino Libraries
## Trill Library
Follow the [Trill Arduino library installation guide](https://learn.bela.io/using-trill/trill-and-arduino/#installing-the-trill-library).

It is also recommended to [install the Processing visualisation library](https://learn.bela.io/using-trill/trill-and-arduino/#visualising-touches). It is a very useful tool for debugging.

### Testing the Install
Once the QT Py board support, Trill Arduino Library, and Trill Processing Library are all installed, upload the `craft-settings` example Arduino sketch to your board. In Processing, open the `craft-settings` example Processing sketch. You may need to change the port number in line 7.

Run the Processing sketch and you should see the black bars appear and react to your touch. The `diff` mode is recommended.


## 3. HID Project Library
The final libary to install is the [HID Project](https://github.com/NicoHood/HID), which will make the QT Py look like a USB keyboard to a computer. Follow the [installation steps](https://github.com/NicoHood/HID/wiki/Installation) from the project documentation.


