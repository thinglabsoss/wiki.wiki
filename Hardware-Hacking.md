## Connectors and Pins

### Proximity sensor
The sensor used for the automatic backlight is the [TMD2772](https://www.digikey.ie/htmldatasheets/production/1311389/0/0/1/tmd2772-tmd2772wa.html), which also has a proximity sensor. You can enable it by running these commands: (needs to be done on every boot)

```
echo 1 > /sys/bus/iio/devices/iio:device0/events/in_proximity0_thresh_rising_en
echo 1 > /sys/bus/iio/devices/iio:device0/in_proximity0_calibscale
```
then you can get the raw value with

`cat /sys/bus/iio/devices/iio:device0/in_proximity0_raw`

### Unpopulated Footprint for Serial Port
Permanent [Connector for unpopulated Serial Port footprint (TE Internal Part#: 1-2328702-0)](https://www.te.com/en/product-1-2328702-0.html) which would let you easily connect a 10 pin 0.5mm FPC. This goes next to the USB-C port.

### Touch Panel Pinout

![grafik](https://github.com/Car-Thing-Hax-Community/wiki/assets/124909/44de3b51-793a-490f-a481-4c5391b0e60b)

```
1: GND
2: SDA
3: SCL
4: RST
5: INT
6: VCC
```