This page will describe the packages required to run our code and how to install them.

_Note that this wiki currently only supports Linux dev environments. It will eventually be extended to support Macs. We [don't intend to support Windows](https://github.com/NCSUhardware/bot/issues/47), as it's just too much of a pain._

I'm going to assume you're on a system that uses APT as its package manager (like Debian and derivatives like Ubuntu). The bot runs on a [version of Debian](http://rcn-ee.net/deb/flasher/wheezy/) modified to better support the BeagleBone Black, which is what drives this convention.

## Git

Install Git with:

`sudo apt-get install git`

You'll want to do some basic configuration. There are two easy ways to knock this out. Both end up creating the configuration file `~/.gitconfig`. The CLI method creates this file in a series of steps. Manually copying my example and editing the file accomplishes the same task, but the example file includes some nice config that I'm not going to cover how to set via the CLI.

This is an example `~/.gitconfig` file. You can copy it to that location and edit it to meet your preferences. You'll at least need to change the name and email.
```
[user]
    name = Daniel Farrell
    email = dfarrell07@gmail.com
[core]
    editor = vim
    autocrlf = input
[color]
    ui = true
[alias]
    logg = log --graph --oneline
[help]
    autocorrect = 1
```

Alternatively, you can issue the following CLI commands to get the most critical parts of the above config.
```
git config --global user.name "Your Name"
git config --global user.email "youremail@blah.com"
```

For more info about customizing git, see [this](http://git-scm.com/book/en/Customizing-Git) very helpful resource.