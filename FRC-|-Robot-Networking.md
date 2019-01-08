# Network devices

The OM5P-AC robot radio serves as a router and a gateway, causes each FRC robot to become a mobile, _ad hoc_ network.

## Robot Radio
Addresses:

| Address type | Address | Notes |
| --- | --- | --- |
| IPv4 (static) | `10.TE.AM.1` | `TE.AM` is the four-digit team number (ours is 1759) |
### Robot Radio Configuration 

## RoboRIO
Addresses:

| Address type | Address | Notes |
| --- | --- | --- |
| mDNS | `roborio-TEAM-frc.local` | Requires Avahi, Bonjour, or some other ZeroConf implementation |
| USB | `172.22.11.2` | Only works when the RoboRIO is plugged into a PC via the USB device port (USB-A-to-USB-B cable) |
| DHCP | `10.17.59.?` | Only works when the RoboRIO is plugged into the Robot Radio via an Ethernet cable |
|  | `169.254.x.x` | Used if a DHCP connection cannot be established and no other method works |
### RoboRio Setup


### Radio Configuration

### Co-processor setup

## References
1. https://www.reddit.com/r/FRC/comments/5vflu5/usb_camera_not_showing_up_in_the_driver_station/