# Power Consumption

## Disable HDMI

If you're using the Pi without a monitor, you can simple turn off HDMI output like so:

`vi /boot/config.txt`

we modify the line:

`dtoverlay=vc4-kms-v3d`


`#dtoverlay=vc4-kms-v3d`

We add these lines at the end of the file:
`gpu_mem=16
dtoverlay=disable-bt
dtoverlay=disable-wifi`

We modify the lines:

`dtparam=audio=on` to `dtparam=audio=off`

`camera_auto_detect=1` to `camera_auto_detect=0`

`display_auto_detect=1` to `display_auto_detect=0`

`#arm_freq=800` to `arm_freq=600`


## Underclock
...