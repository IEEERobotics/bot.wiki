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

The main [pybbb](https://github.com/jschornick/pybbb) project provides easy to understand, pure Python support for interacting with the BeagleBone Black's hardware, such as its GPIO and PWM pins. We're currently working from an unmerged [fork](https://github.com/NCSUhardware/pybbb), which we intend to merge back into Jeff's codebase after SouteastCon.
