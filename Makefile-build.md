# `Makefile` build

The build process is controlled by the standard `make` tool and build scripts in `Makefile`.

```sh
$ make [HW=qemu386] [APP=console] [dirs] [config] [build] [image] [qemu]
```

* `HW=...` redefines default `qemu386` to other supported hardware
* `APP=...` redefines default `console` to other use case application
* `dirs` creates `~/gz` directory for downloaded software packages (source code archives)
* `config` runs Buildroot and kernel configuration menus before the build, **exit with save to continue**
* `build`
* `image` generates boot images and run scripts in `/firmware/` directory
* `qemu` runs QEMU emulator with built system