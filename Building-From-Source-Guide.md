#Building

##OS X

First, install dependencies with [Homebrew](http://brew.sh/):

```
brew install pkg-config
brew install ffmpeg --with-libvorbis --with-libass
brew install opencv --with-ffmpeg
```

Then install virtualenv using pip:

```
pip install virtualenv
```

Finally build and install a development version of Butterflow:

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
python setup.py develop
```

##Arch Linux

Begin by installing all the dependencies:

```
sudo pacman -S python2-virtualenv python2-setuptools python2-numpy ocl-icd ffmpeg opencv
```

Then build and install Butterflow in a virtual environment:

```
git clone https://github.com/dthpham/butterflow.git
virtualenv -p /usr/bin/python2 butterflow
cd butterflow
source bin/activate
touch lib/python2.7/site-packages/opencv.pth
echo "/usr/lib/python2.7/site-packages/" > lib/python2.7/site-packages/opencv.pth
python setup.py develop
```

#Setup

After installing the package, you still need to install at least one
vendor-specific implementation of OpenCL that supports your hardware. No setup
is necessary on OS X because support is provided by default. See
[Suggested OpenCL Packages](https://github.com/dthpham/butterflow/wiki/Suggested-OpenCL-Packages)
for some options.

For additional information on how to satisfy the OpenCL requirements, please
read [How to set up OpenCL in Linux](http://wiki.tiker.net/OpenCLHowTo). If
you're on Arch Linux, have a look at their
[GPGPU wiki page](https://wiki.archlinux.org/index.php/GPGPU).

#Testing

To test that it was built successfully (on all platforms):

```
butterflow -d
python setup.py test
```
