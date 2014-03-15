This page will describe how to configure OpenCV on a BeagleBone Black.

## Prerequisites

Complete the [BBB Setup](https://github.com/NCSUhardware/bot/wiki/BBB-Setup) process.

## Installing

Compiling OpenCV from source on a bone takes a ridiculously long time, and at least once never completed (swapping due to lack of RAM, error'd out). Somehow (how?), we have [this already compiled install](https://drive.google.com/a/ncsu.edu/file/d/0B2hE1bM2VB6JQkk3UDE5UXVPQjg/edit?usp=sharing) that's compatible with the bone's architecture.

I would tell you to wget the tar to the bot directly, but I can't figure out a URL from Drive that allows a direct download. For now, download it to your system and then SFTP/SCP/rsync it over with `rsync opencv.tar root@192.168.7.2:/root/` or similar (assumes file in CDW).

Login to the bone (`ssh root@192.168.7.2`) and untar the CV tarball.

```
root@arm:~# ls -rc
startup  am335x_pru_package  venv  bot  i2c_device  DMCC_Library  pypruss  opencv.tar
root@arm:~# tar xf opencv.tar 
root@arm:~# ls -rc
startup  am335x_pru_package  venv  bot  i2c_device  DMCC_Library  pypruss  opencv.tar  opencv
```

Notice the new `./opencv/` directory. You may want to go ahead and delete the tar, to make room on the bone (check `df -h` for storage info). 

__Make sure the bone's clock is right! `make`/`make install` depend on correct timestamps. If the clock isn't set correctly, `make install` may try to compile the binaries from source again (needlessly), which is very much not what you wan.__

You can update your time with:

```
root@arm:~# ntpdate ntp.ubuntu.com
14 Mar 23:55:59 ntpdate[22688]: step time server 91.189.94.4 offset 2234977.441361 sec
```

There's a directory `opencv/OpenCV-2.4.2/release/`. Go there and run `make install`.