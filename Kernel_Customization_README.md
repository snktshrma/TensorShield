Kernel Customization & TA Cross-Compilation for Jetson (Tested on Jetson Orin Nano Super)

## Table of Contents
1. [Kernel Customization](#1-kernel-customization)
   - [Prerequisites](#prerequisites)
   - [Obtaining the Kernel Sources](#obtaining-the-kernel-sources)
   - [Building the Jetson Linux Kernel](#building-the-jetson-linux-kernel)
   - [Building the NVIDIA Out-of-Tree Modules](#building-the-nvidia-out-of-tree-modules)
   - [Building the NVIDIA DTBs](#building-the-dtbs)
2. [Cross Compiling a Trusted Application](#2-cross-compiling-a-trusted-application)
3. [Final steps and Flashing](#3-Flashing)


## 1. Kernel Customization


### System Configs
- Jetpack 6.1
- L4T  36.4.4
- Kernel 5.15.148-rt-tegra
- Jetson Orin Nano Super Dev Kit

### Prerequisites
  ```bash
  $ sudo apt install git
  ```

  ```bash
  $ sudo apt install build-essential bc flex bison libssl-dev zstd
  ```
* Setup "[Jetson Linux Toolchain](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/AT/JetsonLinuxToolchain.html#at-jetsonlinuxtoolchain)" to download and install the toolchain.

### Obtaining the Kernel Sources

* Install driver package BSP
* Sync the sources using Git.
* Download the kernel source files and manually extract them.
  NVIDIA recommends that you sync with Git.

#### To Sync the Kernel Sources with Git

```bash
$ cd <install-path>/Linux_for_Tegra/source  
$ ./source_sync.sh -k -t jetson-36.4.4
```

#### To Manually Download and Expand the Kernel Sources

1. Go to [https://developer.nvidia.com/embedded/jetson-linux-archive](https://developer.nvidia.com/embedded/jetson-linux-archive)
2. Download the Jetson Linux source files for your release.
3. Extract the `.tbz2` file:

   ```bash
   $ tar xf public_sources.tbz2 -C <install-path>/Linux_for_Tegra/..
   ```
4. Extract the kernel and the NVIDIA out-of-tree modules source files:

   ```bash
   $ cd <install-path>/Linux_for_Tegra/source  
   $ tar xf kernel_src.tbz2  
   $ tar xf kernel_oot_modules_src.tbz2  
   $ tar xf nvidia_kernel_display_driver_source.tbz2
   ```

   This extracts the kernel source to the `kernel/` subdirectory, and the NVIDIA out-of-tree kernel modules sources to the current directory.

### Building the Jetson Linux Kernel

1. Go to the build directory:

   ```bash
   $ cd <install-path>/Linux_for_Tegra/source
   ```
2. I built the real-time kernel, enable the real-time configuration:

   ```bash
   $ ./generic_rt_build.sh "enable"
   ```
3. To make modification, modify: 
   ```bash
   $ <install-path>/Linux_for_Tegra/source/kernel/Linux_for_Tegra/source/kernel/kernel-jammy-src/arch/arm64/configs/defconfig
   ```
   And do
   ```bash
   $ make defconf scripts
   ```
4. Run the following commands to build the Jetson Linux kernel and its in-tree modules:

   ```bash
   $ export CROSS_COMPILE=<toolchain-path>/bin/aarch64-buildroot-linux-gnu-  
   $ make -C kernel
   ```
5. Run the following commands to install the kernel and in-tree modules:

   ```bash
   $ export INSTALL_MOD_PATH=<install-path>/Linux_for_Tegra/rootfs/  
   $ sudo -E make install -C kernel  
   $ cp kernel/kernel-jammy-src/arch/arm64/boot/Image \
     <install-path>/Linux_for_Tegra/kernel/Image
   ```

### Building the NVIDIA Out-of-Tree Modules

1. Go to the build directory:

   ```bash
   $ cd <install-path>/Linux_for_Tegra/source
   ```
2. If you are building the real-time kernel, configure the following variable that pertains to the nvdisplay drivers:

   ```bash
   $ export IGNORE_PREEMPT_RT_PRESENCE=1
   ```
3. Run the following commands to build:

   ```bash
   $ export CROSS_COMPILE=<toolchain-path>/bin/aarch64-buildroot-linux-gnu-  
   $ export KERNEL_HEADERS=$PWD/kernel/kernel-jammy-src  
   $ make modules
   ```
4. Run the following commands to install:

   ```bash
   $ export INSTALL_MOD_PATH=<install-path>/Linux_for_Tegra/rootfs/  
   $ sudo -E make modules_install
   ```

### Building the DTBs

1. Go to the build directory:
    ```bash
    $ cd <install-path>/Linux_for_Tegra/source
    ```
2. Run the following commands to build:
    ```bash
    $ export CROSS_COMPILE=<toolchain-path>/bin/aarch64-buildroot-linux-gnu-
    $ export KERNEL_HEADERS=$PWD/kernel/kernel-jammy-src
    $ make dtbs
    ```
3. Run the following commands to install:
    ```bash
    $ cp kernel-devicetree/generic-dts/dtbs/* <install-path>/Linux_for_Tegra/kernel/dtb/
    ```

    Note
    If KERNEL_HEADERS points to a source directory rather than an exported headers directory or made modifications to defconf, will need to run
        ```
        make ARCH=arm64 defconfig scripts
        ```

## 2. Cross Compiling a Trusted Application

1. Download the Jetson-Linux toolchain from the Jetson release page ([https://developer.nvidia.com/embedded/jetson-linux-archive](https://developer.nvidia.com/embedded/jetson-linux-archive)).
2. Create a folder and extract the toolchain in this folder:

   ```bash
   mkdir jetson-toolchain  
   cd jetson-toolchain  
   tar xf <bootlin toolchain gcc package>
   ```
3. Download the appropriate Jetson-Linux BSP source package from the Jetson release page ([https://developer.nvidia.com/embedded/jetson-linux-archive](https://developer.nvidia.com/embedded/jetson-linux-archive)).
4. Create a folder, extract the BSP source package in this folder, and extract the `nvidia-jetson-optee-source.tbz2` file:

   ```bash
   mkdir jetson-public-srcs  
   cd jetson-public-srcs  
   tar xf <public_sources.tbz2>  
   cd Linux_for_Tegra/source  
   mkdir jetson-optee-srcs  
   cd jetson-optee-srcs  
   tar xf ../nvidia-jetson-optee-source.tbz2
   ```
5. To build the OP-TEE components (including the OP-TEE image, `optee_client`, and `optee_test` files), complete the steps in the `atf_and_optee_README.txt` file. This file is part of the `nvidia-jetson-optee-source.tbz2` file. ATF and TOS image building is only needed when you plan to change the Jetson OP-TEE.
   **Note:** You need to build the Jetson OP-TEE source package because the user CA and TA building requires the `optee_client` and `optee_os` header files and configurations.
6. Run the following command to build your trusted application:

   ```bash
   make -C <source directory> \
        CROSS_COMPILE="<jetson-toolchain>/bin/aarch64-buildroot-linux-gnu-" \
        TA_DEV_KIT_DIR="<jetson-optee-srcs>/optee/build/t234/export-ta_arm64/" \
        OPTEE_CLIENT_EXPORT="<jetson-optee-srcs>/optee/install/t234/usr" \
        TEEC_EXPORT="<jetson-optee-srcs>/optee/install/t234/usr" \
        -j"$(nproc)"
   ```
7. Copy the CA to the `/usr/sbin` directory of your Jetson device.
8. Copy the TA to the `/lib/optee_armtz` directory of your Jetson device.
9. You can now run the CA. When the CA requests services from the TA, OP-TEE automatically loads the TA from `/lib/optee_armtz`.


## 3. Flashing
1. Before flashing, make sure:
    ```bash
    $ cd Linux_for_Tegra/
    $ sudo ./tools/l4t_flash_prerequisites.sh
    $ sudo ./apply_binaries.sh
    ```
2. To flash Jetson Orin Nano:
    ```bash
    sudo ./flash.sh jetson-orin-nano-devkit mmcblk0p1
    ```
## 4. Revision and Release Notes

* This README is based on the Kernel Customization guide for Jetson Linux release **r36.4.4**. ([NVIDIA Docs][1])
* The TA cross-compilation section is based on Nvidia's OPTEE docs.

---

[1]: https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/SD/Kernel/KernelCustomization.html?utm_source=chatgpt.com "Kernel Customization — NVIDIA Jetson Linux Developer Guide"
