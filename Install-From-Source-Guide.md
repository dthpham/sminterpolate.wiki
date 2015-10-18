# Supported Platforms

Butterflow has been successfully built and tested on several platforms including
OS X Yosemite, Windows 10, Ubuntu 15.04 (Vivid Vervet), Debian 8.2 (Jessie), and
Arch Linux. Getting Butterflow to work on other Linux distributions may be
possible but expect support to be limited.

# OS X

These instructions will show you how to compile and build a development version
of Butterflow using OS X's pre-installed Python.

To begin, install dependencies with [Homebrew](http://brew.sh/).

```
brew install ffmpeg
brew install homebrew/science/opencv --with-ffmpeg --with-opengl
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
# PYTHONPATH. Adding this to your ~/.profile will save you the trouble of
# having to set this every time you activate the virtual environment:
# export PYTHONPATH=$PYTHONPATH:$(brew --prefix)/lib/python2.7/site-packages
python setup.py develop
```

Luckily Apple provides support for OpenCL by default on all newer Macs so you
will be able to take advantage of some accelerated methods without having to set
anything up. Try running `butterflow -d` to print out a list of detected OpenCL
devices. If you encounter an error it may be because you don't have a
[compatible graphics device](https://github.com/dthpham/butterflow/wiki/Setting-up-OpenCL#minimum-device-requirements).
Double check to see if your Mac is listed on Apple's
[Mac computers that use OpenCL and OpenGL graphics](https://support.apple.com/en-us/HT202823)
support page. Remember that you can always revert to using the software
rendering mode with the `-sw` flag.

Other than that, Butterflow is ready to be used.

# Ubuntu

These instructions will show you how to get Butterflow working in Ubuntu
15.04 (Vivid Vervet). It's worthy to note that this version of Ubuntu brings
back support for FFmpeg. Installing Butterflow will be more difficult on older
versions of Ubuntu because that package is not readily available.

Begin by installing tools, development files, and a generic OpenCL library
and headers.

```
sudo apt-get install git virtualenv python-dev ocl-icd-opencl-dev libopencv-dev python-opencv ffmpeg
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

# Debian

Begin by installing FFmpeg. The following instructions are adapted from this [guide](https://www.assetbank.co.uk/support/documentation/install/ffmpeg-debian-squeeze/ffmpeg-debian-jessie/).
This [gist](https://gist.github.com/holms/7009218) is a tad more comprehensive
and will show you how to make a package that you can manage with `apt-get`.

First add the multimedia source to bottom of `/etc/apt/sources.list`.

```
deb http://www.deb-multimedia.org jessie main non-free
deb-src http://www.deb-multimedia.org jessie main non-free
```

Now update your package list and keyring.

```
sudo apt-get update
sudo apt-get install deb-multimedia-keyring
sudo apt-get update
```

Download the latest package of FFmpeg from their [homepage](http://ffmpeg.org/releases/). Extract it to a folder, `cd` into it
and run:

```
sudo apt-get install build-essential libmp3lame-dev libvorbis-dev libtheora-dev libspeex-dev yasm pkg-config libfaac-dev libopenjpeg-dev libx264-dev
./configure --enable-gpl --enable-postproc --enable-swscale --enable-avfilter --enable-libmp3lame --enable-libvorbis --enable-libtheora --enable-libx264 --enable-libspeex --enable-shared --enable-pthreads --enable-libopenjpeg --enable-libfaac --enable-nonfree
make
sudo make install
```

Install all other dependencies.

```
sudo apt-get install build-essential git python-virtualenv python-dev python-setuptools libopencv-dev python-opencv ocl-icd-opencl-dev libgl1-mesa-dev x264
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

# Arch Linux

First install all the dependencies.

```
sudo pacman -S git python2-setuptools python2-virtualenv python2-numpy ocl-icd opencl-headers opencv ffmpeg
```

Now build and install Butterflow.

```
git clone https://github.com/dthpham/butterflow.git
virtualenv2 -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/butterflow.pth
python setup.py develop
```

# OpenCL Acceleration

Refer to the [Setting up OpenCL](https://github.com/dthpham/butterflow/wiki/Setting-up-OpenCL)
wiki page for details on how to take advantage of hardware acceleration with
OpenCL.

# Testing

You can run a suite of tests against Butterflow to ensure everything is set
up properly with `python setup.py test` or just `nosetests` if you have [
nose](https://nose.readthedocs.org/en/latest/) installed.

# Installing

You can install Butterflow outside of a virtual environment by first exiting
the virtualenv with `deactivate` and the running `python setup.py install`.
To uninstall run `pip uninstall butterflow`.