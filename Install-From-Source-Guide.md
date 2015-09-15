# Building

Ideally, you should install Butterflow using a package manager. The
instructions on this page are meant for those who wish to install Butterflow
from source to have access to the latest version on Github or for development
purposes.

Butterflow is confirmed to be working under OS X Yosemite, Arch Linux,
and Windows 10. It's possible to build Butterflow on different Linux
distributions but support for them is limited.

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
graphics devices. To run the included tests do `$ python setup.py tests`.
Other than that, Butterflow is ready to be used.

## Arch Linux

Begin by installing all the dependencies:

```
sudo pacman -S python2-virtualenv python2-setuptools python2-numpy ocl-icd ffmpeg opencv
```

Then build Butterflow:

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