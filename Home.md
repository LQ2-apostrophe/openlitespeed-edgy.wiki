# OpenLiteSpeed Edgy

Developed by: **LQ2'** ([Website](https://www.LQ2music.com) | [Blog](https://noisystream.LQ2music.com))

**OpenLiteSpeed Edgy** is a customized, edgy version of OpenLiteSpeed - a high-performance, lightweight, open-sourced HTTP server.

## Documentation

### Installation

#### Step 1: Check and install missing dependencies

Follow [instructions on the official OpenLiteSpeed site](http://open.litespeedtech.com/mediawiki/index.php/Help:Install:Command_Line#Dependencies).

**Note:** On some systems, before installing OpenLiteSpeed (and this version too), you may need to install the latest version of `automake` to avoid compilation errors related to `aclocal`.

#### Step 2: Download OpenLiteSpeed Edgy

Either clone this repository:
```sh
git clone https://github.com/LQ2-apostrophe/openlitespeed-edgy.git
```

Or download the latest release from [*Releases* section](https://github.com/LQ2-apostrophe/openlitespeed-edgy/releases) of this repository, then decompress it.

#### Step 3: Install OpenLiteSpeed Edgy

Go to the installation directory, compile and install the package as the root user.
```sh
cd openlitespeed-edgy
./configure
make
make install
```

**Notes:**
- Read the notes on [the official OpenLiteSpeed page](http://open.litespeedtech.com/mediawiki/index.php/Help:Install:Command_Line#Installation_Steps) for more installation configurations.
- You may install with BoringSSL (commit `96e744c176328b51239df6e48a8a590e4949e6c8`) to enable more SSL ciphers ([reference](https://github.com/litespeedtech/openlitespeed/issues/83)). You can modify the files according to the patch at the referenced link, then run one of two following commands to avoid compilation errors:
```sh
touch aclocal.m4 configure configure.ac dlossl.sh Makefile.am Makefile.in
autoreconf -i
```
If you do not want to modify the files, please wait for an automated Shell script dedicated to installing with BoringSSL.

### Configuration

Just follow [the articles on OpenLiteSpeed wiki](http://open.litespeedtech.com/mediawiki/index.php/Help:Configuration) for now. If there are any new changes specific to this version, this wiki will be updated.

## Development

### To-do

- Experimental QUIC protocol support.
- Compatibility with latest updates of OpenSSL 1.1.0 series, LibreSSL and BoringSSL.
- *(Bugfix)* Total respect to the priority specified in SSL ciphers setting.

### Changelog

See [*Releases* section](https://github.com/LQ2-apostrophe/openlitespeed-edgy/releases) for changes to OpenLiteSpeed Edgy.

See [changelog of official OpenLiteSpeed](http://open.litespeedtech.com/mediawiki/index.php/Release_Log/1.x) for more changes.

### Fixes and suggestions

Please ask for fixes and suggest new features by opening a new thread in [*Issues* section](https://github.com/LQ2-apostrophe/openlitespeed-edgy/issues) of this repository.