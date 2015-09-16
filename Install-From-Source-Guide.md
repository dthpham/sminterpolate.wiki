# Building

Ideally, you should install Butterflow using a package manager. The
instructions on this page are meant for those who wish to install Butterflow
from source to have access to the latest version on Github or for general
development.

Butterflow has been successfully built and tested on several platforms including
OS X Yosemite, Windows 10, Ubuntu 15.04 (Vivid Vervet), and Arch Linux. Getting
Butterflow to work on other Linux distributions is possible but support for
them is limited.

## OS X

These instructions will show you how to compile and build a development
version of Butterflow using OS X's pre-installed Python.

To begin, install dependencies with [Homebrew](http://brew.sh/):

```
brew install pkg-config
brew install ffmpeg --with-libvorbis --with-libass --with-libx265
brew install opencv --with-ffmpeg
```

Install packages to set up a virtual environment:

```
sudo easy_install pip
pip install virtualenv
```

Finally build and install a development version of Butterflow:

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python butterflow
cd butterflow
source bin/activate
echo "$(brew --prefix)/lib/python2.7/site-packages" > lib/python2.7/site-packages/opencv.pth
# Alternatively, you can add Homebrew's Python site packages to your 
# PYTHONPATH to pick up the cv2.so module:
# export PYTHONPATH=$PYTHONPATH:$(brew --prefix)/lib/python2.7/site-packages
#
# You can add this to your ~/.profile to avoid having to do this every time you
# activate the virtual environment. This would be useful if you plan on 
# installing Butterflow system wide (though not recommended).
# export PYTHONPATH=$PYTHONPATH:$(brew --prefix)/lib/python2.7/site-packages
python setup.py develop
```

Do a quick test with `$ butterflow --version`.

No OpenCL set up is necessary on OS X because Apple provides support for
it by default. You can run `$ butterflow -d` to print out a list of detected
graphics devices. To run the included tests do `$ python setup.py test`.
Other than that, Butterflow is ready to be used.

# Ubuntu

These instructions will show you how to get Butterflow working under Ubuntu 
15.04. It's worthy to note that this version of Ubuntu brings back support for
FFmpeg - which Butterflow depends on. Installing Butterflow will be more 
difficult on older versions of Ubuntu because the package will not be readily
available.

First, begin by installing tools, development files, and a generic OpenCL
library and headers.

```
sudo apt-get install git virtualenv
sudo apt-get install python-dev
sudo apt-get install ocl-icd-opencl-dev
sudo apt-get install libopencv-dev python-opencv
sudo apt-get install ffmpeg
```

After installing all the dependencies you can start building Butterflow:

```
cd ~/Desktop
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/dist-packages" > lib/python2.7/site-packages/opencv.pth
python setup.py develop
```

Run a quick test with `$ butterflow --version`.

The next thing you will have to do is to set up OpenCL for your hardware. 
General instructions on how to do that is available in the [Setting up OpenCL]
(#setting-up-opencl) section below.

As an aside, if you're using an AMD or Intel device on Ubuntu, I recommend
installing and using AMD's OpenCL library and ICD loader for Butterflow. Basic
steps on how to do this can be found in this [link](http://wiki.tiker.net/OpenCLHowTo)
but we'll also walk you through it here.

The first thing you should do is to download the driver from the 
[AMD website](http://support.amd.com/en-us/download/desktop?os=Linux+x86).
I have version 15.9.

Extract the driver package to a folder. Launch a terminal and `cd` into it.
Using a 64-bit machine as an example (the commands are slightly different on a 
32-bit machine), do this:

```
TGT_DIR="/opt/amd-opencl-icd-15.9/lib"
mkdir -p "$TGT_DIR"
cp ./arch/x86_64/usr/lib64/* "$TGT_DIR"
mkdir -p /etc/OpenCL/vendors
touch /etc/OpenCL/vendors/amd.icd
echo "$TGT_DIR/libamdocl64.so" > /etc/OpenCL/vendors/amd.icd
```

Now add the location of the OpenCL library to `LD_LIBRARY_PATH` (if you want
to use AMD's OpenCL library at runtime) and test Butterflow:

```
export LD_LIBRARY_PATH=/opt/amd-opencl-icd-15.9/lib:$LD_LIBRARY_PATH
butterflow -d
python setup.py test
```

Butterflow is now ready to be used.

## Arch Linux

First, install some tools to set up a virtual environment and dependencies.

```
sudo pacman -S git
sudo pacman -S python2-setuptools python2-virtualenv python2-numpy
sudo pacman -S ocl-icd opencv ffmpeg
```

You are now ready to build Butterflow:

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/opencv.pth
python setup.py develop
```

You can run a quick test with `$ butterflow --version`. 

When finished you still need to set up OpenCL. Proceed to the next section
below. When finished you can run the included tests with `$ python setup.py
test`.

# Setting up OpenCL

After installing the package, you still need to install at least one
vendor-specific implementation of OpenCL that supports your hardware. No setup
is necessary on OS X because OpenCL support is provided by default.

For additional information on how to satisfy the OpenCL requirements, please
read [How to set up OpenCL in Linux](http://wiki.tiker.net/OpenCLHowTo). If
you're on Arch Linux, have a look at their
[GPGPU wiki page](https://wiki.archlinux.org/index.php/GPGPU).

When finished, run `$ butterflow -d` to print out a list of detected devices.

# System wide installation

You can install Butterflow outside of a virtual environment by using the same
commands from the [Building](#building) section but you will need to omit all 
calls to `virtualenv`. Instead of running `$ python setup.py develop` do 
`$ python setup.py install`. To uninstall run `$ pip uninstall butterflow`.