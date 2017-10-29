Controller support depends on which browser you use.

## Browsers

* Chrome
  * Works best.
  * Turn off hardware acceleration in Chrome's settings if OBS window capture doesn't work.
* OBS browser source
  * Same as Chrome except one issue: you cannot save (download) config files from the browser source. You can open files, so you can create your config in a normal browser and then load it into the browser source.
  * Set the source's Scale Filtering to Point to remove blur if you're not scaling it.
* Firefox
  * Misses inputs when mashing fast, but otherwise works.
  * Spotty detection of d-pad buttons depending on how the controller's d-pad is represented. If the d-pad is represented as a "Point of View Hat" in Windows, Firefox maps the d-pad to buttons which don't seem to detect presses.
* Edge
  * Not recommended.
  * Font shadow isn't drawn due to lacking SVG support.
  * Label positions are misaligned due to lacking support for SVG `dominant-baseline`.
  * Controllers untested. Might only detect controllers with a "standard" mapping (Xbox 360 or similar).

## Controllers

* Wii Remote ([Windows driver](https://www.julianloehr.de/educational-work/hid-wiimote/))
  * Chrome: no issues.
  * Firefox: no issues.
  * Edge: not detected.
* Wii Remote + Classic Controller Pro ([Windows driver](https://www.julianloehr.de/educational-work/hid-wiimote/))
  * Chrome: no issues.
  * Firefox: doesn't detect d-pad button presses.
  * Edge: not detected.

If your controller isn't listed here or if something here isn't accurate, let me know.