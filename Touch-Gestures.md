There are 4 different touch gestures readily available in the accompanying Arduino sketches. You can use all or none of them. You can also use them in combination with each other.

All of the Arduino functions require you to at least enter the sensor number of the connected electrode on the Trill Craft. You can find this printed in white on the large PCB that holds the Trill.

# How to Use the Arduino Code
It is recommended that you start with the [`all-gestures-example.ino` sketch](https://github.com/theleadingzero/smart-pillow/tree/main/Arduino-code/all-gestures-example). You can download the sketch or just copy and paste it into a new sketch in the Arduino IDE.

Inside the 'loop()' function you will find the two sets of comments:

    //-----------------------------------------------------------------------------
    // vvvvvvv Only change code between here vvvvvvv
    //-----------------------------------------------------------------------------

and 

    //-----------------------------------------------------------------------------
    // ^^^^^^^ Only change code above here ^^^^^^^
    //-----------------------------------------------------------------------------

You shouldn't edit any of the code outside these comments (unless you are confident you know what you are doing with Arduino sketches).

In between the comments you will find examples using each of the available touch gestures. You can change the pin numbers, copy and paste to repeat the same gesture on a second pin, or delete a guesture you don't want to use at all.

NOTE: If you are fairly fluent in C/C++, the rest of the sketch isn't embarrassing written, but it needs a proper refactor. Happy to accept pull requests!


# Touch

`isBeingTouched(pin)`
 
(where `pin` is the sensor number on the Trill)

A touch is when a sensor goes about a touch threshold. It will trigger multiple messages for as long as the touch is occurring.


# Timed Touch
`isHeldTimer(pin, ms)` 

(where `pin` is the sensor number on the Trill and `ms` is how long it needs to be touched in milliseconds)

A timed touch message is triggered only once, right after the sensor has been touched for the time limit.


# Tap
`isTapped(pin)` 

(where `pin` is the sensor number on the Trill)

A tap is when a sensor is touched for a minimum amount of time and is then released. A message is sent only once when the touch stops happening, now matter how long the touch was held.

# Double Tap
`isDoubleTapped(pin)`

(where `pin` is the sensor number on the Trill)

Two quick taps on the same electrode. A message will be sent only once after the second tap is finished.
