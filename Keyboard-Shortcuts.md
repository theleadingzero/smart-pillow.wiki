You can use your pillow to control any streaming service you would like as long as it can be controlled by a keyboard. Here is a list of services and key combinations for convenience, but it is not an exhaustive list. If a particular key combination does not seem to work, visit the documentation on the service provider's site in case there has been a change not listed here.

# How to translate a keyboard shortcut into Arduino code

For each key use the code function `Keyboard.press()` and then `Keyboard.ReleaseAll()` when all the keys have been listed.

The full list of names for the keys can be found in the [Arduino documentation](https://www.arduino.cc/reference/en/language/functions/usb/keyboard/keyboardmodifiers/). For more advanced use of keyboard control, see the [Arduino HID Project documentation](https://github.com/NicoHood/HID/wiki/Keyboard-API#improved-keyboard).

For example, to press only the space bar:

    Keyboard.press(KEY_SPACE);
    Keyboard.releaseAll();

To press only m:

    Keyboard.press('m');
    Keyboard.releaseAll();

Each key in a multiple key shortcut gets its own line of code. Here is an example of the CMD + Left Arrow on a Mac:

    Keyboard.press(KEY_LEFT_GUI);
    Keyboard.press(KEY_RIGHT_ARROW);
    Keyboard.releaseAll();


# Disney+
_Note these are not from official documentation, but from this [third party site](https://www.androidauthority.com/disney-plus-keyboard-shortcuts-1067100/)_


* M – Mute sound.
* F – Fullscreen mode.
* Esc – Exit fullscreen mode.
* Spacebar – Play or pause video.
* Right arrow – Go forward 10 seconds in a video.
* Left arrow – Go back 10 seconds in a video.
* Tab – Move through top menu options or movie and TV choices.
* Enter – Used when highlighted movie, TV show, or menu item is ready.


# Netflix
_A selection from the [Netflix documentation](https://help.netflix.com/en/node/24855)_

* Play / Pause - Enter or Space bar (Note: The space bar also works on the Windows 8 and Windows 10 apps).
* Full screen - F
* Exit full screen - Esc (Note: Esc also works on the Windows 10 app).
* Rewind 10 seconds - Left arrow
* Fast forward 10 seconds - Right arrow
* Increase volume - Up arrow
* Decrease volume - Down arrow
* Mute - M
* Skip intro - S


# Spotify
_A selection from the [Spotify documentation](https://support.spotify.com/uk/article/keyboard-shortcuts/)_

NOTE: Ctrl shortcuts are for Windows and Cmd are for Mac.

* Play/pause - Space 
* Repeat - Ctrl-R or Cmd-R
* Shuffle - Ctrl-S or Cmd-S
* Next track - Ctrl-Right or Ctrl-Cmd-Right
* Previous track - Ctrl-Left or Ctrl-Cmd-Left
* Volume up - Ctrl-Up or Cmd-Up
* Volume down - Ctrl-Down or Cmd-Down
* Mute - Ctrl-Shift-Down or Cmd-Shift-Down
* Max volume - Ctrl-Shift-Up or Cmd-Shift-Up
* Go back - Alt-Left or Cmd-Alt-Left
* Go forward - Alt-Right or Cmd-Alt-Right
* Play selected row - Enter 




# Youtube
_A selection from the [Youtube documentation](https://support.google.com/youtube/answer/7631406?hl=en-GB)_

* Spacebar - Play/Pause when the seek bar is selected. Activate a button if a button has focus.
* Play/Pause Media Key on keyboards - Play/Pause.
* k - Play/Pause in the player.
* m - Mute/unmute the video.
* j - Seek backwards 10 seconds in player.
* l - Seek forwards 10 seconds in player.
* , - While the video is paused, skip to the next frame.
* . - While the video is paused, go back to the previous frame.
* \> - Speed up the video playback rate.
* \< - Slow down the video playback rate.
* f - Activate full screen. If full screen mode is enabled, activate 'f' again or press Escape to exit full screen mode.
* c - Activate closed captions and subtitles if available. To hide captions and subtitles, activate 'c' again.
* Shift+N - Move to the next video (If you're using a playlist, will go to  the next video of the playlist. If not using a playlist, it will move  to the next YouTube suggested video).
* Shift+P - Move to the previous video. Note that this shortcut only works when you're using a playlist.



