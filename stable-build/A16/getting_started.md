# Introduction

This guide provides instructions on how to build and load Android on Intel® Core™ processors for Edge Devices.

You are recommended to review the release information before proceeding with this Get Started Guide.

## Terminology
| Term  | Description |
| ------------- |-------------|
|AOSP | Android Open Source Project|
|BIOS | Basic Input/Output System|
|BM | Baremetal refers to an Android system that operates without the use of a hypervisor|
|BSP | Board Support Package|
|CRB | Customer Reference Board|
|GIT | Git – Version control system|
|HDA | High Definition Audio|
|IFWI | Intel Firmware Interface|
|ISO | ISO image – Disk image format|
|ISV | Independent Software Vendor|
|LTS | Long-Term Support|
|NIC | Network Interface Card|
|SELinux | Security-Enhanced Linux|
|USB | Universal Serial Bus|
|VMX | Virtual Machine Extensions|
|VT-d | Virtualization Technology for Directed I/O|

## Overview and Prerequisites
Android BSP is a reference implementation for testing the hardware feature enablement. This document covers the step-by-step instructions on how to build the Android BareMetal Image and installation on device.

### Requirement
* Build Host Machine
    * A 64-bit development workstation running Ubuntu* 22.04 (Jammy Jellyfish) operating system.
    * Python supported version is 3.6+. This is mainly to be inline with the latest repo command released by Google.
    * At least 350GB of free disk space on the workstation is necessary to check out the source code and store build artifacts.
* Intel® Core™ Processors
    * Supported Intel® Core™ Processor for Edge Application  
    * Minimum of 500 GB of storage
    * Flashed with the latest IFWI.
* High-speed network connectivity

