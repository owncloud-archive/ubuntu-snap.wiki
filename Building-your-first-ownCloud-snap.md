This is for developers looking for ways to modify the ownCloud snap by compiling a new version. This is not for people looking for ways to configure their existing ownCloud snap.

## Prerequisites

* [Having setup a development environment](https://github.com/owncloud/pi-image/wiki/Creating-a-Snappy-development-environment)
* [Having followed the basic tutorial](https://github.com/owncloud/pi-image/wiki/Building-your-first-snap)

## Working on the ownCloud image

On top of the basic knowledge required to build a snap, you will need to understand the following technologies

* Unix sockets and pipes
* Process forking
* GCC compilation (Makefile, flags, linking, etc.)
* Proxy
* PHP
* Apache
* SQL

### Getting a working version

*NOTE: There is a bug in Core right now which requires you to enter this command to make sudo work:*

```
$ sudo mount --bind /dev/pts /writable/classic/dev/pts
```

Switch to classic mode

```
$ snappy shell classic
```

Retrieve the source code

```
$ mkdir snaps
$ cd snaps
$ git clone -b master https://github.com/kyrofa/owncloud-snap.git
```

Create the snap

```
$ cd owncloud-snap
$ snapcraft
```

It will take a few minutes to compile the snap

### Sideload your custom snap

Open another terminal. You will lose your command history if switching back and forth between classic and snappy mode.

```
$ cd snaps/owncloud-snap
$ sudo snappy install <the name of the snap you've just created>
```