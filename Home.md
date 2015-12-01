# Developer instructions to create programming images for the MECT devices

The flow is based on _Freescale LTIB_ and _CodeSourcery_ development tools (now _Mentor Graphics Sourcery Tools_) with customizations for the target devices produced by [MECT s.r.l.](http://www.mect.it/).


## Download, installation and device programming

Follow the instructions on the [GitHub project page](https://github.com/MECTsrl/imx_mect).


## Most common development operations

In the following are described the procedures to perform some of the most used development operations.


### Build target images

All target images are build under

        <installdir>/images-all/<make-target-name>r<version>

The images and configurations needed by the Freescale Manufacturing Toolkit are stored in an archive named `<make-target-name>r<version>.zip` under the above directory.

The first LTIB installation builds only the programming images for the TPAC 1007 480x272 device. The images for other targets and configurations can be build using:

- the target `images` builds the images for all the targets and their configurations:

        make images

- or using specific targets, as follows:

  - `TPAC 1006 320x240` with default network address (192.168.5.211)

          make TPAC1006_320x240

  - `TPAC 1006 320x240` with network address 192.168.5.112

          make TPAC1006_IP112_320x240

  - `TPAC 1006 320x240` with network address 192.168.5.118

          make TPAC1006_IP118_320x240

  - `TPAC 1006 640x480` with default network address (192.168.5.211)

          make TPAC1006_640x480

  - `TPAC 1006 640x480` with network address 192.168.5.119

          make TPAC1006_IP119_640x480

  - `TPAC 1007 480x272` with default network address (192.168.5.211)

          make TPAC1007_480x272

  - `TPAC 1007 480x272` with default network address 192.168.5.113

          make TPAC1007_IP113_480x272

  - `TPAC 1007 480x272` with network address 192.168.5.114

          make TPAC1007_IP114_480x272

  - `TPAC 1007 480x272` with network address 192.168.5.120

          make TPAC1007_IP120_480x272

  - `TPAC 1008 800x600` with default network address (192.168.5.211)

          make TPAC1008_800x600

  - `TPAC 1008 800x600` with network address 192.168.5.208

          make TPAC1008_IP208_800x600


### Install updates

The procedure below will update the LTIB, kernel and busybox configurations, RPM spec files and the LTIB script, and will rebuild the target packages.

**NOTE that the steps below will erase the sources expanded under the RPM build tree and the existing target RPMs.  
Make sure that you have saved any local changes before starting it.**

**IMPORTANT! Note that the updates do _NOT_ include any changes to the archives and the patches under LTIB LPP (Local Package Pool) repository. These are seldom changed, but they are nevertheless essential for the consistency and correctness of a build. Use them with care and NEVER USE AN UPDATED LTIB INSTALLATION TO GENERATE PRODUCTION IMAGES!**

1. go to the _top-level installation directory_ (let's assume that it is `<installdir>`)

        cd <installdir>

1. execute the `ltib_update` make target

        make ltib_update

   which will do, in order:
   - update the _git clone_ to the latest commit on the `master` branch
   - apply the updated patches to:
     - LTIB, kernel and busybox configurations
     - spec files of the packages under `<installdir>/ltib/dist/lfs-5.1`
     - LTIB script and its modules

1. execute the `ltib_rebuild` make target

        make ltib_rebuild

   which will do, in order:
   - remove all sources left unpacked in the `<installdir>/ltib/rpm/BUILD` directory
   - remove all platform packages previously build in `<installdir>/ltib/rpm/RPMS/arm` directory
   - rebuild all platform packages
   - rebuild the archive with the programming images for the target device in `<installdir>/images-all/TPAC1007_480x272_r<version>/TPAC1007_480x272_r<version>.zip`

   where `<version>` is the image version string that is assigned to the `BUILD_RELEASE` variable in the top-level Makefile.


### Generate updates

With this procedure can be generated and uploaded to the git repository local changes made to LTIB, kernel and busybox configurations, RPM spec files and the LTIB script.

**IMPORTANT! Note that the generated updates do _NOT_ include any of the changes to the archives and patches under LTIB LPP (Local Package Pool) repository. These are seldom changed, but they are nevertheless essential for the consistency and correctness of a build.**

The steps are:

1. run the make target `ltib_genpatch`:

        make ltib_genpatch

   This creates the following patches in the `<installdir>/src` directory:

   - `ltib-mect-config.patch` which includes the changes made to the original configurations of LTIB, kernel and busybox

   - `ltib-mect-specs.patch` which includes the changes made to the original spec files used to build the RPM packages

   - `ltib-mect-bin.patch` which includes the changes made to the original LTIB script and its modules

1. review the changes using `git diff` (e.g., `git diff src/ltib-mect-config.patch`)

1. stage the desired changes (e.g., `git add src/ltib-mect-config.patch*` -- the `*` at the end includes also the MD5 signature of the patch which ws automatically generated)

1. commit the staged files to the local git index (e.g., `git commit` -- describe the changes when requested to)

1. push the committed changes to the repository (e.g., `git push`)
