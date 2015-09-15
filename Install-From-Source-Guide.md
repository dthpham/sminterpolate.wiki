# Building

## OS X

First, install dependencies with [Homebrew](http://brew.sh/):

```
brew install pkg-config
brew install ffmpeg --with-libvorbis --with-libass --with-libx265
brew install opencv --with-ffmpeg
```

Then install packages to set up a virtual environment:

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
```

## Arch Linux

Begin by installing all the dependencies:

```
sudo pacman -S python2-virtualenv python2-setuptools python2-numpy \
ocl-icd ffmpeg opencv
```

Then:

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/opencv.pth
python setup.py develop
```

# Setup OpenCL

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