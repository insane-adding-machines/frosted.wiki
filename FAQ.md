## FAQ ##

### Building Frosted fails! ###
Most likely we added functionality to frosted that relies on new functionality in our toolchain. Check [Toolchain releases](https://github.com/insane-adding-machines/crosstool-ng/releases) and get the latest toolchain.

If you are working on a fresh clone of frosted, do remember to always first run:

    git submodule update --init --recursive