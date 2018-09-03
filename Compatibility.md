Controller support depends on which browser you use.

## Browsers

* Chrome
  * Works best.
  * Turn off hardware acceleration in Chrome's settings if OBS window capture doesn't work.
* OBS browser source
  * Same as Chrome.
  * Doesn't support saving or downloading files. Instead, an export option is provided where you can copy and paste the config data into a file.
  * [OBS v22 has a visual glitch with dropdowns](https://obsproject.com/mantis/view.php?id=1271) that affects some of the fields when editing configuration. I would recommend creating a config file using your normal browser and then load the file into OBS.
* Firefox
  * Misses inputs when mashing fast, but otherwise works.
  * Spotty detection of d-pad buttons depending on how the controller's d-pad is represented. If the d-pad is represented as a "Point of View Hat" in Windows, Firefox maps the d-pad to buttons which don't seem to detect presses.
* Edge
  * Not recommended.
  * Font shadow isn't drawn due to lacking SVG support.
  * Label positions are misaligned due to lacking support for SVG `dominant-baseline`.
  * Controllers untested. Might only detect controllers with a "standard" mapping (Xbox 360 or similar).

## Controllers

In general, if your controller is recognized by Windows as a game controller, then it should work.

Known working controllers:

* Wii Remote ([Windows driver](https://www.julianloehr.de/educational-work/hid-wiimote/))
  * Chrome: no issues.
  * Firefox: no issues.
  * Edge: not detected.
* Wii Remote + Classic Controller Pro ([Windows driver](https://www.julianloehr.de/educational-work/hid-wiimote/))
  * Chrome: no issues.
  * Firefox: doesn't detect d-pad button presses.
  * Edge: not detected.

Untested:

* NintendoSpy hardware. I believe these use a serial-based connection and are not recognized as a standard game controller, so I doubt I can support these.
* Other operating systems (macOS, Linux). In theory, they should work.

[Send me a message](https://twitter.com/chlorate_) if you would like to contribute.