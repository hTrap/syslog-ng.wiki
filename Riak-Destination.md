# Documentation
##Prerequisites
* Riak `http://docs.basho.com/riak/latest/downloads/`
* Google Protocol Buffers `https://developers.google.com/protocol-buffers/docs/downloads`
* Protobuf-c `https://github.com/protobuf-c/protobuf-c`
* flex
* bison
* gcc
* glib
* eventlog
* sudo apt-get install autoconf build-essential pkg-config libtool autotools-dev automake

##Getting Started
* 
* `git clone https://github.com/hTrap/syslog-ng.git --branch f/riaktest`
* `./autogen.sh`
* `./configure CFLAGS="-ggdb3 -O0" --prefix=$HOME/path/to/dir/syslog-ng --disable-java`