NOTE:
1. Although Android\* is typically built with a GNU/Linux\* or macOS\* operating system, recommendation is to build Android images on Ubuntu\* 22.04. For setup instructions using other operating systems, refer [Build Environment section](https://source.android.com/docs/setup/start/requirements) on the AOSP website.

## Setup the build environment
Android source code consists of multiple Git* repositories. The repo tool makes it easier to work with those repositories. Do Setup Git for build environment in your build machine.

1. Create a local bin/ directory, download the repo tool to that directory, and make the binary executable with the following commands:  
```
mkdir -p ~/bin 
mkdir -p ~/bin 
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo 
chmod a+x ~/bin/repo 
export PATH=~/bin:$PATH

```

2. Install the following required packages on your 64-bit Ubuntu 22.04 LTS development workstation prior to the compilation:  

```
sudo apt-get update && \
sudo apt-get install -y \
    wget \
    openjdk-8-jdk \
    git \
    git-lfs \
    ccache \
    automake \
    lzop \
    bison \
    gperf \
    build-essential \
    zip \
    curl \
    zlib1g-dev \
    g++-multilib \
    python3-networkx \
    libxml2-utils \
    bzip2 \
    libbz2-dev \
    libbz2-1.0 \
    libghc-bzlib-dev \
    squashfs-tools \
    pngcrush \
    schedtool \
    dpkg-dev \
    liblz4-tool \
    make \
    optipng \
    maven \
    libssl-dev \
    bc \
    bsdmainutils \
    gettext \
    python3-mako \
    libelf-dev \
    sbsigntool \
    dosfstools \
    mtools \
    efitools \
    python3-pystache \
    python-is-python3 \
    flex \
    clang \
    libncurses5 \
    fakeroot \
    ncurses-dev \
    xz-utils \
    cryptsetup-bin \
    apt-transport-https \
    ca-certificates \
    lsb-release \
    rsync \
    vim \
    python-six \
    kmod \
    glslang-tools \
    software-properties-common \
    cpio \
    python3-pip \
    ninja-build \
    cutils \
    cmake \
    pkg-config \
    xorriso \
    libjson-c-dev \
    file

   ```

```
sudo pip3 install meson==1.8.3 mako==1.1.0 dataclasses pycryptodome ply==3.11  
##### OneAPI Integration support has been added but it has dependencies which need to be installed in build environment  
wget --inet4-only -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB \
| gpg --dearmor | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null && \
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" \
| sudo tee /etc/apt/sources.list.d/oneAPI.list

sudo apt-get install -y \
    intel-oneapi-ipp-devel-2021.10 \
    intel-oneapi-mkl-devel-2021.1.1

```

## Download and Build the source code
This section outlines the procedures for downloading the Android source code using the specified manifest and for building the Android BSP.

The manifest are placed in https://github.com/edge-aosp-bsp/manifest/tree/master/stable-build directory. 
BM_BSP_\*_A16.xml

1. Create a working directory:  
```
mkdir ~/\<workspace\>  
cd ~/\<workspace\>
```
2. Download the source code from the manifest  
```
    **#For the latest on the branch:**  
    repo init -u https://github.com/edge-aosp-bsp/manifest.git  

    **# Repo init with specific manifest in .repo/manifests/stable-build**  
    repo init -u https://github.com/edge-aosp-bsp/manifest.git -m stable-build/A16/BM_BSP*_A16.xml  

    **#Sync the repositories**  
    repo sync -c --force-sync -j16
    repo forall -c git lfs pull  
```
    Note: The Repo Sync process may require an extended period to complete; however, this should not be interpreted as a system crash.
    Use the “-j” flag to set the number of parallel processes in repo sync for faster builds. Adjust the value based on your CPU cores, and remove the flag if you encounter issues.

## Build Instructions
Build the image from source code based on these instructions:  
```
**# Prepare build environment**  
source build/envsetup.sh  

**# Build target can be caas-user or caas-userdebug**  
For caas-userdebug:
lunch caas-userdebug  

For caas-user:
lunch caas-user

**# Start the build for caa-userdebug**  
make flashfiles BASE_LINUX_INTEL_LTS2024_KERNEL=true -j16

**# Start the build for caa-user**  
make flashfiles BASE_LINUX_INTEL_LTS2024_KERNEL=true -j40 dist publish RELEASE_BUILD=true

**# Build output**  
find out -name *.tar.gz
out/target/product/caas/caas-releasefiles-userdebug.tar.gz
out/target/product/caas/caas-releasefiles-user.tar.gz  
Note: The file is available in this path: ~/\<workspace\>/out/target/product/caas/
```

# Android Image flashing and boot up
This section describes the steps required to configure the BIOS and prepare the USB disk for flashing the image to the CRB.  

## BIOS setting
The user to verify that the setting is correct, these settings should be the default setting of the IFWI.
Press the hotkey (such as F2, DEL, or F12) during startup to access the BIOS menu.

### BIOS Configuration  
|Name|Menu|Setting|
|----------|--------|-------|  
|eMMC 5.1 controller|Intel Advanced Menu -> PCH-IO configuration -> SCS Configuration->eMMC 5.1 controller|Disabled|
|Intel (VMX) Virtualization|Intel Advanced Menu -> CPU Configuration|Enabled|
|VT-d|Intel Advanced Menu -> System Agent (SA) Configuration|Enabled|
|Intel(R) TCC Mode|Intel Advanced Menu -> Intel(R) Time Coordinated Computing|Disabled|
|**#AC Split Lock**|Intel Advanced Menu -> Intel(R) Time Coordinated Computing|Disabled|
|OnBoard NIC|Intel Advanced Menu -> PCH-IO configuration → EFI Network|OnBoard NIC|

Note: The steps may vary according to the BIOS.

## Flash image to USB Disk  
There are 2 steps to flash caas-flashfile-<$variant>.iso to BM.
1. Flash image to USB disk, Create bootable USB Disk
2. Flash from USB stick to NVMe DUT, and boot up to Android OS.

### Step 1: Flash image to USB disk, Create bootable USB stick  
There are two methods to flash the image on USB disk
#### Method 1: Flash image to the USB disk using rufus tool  
On a Window machine: use Rufus application or other create bootable USB stick tool to flash caas-flashfile-<$variant>.iso.zip to USB disk. Rufus app can be downloaded from https://rufus.ie/en/

#### Method 2: On Ubuntu, use of dd command  
Important notice: Replace the red characters below with the target USB device node name.  
```
unzip caas-flashfile-userdebug.iso.zip  
dd if=./caas-flashfile-userdebug.iso of=/dev/sdc bs=1024M  
*#(takes 1-3 minutes depending on USB speed)*  
```
### Step 2: Flash from USB stick to NVMe DUT, and boot up to Android OS  
1. Insert the USB disk to the DUT Board
2. Enter BIOS menu by Pressing F2 during device boot
3. From BIOS Menu, BootManager Menu->Select USB disk to boot
4. Press UP arrow, PG UP, RIGHT, or HOME to proceed with installation from USB disk to DUT disk.
5. This initiates the flashing image to DUT disk.
6. Once flashing is completed, Remove the USB disk and reboot.
7. Android boots to Home Screen

## Disclaimer

All information provided here is subject to change without notice. Contact your Intel representative to obtain the latest Intel 
product specifications and roadmaps.

The products described may contain design defects or errors known as errata which may cause the product to deviate from 
published specifications. Current characterized errata are available on request.

No license (express or implied, by estoppel or otherwise) to any intellectual property rights is granted by this document. 

Copies of documents which have an order number and are referenced in this document may be obtained by calling 1-800-548-4725 or visiting the Intel Resource and Documentation Center.

Intel technologies' features and benefits depend on system configuration and may require enabled hardware, software or service activation. Performance varies depending on system configuration. No product or component can be absolutely secure. Check with your system manufacturer or retailer or learn more at intel.com.

The Bluetooth® word mark and logos are registered trademarks owned by Bluetooth SIG, Inc. and any use of such marks by Intel Corporation is under license.

© Intel Corporation. Intel, the Intel logo, and other Intel marks are trademarks of Intel Corporation or its subsidiaries. Other names and brands may be claimed as the property of othes

