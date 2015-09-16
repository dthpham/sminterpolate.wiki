# Building

Ideally, you should install Butterflow using a package manager. The
instructions on this page are meant for those who wish to install Butterflow
from source to have access to the latest version on Github or for general
development.

Butterflow has been tested and works under OS X Yosemite, Ubuntu 15.04 
(Vivid Vervet), Arch Linux, and Windows 10. It's possible to build Butterflow on
different Linux distributions but support for them is limited.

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
# Add this to your ~/.profile if you want to avoid doing this
# every time you activate the virtual environment
export PYTHONPATH=$PYTHONPATH:$(brew --prefix)/lib/python2.7/site-packages
python setup.py develop
# Run a quick test
butterflow -h
```

No OpenCL set up is necessary on OS X because Apple provides support for
it by default. You can run `$ butterflow -d` to print out a list of detected
graphics devices. To run the included tests do `$ python setup.py test`.
Other than that, Butterflow is ready to be used.

# Ubuntu

These instructions will show you how to get Butterflow working under Ubuntu 
15.04. Note that this version of Ubuntu brings back support for FFmpeg. 
Installing Butterflow will be more difficult on older versions of Ubuntu 
because of the lack of support for FFmpeg.

First, begin by installing tools, development files, and a generic OpenCL
library and headers.

```
sudo apt-get install git virtualenv python-dev
sudo apt-get install ocl-icd-libopencl1 opencl-headers
sudo apt-get install libopencv-dev python-opencv
sudo apt-get install ffmpeg
```

After installing all the dependencies you can start building Butterflow:

```
cd ~/Desktop
git clone https://github.com/dthpham/butterflow.git
virtualenv -p/usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/dist-packages" > lib/python2.7/site-packages/opencv.pth
python setup.py develop
```

Run a quick test with `$ butterflow --version`.

The next thing you will have to do is to set up OpenCL for your hardware. 
General instructions on how to do that is available in the Setting up OpenCL
section below.

Run `$ butterflow -d` to confirm that your device is set up properly.

As an aside, if you're using an AMD or Intel device on Ubuntu, I recommend
installing and using AMD's OpenCL library and ICD loader with Butterflow. Basic
steps on how to do this can be found in this [link]() but we'll also walk
you through it here.

So the first thing you should do is to download the driver
from the AMD  [website](http://support.amd.com/en-us/download/desktop?os=Linux+x86).
I have version 15.9.

Extract the driver package to a folder. Launch a terminal and `cd` into it.
Using a 64-bit machine as an example (the commands are slightly different on a 
32-bit machine), do this:

```
TGT_DIR="/opt/amd-opencl-icd-15.9/lib"
mkdir -p "$TGT_DIR"
cp ./arch/x86_64/usr/lib64/* "$TGT_DIR"
mkdir -p /etc/OpenCL/vendors
sudo touch /etc/OpenCL/vendors/amd.icd
echo "$TGT_DIR/libamdocl64.so" > /etc/OpenCL/vendors/amd.icd
```

Now add the location of the OpenCL library to `LD_LIBRARY_PATH` and test
Butterflow:

```
export LD_LIBRARY_PATH=/opt/amd-opencl-icd-15.9/lib:$LD_LIBRARY_PATH
butterflow -d
python setup.py test
```

Butterflow is now ready to be used.

## Arch Linux

First, begin by installing utilities that will be used when building and aall of
Butterflow's dependencies:

```
sudo pacman -S python2-virtualenv python2-setuptools python2-numpy ocl-icd ffmpeg opencv
```

You are now ready to build Butterflow:

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
# To pick up OpenCV
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/opencv.pth
python setup.py develop
# Run a quick test
butterflow -h
```

When finished you still need to set up OpenCL. Proceed to the next section below.

# Setting up OpenCL

After installing the package, you still need to install at least one
vendor-specific implementation of OpenCL that supports your hardware. No setup
is necessary on OS X because OpenCL support is provided by default.

For additional information on how to satisfy the OpenCL requirements, please
read [How to set up OpenCL in Linux](http://wiki.tiker.net/OpenCLHowTo). If
you're on Arch Linux, have a look at their
[GPGPU wiki page](https://wiki.archlinux.org/index.php/GPGPU).

When finished, run `$ butterflow -d` to print out a list of detected devices
devices and to confirm that OpenCL was set up correctly.

# Testing

Butterflow comes with tests. You can run them to see if Butterflow is set
up and built correctly with this command:

```
python setup.py test
```

# Installing outside of a virtual environment

You can install Butterflow outside of a virtual environment by using the same
commands from the Building section but you will need to omit all calls to
virtualenv. Instead of running `$ python setup.py develop` do `$ python 
setup.py install`. To uninstall run `$ pip uninstall butterflow`.