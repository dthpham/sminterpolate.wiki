# Introduction

Ideally, you should install Butterflow using a package manager. The
instructions on this page are meant for those who wish to install Butterflow
from source and inside a virtual environment in order to have access to the
latest version on Github or for general development.

Butterflow has been successfully built and tested on several platforms including
OS X Yosemite, Windows 10, Ubuntu 15.04 (Vivid Vervet), and Arch Linux. Getting
Butterflow to work on other Linux distributions is possible but support for them
is limited.

# OS X

These instructions will show you how to compile and build a development
version of Butterflow using OS X's pre-installed Python.

To begin, install dependencies with [Homebrew](http://brew.sh/).

```
brew install pkg-config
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
echo "$(brew --prefix)/lib/python2.7/site-packages" > lib/python2.7/site-packages/cv.pth
# Alternatively, you can add Homebrew's Python site-packages to your
# PYTHONPATH to pick up the cv2.so module. Adding this permanently to your
# would save you the trouble of having to set this every time you activate
# the virtual environment.
# export PYTHONPATH=$PYTHONPATH:$(brew --prefix)/lib/python2.7/site-packages
python setup.py develop
```

Do a quick test with `$ butterflow --version`.

Usually you would have to set up OpenCL at this point but that's not necessary
necessary on OS X because Apple provides support for it by default. You can run
`$ butterflow -d` to print out a list of detected graphics devices. If you're
getting some errors it may because you don't have a compatible graphics device.
See if your Mac is listed on Apple's
[Mac computers that use OpenCL and OpenGL graphics](https://support.apple.com/en-us/HT202823)
support page.

You should run the included tests to ensure everything is set up properly with
`$ python setup.py test`.

Other than that, Butterflow is ready to be used.

# Ubuntu

These instructions will show you how to get Butterflow working under Ubuntu
15.04. It's worthy to note that this version of Ubuntu brings back support for
FFmpeg - which Butterflow depends on. Installing Butterflow will be more
difficult on older versions of Ubuntu because that package will not be readily
available.

Begin by installing tools, development files, and a generic OpenCL library
and headers.

```
sudo apt-get install git virtualenv python-dev ocl-icd-opencl-dev \
libopencv-dev python-opencv ffmpeg
```

Now you can start compiling and installing Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/dist-packages" > lib/python2.7/site-packages/cv.pth
python setup.py develop
```

Do a quick test with `$ butterflow -V`.

The next thing you have to do is to set up OpenCL for your hardware. See the
[Setting up OpenCL](#setting-up-opencl) section below for links that contain
general instructions on how to do this. Details specific to Ubuntu are included
in the following sections.

## NVIDIA

Ubuntu comes with several NVIDIA OpenCL ICDs that you can use. Run `$ apt-cahce
search icd` for a list of options. The latest driver package is
[`nvidia-opencl-icd-346`](http://packages.ubuntu.com/vivid/amd64/misc/nvidia-opencl-icd-346)
and I recommend that you try installing that first. Test with `$ butterflow -d`
and then `$ python setup.py test`.

## Intel or AMD

If you're using an AMD or Intel device on Ubuntu, I recommend installing and
using AMD's OpenCL library and ICD for Butterflow.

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

Begin by installing dependencies.

```
sudo apt-get install build-essential git python-virtualenv python-dev \
python-setuptools libopencv-dev python-opencv ocl-icd-opencl-dev \
libgl1-mesa-dev libav-tools x264
```

Finally, build and install Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/dist-packages" > lib/python2.7/site-packages/cv.pth
python setup.py develop
```

Now you have to install at least one installable client driver (ICD) for OpenCL
that supports your hardware.

Begin by adding `contrib` and `non-free` components to your
`/etc/apt/sources.list`.

```
# Add `contrib` and `non-free` to all default repos
deb <repos> jessie main contrib non-free
deb-src <repos> jessie main contrib non-free
```

Then refresh your package list with `$ sudo apt-get update`.

Now try installing one of these suggested packages:

* [`nvidia-opencl-icd`](https://packages.debian.org/jessie/nvidia-opencl-icd): For NVIDIA device support
* [`amd-opencl-icd`](https://packages.debian.org/jessie/amd-opencl-icd): For AMD and Intel device support

More ICDs are available in the official repos. Search for them with `$ apt-cache
search icd`.

Once finished, run `$ butterflow -d` and `$ python setup.py test` to test.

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
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/cv.pth
python setup.py develop
```

Do a quick test with `$ butterflow -V`.

Now you have to install at least one installable client driver (ICD) for OpenCL
that  supports your hardware. These are some suggested packages:

* [`intel-opencl-runtime`](https://aur.archlinux.org/packages/intel-opencl-runtime/):
For Intel processor device support
* [`opencl-nvidia`](https://www.archlinux.org/packages/testing/x86_64/opencl-nvidia/):
For NVIDIA device support
* [`amdapp-sdk`](https://aur.archlinux.org/packages/amdapp-sdk/):
For AMD & Intel device support

Try installing one of those packages and then checking if your device was detected
with `$ butterflow -d` and then run the included tests with `$ python setup.py
test`.

# Setting up OpenCL

For additional information on how to satisfy the OpenCL requirements, please
read [How to set up OpenCL in Linux](http://wiki.tiker.net/OpenCLHowTo). If
you're on Arch Linux, have a look at their
[GPGPU wiki page](https://wiki.archlinux.org/index.php/GPGPU).

# Installation

You can install Butterflow outside of a virtual environment by first exiting
the virtualenv with `$ deactivate` and the running `$ python setup.py install`.
To uninstall run `$ pip uninstall butterflow`.