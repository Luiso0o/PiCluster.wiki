# Power Consumption

## Disable HDMI

If you're using the Pi without a monitor, you can simple turn off HDMI output like so:

`vi /boot/config.txt`

we modify the line:

`dtoverlay=vc4-kms-v3d`


`dtoverlay=vc4-kms-v3d,,nohdmi1`

## Underclock
...