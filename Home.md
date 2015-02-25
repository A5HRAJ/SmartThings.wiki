This is a SmartThings Device Type for Somfy Z-Wave Shades.

Toggle switches don't work well without accurate status, so I added discrete Up, Down, and Stop tiles.
I also disabled automatic polling, so the status will always reflect the last button you pressed.

<img src="http://virtual-host-discourse.global.ssl.fastly.net/uploads/smartthings/14971/52c6195486bef81e.PNG" width="281" height="500">

Known Issues:
Pressing a button immediately after another button won't operate the shade, but it will change the status.
Pressing Refresh will poll the ZRTSI for the current status, which may be inaccurate.
Automatic polling is disabled, so using your Somfy remote will not update the status.

If any of you have programing experience, please let me know how I can improve this!