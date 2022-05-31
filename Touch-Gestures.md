There are 4 different touch gestures readily available in the accompanying Arduino sketches. You can use all or none of them. You can also use them in combination with each other.

All of the Arduino functions require you to at least enter the sensor number of the connected electrode on the Trill Craft. You can find this printed in white on the large PCB that holds the Trill.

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
