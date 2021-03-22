The Pi Zero (W) is not officially supported by TinyPilot, but it can be used with some success if you're options are limited.

## General suggestions

* Do not enable the read-only filesystem since the overlay filesystem consumes too much memory leading to overall slower performance.

## Lower the default framerate

By lowering the framerate from 30 fps (the default) to 15 fps the CPU usage can be drastically reduced. This not only helps to reduce the power consumption and heat dissipation, but it also improves the responsiveness of the web interface. Typed keys appear to be dropped or repeated less often. It's suggested that you edit the file `/home/tinypilot/settings.yml` and add the following lines so they become the default for both the initial installation and upgrades.

```
ustreamer_desired_fps: 15
ustreamer_drop_same_frames: 15
```
