ZMQ is an awesome messaging library that we use for communication between clients and servers.

## Install

The directions currently in the README (`sudo apt-get install libzmq-dev python-zmq`) will install the following package version on Ubuntu as of the time of writing.

```
daniel@daniel-u bot$ dpkg -s libzmq-dev
Package: libzmq-dev
Status: install ok installed
Priority: optional
Section: libdevel
Installed-Size: 873
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Architecture: amd64
Source: zeromq
Version: 2.1.11-1ubuntu1
Depends: libzmq1 (= 2.1.11-1ubuntu1)
Description: ZeroMQ lightweight messaging kernel (development libraries and header files)
 The 0MQ lightweight messaging kernel is a library which extends the
 standard socket interfaces with features traditionally provided by
 specialised messaging middleware products. 0MQ sockets provide an
 abstraction of asynchronous message queues, multiple messaging
 patterns, message filtering (subscriptions), seamless access to
 multiple transport protocols and more.
 .
 This package contains the ZeroMQ development libraries and header
 files.
Homepage: http://www.zeromq.org/
Original-Maintainer: Martin Lucina <mato@kotelna.sk>
```

```
daniel@daniel-u bot$ dpkg -s python-zmq
Package: python-zmq
Status: install ok installed
Priority: optional
Section: python
Installed-Size: 844
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Architecture: amd64
Source: pyzmq
Version: 2.1.11-1
Depends: python2.7, python (>= 2.7.1-0ubuntu2), python (<< 2.8), libc6 (>= 2.14), libzmq1
Description: Python bindings for 0MQ library
 Python bindings for 0MQ. 0MQ is a small, fast, and free
 software library that gives you message-passing concurrency
 for applications in most common languages.
 .
 The 0MQ lightweight messaging kernel is a library which
 extends the standard socket interfaces with features
 traditionally provided by specialised messaging middleware
 products. 0MQ sockets provide an abstraction of asynchronous
 message queues, multiple messaging patterns, message
 filtering (subscriptions), seamless access to multiple
 transport protocols and more.
Original-Maintainer: Debian Python Modules Team <python-modules-team@lists.alioth.debian.org>
Homepage: http://www.zeromq.org/bindings:python
```

This is undesirable, as ZMQ 2.1.11 [doesn't support filtering of published topics at the publisher](http://zguide.zeromq.org/page:all).

```
From ØMQ v3.x, filtering happens at the publisher side when using a connected protocol (tcp: or ipc:). Using the epgm:// protocol, filtering happens at the subscriber side. In ØMQ v2.x, all filtering happened at the subscriber side.
```