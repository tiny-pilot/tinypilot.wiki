## MacroSilicon MS2109 capture devices

The MacroSilicon MS2109 is an inexpensive HDMI to USB converter chip that appeared on the market in early 2020. It's the chip inside most HDMI capture dongles.

TinyPilot's settings are configured by default for compatibility with the MacroSilicon MS2109-based devices, so they should work out of the box.

### "HDMI Video Capture", Black aluminum case, uncabled

![image](https://user-images.githubusercontent.com/7783288/91890861-187abf80-ec5e-11ea-971c-7c6ba9f9136e.png)

**Status**: Tested compatible (@mtlynch)

### "HD VIDEO CAPTURE Live Streaming", Plastic case, cabled

![image](https://user-images.githubusercontent.com/7783288/91890342-4f9ca100-ec5d-11ea-8678-4ca900a57f55.png)

**Status**: Tested compatible (@mtlynch)

**Notes**: It claims to be USB 3.0, but it's actually just [USB 2.0 painted blue](https://twitter.com/Ascii211/status/1273380591115911168).

### "HD Video Capture", Plastic case, cabled

![image](https://user-images.githubusercontent.com/20259120/92639830-ab5dce80-f2dc-11ea-8f6c-88aecb99c162.jpg)

**Status**: Tested compatible (@rvdwegen)

**Notes**: Has a secondary Micro USB output and a physical switch to switch between the attached USB cable and Micro USB.

### "Video Capture HDMI", aluminium case, cabled

![image](https://user-images.githubusercontent.com/20259120/93255829-bf04ab80-f79a-11ea-9d54-4b7f56e3ba84.jpg)

**Status**: Tested compatible (@rvdwegen)

**Notes**: MS2109 chip has no cooling element attached. Claims to be USB 3.0 but is actually 2.0

## MacroSilicon MS2130 capture devices

The MacroSilicon MS2130 upgraded version of the MS2109 HDMI to USB converter chip. The MS2130 appeared on the market around 2023.

TinyPilot's settings are configured by default for compatibility with the MacroSilicon MS2130-based devices, so they should work out of the box.

### "USB 3.0 HDMI Video Capture", Black aluminum case, uncabled

![m2130-shapeb](https://github.com/tiny-pilot/tinypilot/assets/88856877/06512184-095b-49ca-af10-7f933ea65949)

![m2130-shapea](https://github.com/tiny-pilot/tinypilot/assets/88856877/d8b384ab-217f-425c-b8b7-462ba4e627ea)

**Status**: Tested compatible (@db39)

**Notes**: Appears to be available in different shapes. Actually USB 3.0 unlike some devices using the MS2109 chip. Supports 4K 30Hz input.

**Issues**: The MacroSilicon MS2130 supports `yuyv` color mode. Unfortunately, [a bug in uStreamer](https://github.com/tiny-pilot/tinypilot/issues/1660) prevents `yuvv` mode from working.

## Toshiba TC358743 capture devices

The Toshiba TC358743 is a chip that connects to the Pi's CSI bridge. It's more expensive than the MS2109, but it gives the user more fine-grained control over the output. Its capture has a [higher color fidelity](https://tinypilotkvm.com/blog/introducing-voyager#improved-video-capture) than the MS2019, and the hardware is more reliable.

TinyPilot has been tested to work with TC358743-based chips, but it requires [manual tweaks to the installation options](https://github.com/mtlynch/tinypilot/wiki/Installation-Options#example-tc358743-hdmi-to-csi-capture-chip).

### C779, C780, C790

![image](https://user-images.githubusercontent.com/7783288/91890550-a6a27600-ec5d-11ea-8ca4-1be3ca7eac1f.png)

**Status**: Tested compatible (@mtlynch)

### Lusya HDMI to CSI-2 Adapter Board

![image](https://user-images.githubusercontent.com/7783288/91890390-63e09e00-ec5d-11ea-9880-55852d5b3e54.png)

**Status**: Tested compatible (@mtlynch)

### Auvidea B101 HDMI to CSI-2 Bridge

![image](https://user-images.githubusercontent.com/7783288/91890480-8b376b00-ec5d-11ea-92b9-f11d61686ff8.png)

**Status**: Untested