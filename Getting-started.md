## Network

Once the device has booted, you should be able to reach ownCloud by typing `owncloud.local` in your browser. This generally works on Mac systems and Linux systems if avahi/bonjour is running. Windows supports it from Windows 10 onwards.  It also might not always work if you have more advanced network configuration at home or the office.

Help is welcome in finding and suggesting tools that can help make this work more reliably.

One way to locate the device is to use your router. Many list all connected devices. The mac address starts with `b8:27`.
On most OS, you can open a command/console window and type `arp -a`. That will show you a list of IP addresses and mac addresses, letting you easily identify the IP of your device.

## Shell access

You can connect to the device using SSH, the default login and password are: ubuntu 

`$ ssh ubuntu@owncloud.local`

## Directory structure

* The read-only application: `/snaps/<snap name>/current`:
* System data directory (writeable): `/var/lib/snaps/<snap name>/current`:
* User data directory (writeable): `$HOME/snaps/<snap name>/current`:


## Useful commands

occ is available via a special command

`$ sudo owncloud.occ`

Listing running services

`$ sudo snappy service status`

Restarting a service

`$ sudo service owncloud_<service>_<snap version> restart`

Example:

`$ sudo service owncloud_mysql_9.0.0ubuntu1 restart`

Currently available services:

* apache
* mysql
* mdns-publisher

## The logs

The ownCloud log is located here:

`/var/lib/snaps/owncloud.canonical/<snap version>/owncloud/data/owncloud.log`

Monitoring

`$ sudo tail -f /var/lib/snaps/owncloud.canonical/9.0.0ubuntu1/owncloud/data/owncloud.log`

# Contributing

We're building on Snappy Ubuntu Core. See [here](https://developer.ubuntu.com/en/snappy/) for the basics on what Snappy is and [this page](https://developer.ubuntu.com/en/snappy/build-apps/) for a quick overview on how to built apps.

We try to built as much as possible on the official Ubuntu Snap for ownCloud which can be [found here](https://github.com/kyrofa/owncloud-snap/). For now, we still have a decent [todo in the issue list](https://github.com/kyrofa/owncloud-snap/issues). Once we get to the limits of what we can do there we might fork the Snap into a ownCloud repo.

In [this pi-image repo](https://github.com/owncloud/pi-image) we have the scripts which turn the Snap + base Ubuntu Core image into the end result: an image for the SD card and one for the hard disk.