# Yocto
Boot image and sdk built using [boot2qt](http://doc.qt.io/QtForDeviceCreation/qtee-custom-embedded-linux-image.html).

```
git clone git://code.qt.io/yocto/meta-boot2qt.git b2qt
cd b2qt
./b2qt-init-build-env init --device raspberrypi3
export MACHINE=raspberrypi3
. ./setup-environment.sh
# now in the build-raspberrypi3
bitbake b2qt-embedded-qt5-image && bitbake meta-toolchain-b2qt-embedded-qt5-sdk
```

Find the sdimg in tmp/deploy/images and sdk in tmp/deploy/sdk. Write sdimg to card, use sdk to build project with qmake/g++ and deploy to running device.

# Display fitment
7" display is too big: Can dremel away the backs of the buttons, but will lose all or nearly all of them. Need to find a 6.5" display that works with adafruit board. (How to configure TFP401?) In mean time, can use this to test and tune outside fascia.

# Touch input
evdev doesn't seem to work well with AR1100. Since we only support single-touch, we can fall back to tslib:

ts_calibrate to generate /etc/pointercal:
```
12187 -103 1335584 48 7861 -1134136 65536 800 480
```

environment:
```
export QT_QPA_GENERIC_PLUGINS=tslib
export TSLIB_TSDEVICE=/dev/input/by-id/usb-Microchip_Technology_Inc._AR1100_HID-MOUSE-event-mouse
```

# Display resolution
PI's built in modes do not include 800x480. Edit /boot/config.txt:
```
hdmi_cvt=800 480 60
```