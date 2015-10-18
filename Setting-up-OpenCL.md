# Minimum Device Requirements

At minimum, you will need to have a `FULL_PROFILE` device that supports
OpenCL 1.2 or higher and have an installable client driver (ICD) for
OpenCL installed that works with your hardware.


# Ubuntu

## Nvidia

Install these packages:

```
sudo apt-get install nvidia-346 nvidia-346-uvm nvidia-opencl-dev nvidia-modprobe
sudo apt-get install nvidia-opencl-icd-346
```

## Intel or AMD

I recommend installing and using AMD's OpenCL library and ICD if you're using an
Intel or AMD device.

To do this, download the driver from the [AMD website](http://support.amd.com/en-us/download/desktop?os=Linux+x86).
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

# Debian

Begin by adding `non-free` components to  `/etc/apt/sources.list`.

```
deb <repos> jessie main non-free
deb-src <repos> jessie main non-free
```

Then refresh your package list with `sudo apt-get update`. Now try installing
[`nvidia-opencl-icd`](https://packages.debian.org/jessie/nvidia-opencl-icd) or
[`amd-opencl-icd`](https://packages.debian.org/jessie/amd-opencl-icd) if you
have an Intel or AMD device. More ICDs are available in the official
repositories. Search for them with `apt-cache search icd`.

# Arch Linux

Try installing [`intel-opencl-runtime`](https://aur.archlinux.org/packages/intel-opencl-runtime/), [`opencl-nvidia`](https://www.archlinux.org/packages/testing/x86_64/opencl-nvidia/),
 or [`amdapp-sdk`](https://aur.archlinux.org/packages/amdapp-sdk/). Note that
the AMD package provides support for both AMD and Intel devices.
