
## Step 1 - Install linux

If you aren't already using linux, you'll need to start.
It's possible, but not recommended to develop from windows so you'll want to go ahead and bite the bullet and learn linux.

[Installing a linux dual-boot](http://www.techotopia.com/index.php/Installing_Fedora_Linux_on_a_Windows_System_(Dual_booting)).

Plenty of guides already exist on the process of installing a dual-boot, so there's no reason to make another one of slightly worse quality than the rest, but the gist of it is that you'll need to obtain a copy of your chosen linux distribution (I recommend [Fedora](http://fedoraproject.org/get-fedora)) and create a liveUSB using a USB installer. It's possible to install it without using a USB, but I don't recommend trying the other ways.
Feel free to ask any of the other members for help on this part.

## Step 2 - Install recommended software.

Not all of these are required, but they will come in handy.

# Git
[Installation and Introduction to git](http://git-scm.com/book/en/Getting-Started.)
This is our version control system (you already know that since you're reading this from github) and you'll need to learn how to use this to work on code in any capacity.

# tmux
This isn't required, but it allows you to work with multiple terminal panes (amongst other things) which comes in handy.

On fedora enter:
```
sudo yum install tmux
``` 
on ubuntu:
```
sudo apt-get install tmux
```

# RSYNC

Fedora:
```
sudo yum install rsync
```

There's a lot that can be done with this, but for our purposes, it'll be used to put code onto the bot.
Once you have your dev environment set up, you can use the following command format to to put the code onto the bot.
```
rsync file_to_be_edited.ext root@10.2.1.1:/path/to/file
```
for example:
```
rsync follower.py root@10.2.1.1:/root/bot/follower/
```


