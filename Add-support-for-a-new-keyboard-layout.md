TinyPilot, by default, assumes the target system expects a QWERTY keyboard layout, but it's possible to [configure TinyPilot for other keyboard layouts](https://github.com/mtlynch/tinypilot#options). If your desired keyboard layout isn't supported, you can contribute support for it.

## Preparing to capture

1. On TinyPilot, copy [`/app/hid/keycodes/qwerty.py`](https://github.com/mtlynch/tinypilot/blob/9503ea56074f05412499e10d6eb9f68a715644f3/app/hid/keycodes/qwerty.py) to a new file, e.g., `/app/hid/keycodes/mylayout.py` (where `mylayout.py` is the proper name of your keyboard layout)
1. On the target computer, install the [evtest](https://manpages.ubuntu.com/manpages/trusty/man1/evtest.1.html) utility.
1. Connect a keyboard with the desired layout to the target computer.
1. Run `evtest /dev/input/event1` to see if that's the keyboard you connected
  * Type keys and see if evtest print them.
  * If it's not the right input, try the next event number, e.g., `event2` until you find the right path.

## Enumerating keycodes

1. Press the 'A' key on your keyboard.
1. Check the output from evtest. It will print a keycode like `70038`, which represents an HID code of `0x38`.
1. In your `mylayout.py`, find `KEYCODE_A` and assign it the hex value that appeared in evtest when you pressed that key.
1. Repeat steps 1-3 for each key on your keyboard.

## Defining new keycodes

Each layout file defines named constants for each possible key. If you find a key with no existing named constant, define a new one and add it to your layout file with the value from evtest. In every other layout file in `keycodes/`, add the new constant to the bottom with an assignment of `0x0`.

Then, open up [keycodes.info](https://keycode.info/) in a web browser. Press the unrepresented key with the browser window focused. Note the code that appears when you push that button, which is the key's JavaScript keycode. Add the JavaScript keycode as the key in the giant dict in [`app/js_to_hid.py`](https://github.com/mtlynch/tinypilot/blob/9503ea56074f05412499e10d6eb9f68a715644f3/app/js_to_hid.py), mapping it to the new named constant you defined in your layout file.

## Other resources

* [Keyboard layouts](http://kbdlayout.info/)