# Buildroot

`Buildroot` is a well-known embedded Linux build toolchain, which has a small size, and active community support. It has some notable disadvantage: it has not a package manager, so all your system will be built as a single solid bootable image, which has no external package repository for package install and update. It is not a problem until the user base is not large.

This project is made with following these manuals about keeping vendor customizations out of Buildroot source code tree:
* https://github.com/maximeh/buildroot/blob/master/docs/manual/customize-outside-br.txt
* `make BR2_EXTERNAL=$(CWD) ... ` will setup Buildroot external mode for vendor extension
* `make menuconfig` will show last menu section `External options -->`
* `package/` contains a set of vendor configuration options and software packages

(*) these methods are required to provide an easy update for the mainstream branch of BR
