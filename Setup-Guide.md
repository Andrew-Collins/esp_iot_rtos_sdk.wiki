# Requirements:
To build the standalone SDK and toolchain, you need a GNU/POSIX system (Linux, BSD, MacOSX, Windows with Cygwin) with the standard GNU development tools installed: gcc, binutils, flex, bison, etc.

Please make sure that the machine you use to build the toolchain has at least 1G free RAM+swap (or more, which will speed up the build).
##Debian/Ubuntu

###Ubuntu 14.04:
```bash
$ sudo apt-get install make unrar autoconf automake libtool gcc g++ gperf \
    flex bison texinfo gawk ncurses-dev libexpat-dev python python-serial sed \
    git
```

###Later Debian/Ubuntu versions may require:
```bash
sudo apt-get install libtool-bin
```

##MacOS:
```bash
brew tap homebrew/dupes
brew install binutils coreutils automake wget gawk libtool gperf gnu-sed --with-default-names grep
export PATH="/usr/local/opt/gnu-sed/libexec/gnubin:$PATH"
```

In addition to the development tools MacOS needs a case-sensitive filesystem. You might need to create a virtual disk and build esp-open-sdk on it:
```bash
sudo hdiutil create ~/Documents/case-sensitive.dmg -volname "case-sensitive" -size 10g -fs "Case-sensitive HFS+"
sudo hdiutil mount ~/Documents/case-sensitive.dmg
cd /Volumes/case-sensitive
```

# Building
First navigate to the open sdk directory and run make:
```bash
cd ~/esp-open-sdk
make
```

Then navigate to the free rtos sdk and run make ???


HEY TIM READ DIS ONE!! : http://blog.the-jedi.co.uk/2015/02/14/esp8266-freertos-test/