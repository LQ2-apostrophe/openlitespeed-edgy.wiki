In some situations, to improve speed and security of SSL connections, you may need support for extra ciphers. `ChaCha20-Poly1305` is a notable example.

By default, OpenLiteSpeed (and OpenLiteSpeed Edgy) is installed with the latest fixes of OpenSSL 1.0.2. This OpenSSL version does not support such extra ciphers yet. A preferable choice is BoringSSL.

OpenLiteSpeed has been compatible with BoringSSL since version 1.4.26. According to a local patch at [this issue](https://github.com/litespeedtech/openlitespeed/issues/83), OpenLiteSpeed (and OpenLiteSpeed Edgy) is compatible with the commit `96e744c176328b51239df6e48a8a590e4949e6c8 (Mar 22nd, 2017 18:30:24 GMT)` of BoringSSL.

Here are the steps to install OpenLiteSpeed (or OpenLiteSpeed Edgy) with BoringSSL, without modifying any source code. (Tested up to commit `0e4a448ab8aa66a38593f68d19fa0a2e340833e4 (Jul 18th, 2017 19:58:10 GMT)` of BoringSSL.)

### Step 1: Preparation

If you do not have `root` access, get a temporary `root` access to successfully install OpenLiteSpeed.
```sh
sudo su
```

Then switch to home directory.
```sh
cd
```

### Step 2: Download and build BoringSSL

Check and install missing programs: CMake 2.8.11, Perl, Go language, Git.

Download and build the exact version of BoringSSL:
```sh
git clone -b master --single-branch https://boringssl.googlesource.com/boringssl boringssl
cd boringssl
git checkout 96e744c176328b51239df6e48a8a590e4949e6c8
mkdir build
cd build
cmake ..
make
```

Get out of `build` directory.
```sh
cd ..
```

Copy `internal.h` from subdirectory `ssl` to subdirectory `includes/openssl`.
```sh
cp ssl/internal.h include/openssl/
```

Switch to home directory again.
```sh
cd
```

### Step 3: Download and install OpenLiteSpeed (or OpenLiteSpeed Edgy)

If you are installing official OpenLiteSpeed, follow [the instructions on the official OpenLiteSpeed page](http://open.litespeedtech.com/mediawiki/index.php/Help:Install:Command_Line).

If you are installing OpenLiteSpeed Edgy, follow [the instructions at the home page of this wiki](https://github.com/LQ2-apostrophe/openlitespeed-edgy/wiki).

**Notes:**
1. After downloading OpenLiteSpeed, run the following command to avoid compilation error:
```sh
touch aclocal.m4 configure configure.ac Makefile.am Makefile.in
```

2. Change `./configure` command to the following command line:
```sh
./configure --with-bssl=../boringssl
```

### Final step: Check if BoringSSL is used by OpenLiteSpeed

Run or restart OpenLiteSpeed as usual.
```sh
/usr/local/lsws/bin/lswsctrl start
/usr/local/lsws/bin/lswsctrl restart
```

Read the main error log by running the following command or at OpenLiteSpeed admin page.
```sh
vim /usr/local/lsws/logs/error.log
```

If you see the following line in the log, then BoringSSL is used without error.
```
[NOTICE] Using [BoringSSL]
```