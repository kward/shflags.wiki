Welcome to the shFlags wiki!

shFlags is a port of the Google [gflags](http://gflags.github.io/gflags/) library for Unix shell. The code is written in a way to be as portable as possible to work across a wide array of Unix variants. It is also tested with [shUnit2](https://github.com/kward/shunit2) to maintain code quality.

If you'd like to get started with shFlags, feel free to read the [documentation](https://github.com/kward/shflags/wiki/Documentation12x).

# Overview
shFlags is a Unix shell library to simplify the handling of command-line flags.

## Tested Operating Systems

  * Linux - [Ubuntu](http://ubuntu.com/) 16.04 LTS, 14.04 LTS
  * [MacOS](http://www.apple.com/macosx/) 10.13 (High Sierra), 10.12 (Sierra)

## Tested Shells

Command | Description
------- | -----------
`ash`   | [Ash](https://busybox.net/downloads/BusyBox.html) (BusyBox ash shell)
`bash`  | [BASH](http://www.gnu.org/software/bash/) (GNU Bourne Again SHell)
`dash`  | [DASH](http://gondor.apana.org.au/~herbert/dash/)
`ksh`   | [Korn Shell](http://www.kornshell.com/)
`pdksh` | [pdksh](http://web.cs.mun.ca/~michael/pdksh/) (the Public Domain Korn Shell)
`sh`    | Bourne Shell
`zsh`   | [Zsh](http://www.zsh.org/)

Development and testing of shFlags was done by [Kate Ward](mailto:kate.ward@forestent.com). See http://forestent.com/ for more info.

# Downloading

## Recent releases

Recent releases are available at https://github.com/kward/shflags/releases.

The most recent code is always available at https://github.com/kward/shflags.

Release | Date
------- | ----
[1.2.2](https://github.com/kward/shflags/releases/tag/v1.2.2) | Oct 18 2017
[1.0.3](https://drive.google.com/open?id=0ByKA2wk6evRKdk9oTmxlSGpoekk) | May 10 2009

## All releases

The 1.0.x and 1.2.x release series are stable releases. The 1.1.x (skipped) and 1.3.x (future) release series are development releases.

Release | Date
------- | ----
[1.2.2](https://github.com/kward/shflags/releases/tag/v1.2.2) | Oct 18 2017
[1.2.1](https://github.com/kward/shflags/releases/tag/v1.2.1) | Aug 17 2017
[1.2.0](https://github.com/kward/shflags/releases/tag/v1.2.0) | Jan 10 2016
[1.0.3](https://github.com/kward/shflags/releases/tag/1.0.3)  | May 10 2009
[1.0.2](https://github.com/kward/shflags/releases/tag/1.0.2)  | Nov 17 2008
[1.0.1](https://github.com/kward/shflags/releases/tag/1.0.1)  | Jul 11 2008
[1.0.0](https://github.com/kward/shflags/releases/tag/1.0.0)  | Jun 18 2008

# Miscellaneous

## Licensing
shFlags is licensed under [Apache v2.0](http://www.apache.org/licenses/LICENSE-2.0). The contents and copyright of this site and all provided source code are owned by [Kate Ward](https://www.linkedin.com/in/kate-ward-1119b9/).

## Full disclosure
Although I am currently an employee of Google Switzerland, the shflags port of gflags is not meant to reflect in any way on the work I do for Google, nor is this a work product of Google. This software is not supported or endorsed by Google, and they should not be contacted for any problems you encounter with this product.

## Thanks
A list of contributors is provided with each release (found as `doc/contributors.txt`). Many thanks go out to each of these individuals for finding bugs and/or providing support or patches.