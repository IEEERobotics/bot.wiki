This wiki will describe the repos our code lives in and how to clone them into a coherent codebase, suitable for development.

## Repositories

We currently use a number of repos to version control our code. Each repo contains a more or less distinct project. Our main codebase is a repo called [bot](https://github.com/NCSUhardware/bot), or [NCSUhardware/bot](https://github.com/NCSUhardware/bot). Our other repos are dependencies of bot, which have been broken out to allow reuse by other projects and a cleaner architecture.

### NCSUhardware/bot

[Bot](https://github.com/NCSUhardware/bot) is our main repo, with our main codebase.

### NCSUhardware/bot-control-android

This repo is our [Android interface](https://github.com/NCSUhardware/bot-control-android). This code is in Java, as is typical for Android apps.

### Exadler/DMCC_Library

This is the repo for [DMCC code](https://github.com/Exadler/DMCC_Library). We're currently working from an unmerged [fork](https://github.com/NCSUhardware/DMCC_Library), which we intend to merge back into Exadler's codebase after SoutheastCon.

### jschornick/pybbb

The main [pybbb](https://github.com/jschornick/pybbb) project provides easy to understand, pure Python support for interacting with the BeagleBone Black's hardware, such as its GPIO and PWM pins. We're currently working from an unmerged [fork](https://github.com/NCSUhardware/pybbb), which we intend to merge back into Jeff's codebase after SoutheastCon.

### jschornick/i2c_device

[This project](https://github.com/jschornick/i2c_device) provides a very cool way of building a generic I2C device that can support diverse hardware, given a YAML description of the hardware's I2C configuration.

## Cloning Repositories

_If you're not familiar with Git, I suggest taking a detour and learning the basics. See our [Git wiki](https://github.com/NCSUhardware/bot/wiki/Git) for resources._

Devs will need to clone the various projects onto their local machines for development. The rest of this section will assume that you're in the directory in which you wish to store our code.

### SSH Key

In order to avoid having to type your GitHub authentication information painfully frequently, you'll want to generate a public key pair for authentication with GitHub.

```
 [~/robot/current]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/daniel/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/daniel/.ssh/id_rsa.
Your public key has been saved in /home/daniel/.ssh/id_rsa.pub.
<snip>
```

You now have a public key pair, composed of a public and private RSA key, in `~/.ssh`.

```
[~/.ssh]$ ls
config  id_rsa  id_rsa.pub  known_hosts
```

On GitHub, navigate to your profile, then select "Edit Your Profile" from the upper right corner, and finally choose "SSH Keys" from the field on the left.

Choose the "Add SSH Key" option and give your key a name. Finally, copy the complete contents of `~/.ssh/id_rsa.pub` into the "Key" field.

![Screenshot of SSH Key config](https://lh4.googleusercontent.com/-HVvyYYxj2lM/Uxlsty8-2sI/AAAAAAAAU-0/SbPMyuPIuVg/w825-h656-no/2014-03-07-015028_994x790_scrot.png)

Click the green "Add Key" button to submit the key.

You'll now be able to authenticate to GitHub from this machine, using your new keypair.

### Clone NCSUhardware/bot and PyBBB Submodule

Start by cloning our main repo and the NCSUhardware/pybbb repo, as a submodule:

```
[~/robot/current]$ git clone --recursive git@github.com:NCSUhardware/bot.git
Cloning into 'bot'...
<snip>
Submodule 'pybbb' (git@github.com:NCSUhardware/pybbb.git) registered for path 'pybbb'
Cloning into 'pybbb'...
<snip>
Submodule path 'pybbb': checked out 'c43a62d47729afd918d6771da880de5887373142'
```

Note that the `--recursive` flag pulls the pybbb [submodule](http://git-scm.com/book/en/Git-Tools-Submodules#Cloning-a-Project-with-Submodules) in a single, easy step. If for some reason you already have NCSUhardware/bot and just need the submodule (`bot/pybbb` is empty), then run the following from the root of the repo:

```
git pull # Always a good idea
git submodule init
git submodule update
```

### Clone NCSUhardware/DMCC_Library

To clone the DMCC library, navigate to the directory above the main codebase clone it in the normal way:

```
[~bot]$ cd ..                                                                                         [master] 2:30:16
[~/robot/current]$ ls
bot
[~/robot/current]$ git clone git@github.com:NCSUhardware/DMCC_Library.git 
Cloning into 'DMCC_Library'...
Warning: Permanently added the RSA host key for IP address '192.30.252.128' to the list of known hosts.
remote: Reusing existing pack: 165, done.
remote: Total 165 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (165/165), 54.42 KiB | 0 bytes/s, done.
Resolving deltas: 100% (75/75), done.
Checking connectivity... done.
```

### Clone jschornick/i2c_device

From the repo above the main codebase (same one that contains `DMCC_Library` and `bot` dirs):

```
[~/robot/current]$ git clone git@github.com:jschornick/i2c_device.git
Cloning into 'i2c_device'...
Host key fingerprint is 16:27:ac:a5:76:28:2d:36:63:1b:56:4d:eb:df:a6:48
+--[ RSA 2048]----+
|        .        |
|       + .       |
|      . B .      |
|     o * +       |
|    X * S        |
|   + O o . .     |
|    .   E . o    |
|       . . o     |
|        . .      |
+-----------------+

remote: Reusing existing pack: 142, done.
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 145 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (145/145), 30.70 KiB | 0 bytes/s, done.
Resolving deltas: 100% (69/69), done.
Checking connectivity... done.
```

## Setup a Virtual Environment

TODO