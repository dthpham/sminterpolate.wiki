# Introduction

The instructions on this page are for those who want to work on the code, need
to have access to a specific version of Butterflow, or want to build on a
platform that doesn't have a package available yet. But ideally, you should try
to install Butterflow using a package manager if you can.

Butterflow has been successfully built and tested on several platforms including
OS X Yosemite, Windows 10, Ubuntu 15.04 (Vivid Vervet), Debian 8.2 (Jessie), and
Arch Linux. Getting Butterflow to work on other Linux distributions is possible
but support for them is limited.

# OS X

These instructions will show you how to compile and build a development
version of Butterflow using OS X's pre-installed Python.

To begin, install dependencies with [Homebrew](http://brew.sh/).

```
brew install ffmpeg --with-libvorbis --with-libass --with-libx265
brew install opencv --with-ffmpeg
```

Then install packages that will be used to set up a virtual environment.

```
sudo easy_install pip
pip install virtualenv
```

Finally build and install a development version of Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python butterflow
cd butterflow
source bin/activate
# Pick up the cv2.so module
echo "$(brew --prefix)/lib/python2.7/site-packages" > lib/python2.7/site-packages/butterflow.pth
# Alternatively, you can add Homebrew's Python site-packages to your
# PYTHONPATH. Adding this to your ~/.profile would save you the trouble of
# having to set this every time you activate the virtual environment.
# export PYTHONPATH=$PYTHONPATH:$(brew --prefix)/lib/python2.7/site-packages
python setup.py develop
```

Do a quick test with `$ butterflow --version`.

Run `$ butterflow -d` to print out a list of detected OpenCL devices. If
you encounter an error it may because you don't have a compatible graphics device.
Double check to see if your Mac is listed on Apple's
[Mac computers that use OpenCL and OpenGL graphics](https://support.apple.com/en-us/HT202823)
support page.

Lastly, run the included tests to ensure everything is set up properly with
`$ python setup.py test`. Other than that, Butterflow is ready to be used.

# Ubuntu

These instructions will show you how to get Butterflow working in Ubuntu
15.04 (Vivid Vervet). It's worthy to note that this version of Ubuntu brings
back support for FFmpeg. Installing Butterflow will be more difficult on older
versions of Ubuntu because that package is not readily available.

Begin by installing tools, development files, and a generic OpenCL library
and headers.

```
sudo apt-get install git virtualenv python-dev ocl-icd-opencl-dev \
libopencv-dev python-opencv ffmpeg
```

Now compile and install Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/dist-packages" > lib/python2.7/site-packages/butterflow.pth
python setup.py develop
```

Do a quick test with `$ butterflow --version`.

Now you have to install an ICD for OpenCL that works with your hardware. See
[Setting up OpenCL](#setting-up-opencl) for links with general instructions.
Details specific to Ubuntu are included in the following sections.

## Nvidia

Install these packages to get OpenCL working with NVIDIA drivers:

```
sudo apt-get install nvidia-346 nvidia-346-uvm nvidia-opencl-dev nvidia-modprobe
sudo apt-get install nvidia-opencl-icd-346
```

Test to see if your GPU is getting picked up with `$ butterflow -d` and then run
`$ python setup.py test` to test.

## Intel or AMD

I recommend installing and using AMD's OpenCL library and ICD if you're using an
Intel or AMD device.

To do this, the first thing you should do is to download the driver from the
[AMD website](http://support.amd.com/en-us/download/desktop?os=Linux+x86).
We're going to use version 15.9 as an example
(`amd-catalyst-15.9-linux-installer-15.201.1151-x86.x86_64.zip`).

Extract the driver package to a folder. Launch a terminal and `cd` into it and
run:

```
bash AMD-Catalyst-15.9-Linux-installer-*.run --extract .
```

Then using a 64-bit machine as an example (the commands are slightly different
on a 32-bit machine):

```
TGT_DIR="/opt/amd-opencl-icd-15.9/lib"
mkdir -p "$TGT_DIR"
# The "cp: omitting directory ... fglrx" warning is safe to ignore
cp ./arch/x86_64/usr/lib64/* "$TGT_DIR"
mkdir -p /etc/OpenCL/vendors
touch /etc/OpenCL/vendors/amd.icd
# Try adding the full path of libamocl64.so to amd.icd with a text editor if
# this next command doesn't work
echo "$TGT_DIR/libamdocl64.so" > /etc/OpenCL/vendors/amd.icd
```

Now add the location of the OpenCL library to `LD_LIBRARY_PATH` (if you want
to use AMD's OpenCL library at runtime) and test Butterflow.

```
# This isn't required:
# export LD_LIBRARY_PATH=/opt/amd-opencl-icd-15.9/lib:$LD_LIBRARY_PATH
butterflow -d
python setup.py test
```

# Debian

Begin by installing FFmpeg. The following instructions are adapted from this [guide](https://www.assetbank.co.uk/support/documentation/install/ffmpeg-debian-squeeze/ffmpeg-debian-jessie/).
This [gist](https://gist.github.com/holms/7009218) is a tad more comprehensive
and will show you how to make a package that you can manage with `apt-get`.

First add the multimedia source to bottom of `/etc/apt/sources.list`.

```
deb http://www.deb-multimedia.org jessie main non-free
deb-src http://www.deb-multimedia.org jessie main non-free
```

Then compile and install FFmpeg.

```
sudo apt-get update
sudo apt-get install deb-multimedia-keyring
sudo apt-get update
sudo apt-get remove ffmpeg
sudo apt-get install build-essential libmp3lame-dev libvorbis-dev libtheora-dev \
libspeex-dev yasm pkg-config libfaac-dev libopenjpeg-dev libx264-dev
wget http://ffmpeg.org/releases/ffmpeg-2.7.2.tar.bz2
tar xvjf ffmpeg-2.7.2.tar.bz2
cd ffmpeg-2.7.2
./configure --enable-gpl --enable-postproc --enable-swscale --enable-avfilter \
--enable-libmp3lame --enable-libvorbis --enable-libtheora --enable-libx264 \
--enable-libspeex --enable-shared --enable-pthreads --enable-libopenjpeg \
--enable-libfaac --enable-nonfree
make
sudo make install
```

Install other dependencies.

```
sudo apt-get install build-essential git python-virtualenv python-dev \
python-setuptools libopencv-dev python-opencv ocl-icd-opencl-dev \
libgl1-mesa-dev x264
```

Finally, build and install Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/dist-packages" > lib/python2.7/site-packages/butterflow.pth
python setup.py develop
```

Now you have to install at least one ICD for OpenCL that supports your hardware.

Begin by adding `non-free` components to `/etc/apt/sources.list`.

```
deb <repos> jessie main non-free
deb-src <repos> jessie main non-free
```

Then refresh your package list with `$ sudo apt-get update`.

Now try installing one of these suggested packages:

* [`nvidia-opencl-icd`](https://packages.debian.org/jessie/nvidia-opencl-icd): For NVIDIA device support
* [`amd-opencl-icd`](https://packages.debian.org/jessie/amd-opencl-icd): For AMD and Intel device support

More ICDs are available in the official repos. Search for them with `$ apt-cache
search icd`.

When finished, run `$ butterflow -d` and `$ python setup.py test` to test.

# Arch Linux

First install all the dependencies.

```
sudo pacman -S git python2-setuptools python2-virtualenv python2-numpy ocl-icd \
opencl-headers opencv ffmpeg
```

Then build and install Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv2 -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/butterflow.pth
python setup.py develop
```

Do a quick test with `$ butterflow --version`.

Now you have to install at least one installable client driver (ICD) for OpenCL
that  supports your hardware. These are some suggested packages:

* [`intel-opencl-runtime`](https://aur.archlinux.org/packages/intel-opencl-runtime/):
For Intel processor device support
* [`opencl-nvidia`](https://www.archlinux.org/packages/testing/x86_64/opencl-nvidia/):
For NVIDIA device support
* [`amdapp-sdk`](https://aur.archlinux.org/packages/amdapp-sdk/):
For AMD & Intel device support

Try installing one of those packages and then checking if your device was
detected with `$ butterflow -d` and then run the included tests with `$ python
setup.py test`.

# Setting up OpenCL

For additional information on how to satisfy the OpenCL requirements, please
read [How to set up OpenCL in Linux](http://wiki.tiker.net/OpenCLHowTo). If
you're on Arch Linux, have a look at their
[GPGPU wiki page](https://wiki.archlinux.org/index.php/GPGPU).

# Installation

You can install Butterflow outside of a virtual environment by first exiting
the virtualenv with `$ deactivate` and the running `$ python setup.py install`.
To uninstall run `$ pip uninstall butterflow`.
