# Building with the IntelUndi driver

The IntelUndi driver supports the 500 series NICs used on the Server platform.
NVIDIA cannot distribute this driver, so it is not included by default.  These
instructions outline how to download, unpack, and add the driver to the build.

## Download
The driver must be downloaded from Intel. Version 27.0 has been verified, but
newer versions may work.

Download PREBOOT.zip [here](https://www.intel.com/content/www/us/en/download/15755/721699/intel-ethernet-connections-boot-utility-preboot-images-and-efi-drivers.html).

* Note: The Linux download does not contain the required files.  Be sure to
  download for Windows, even if building on Linux.

## Unpack
We'll unpack PREBOOT.zip into a temporary directory and then create
"edk2-intelundi/IntelUndiPkg".  The source is inside XGigUndiDxe.zip, which is
wrapped inside additional zip layers.

The following instructions assume a workspace has already been using
the [build instructions](Build).

    # Unpack PREBOOT.zip into a temporary directory
    cd /path/to/workspace
    mkdir IntelUndi
    cd IntelUndi
    unzip /path/to/PREBOOT.zip

    # Inside PREBOOT.zip is a self-extracting zip archive, PREBOOT.exe.  We can
    # just unzip it too instead of running it.
    unzip PREBOOT.exe

    # Create the package path structure
    cd ..
    mkdir -p edk2-intelundi/IntelUndiPkg/
    cd edk2-intelundi/IntelUndiPkg/

    # Unpack the driver
    unzip ../../IntelUndi/APPS/EFI/OPENSRC/XGigUndiDxe.zip
    unzip -n ../../IntelUndi/APPS/EFI/OPENSRC/i40eUndiDxe.zip

## Build
Before building the following environment must be set:

    STUART_BUILD_OPTIONS="--verbose"
    STUART_BUILD_OPTIONS+=" --insert-packages-path edk2-intelundi"
    STUART_BUILD_OPTIONS+=" BLD_*_ENABLE_INTELUNDI=1"
    export STUART_BUILD_OPTIONS

Once set, the Server platform can be built as normal.
