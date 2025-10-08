# The new ADC Linux tarball

Mealman1551 is introducing the installable ADC package for Linux, invokable via the terminal without running the executable by hand.

## Structure of the tarball

adc
├── ./adc
├── ./_codecs_cn.so
├── ./_codecs_hk.so
├── ./_codecs_iso2022.so
├── ./_codecs_jp.so
├── ./_codecs_kr.so
├── ./_codecs_tw.so
├── ./_ctypes.so
├── ./install.sh
├── ./libBLT.2.5.so.8.6
├── ./libbrotlicommon.so.1
├── ./libbrotlidec.so.1
├── ./libbsd.so.0
├── ./libexpat.so.1
├── ./libffi.so.7
├── ./libfontconfig.so.1
├── ./libfreetype.so.6
├── ./libmd.so.0
├── ./libpng16.so.16
├── ./libtcl8.6.so
├── ./libtk8.6.so
├── ./libuuid.so.1
├── ./libX11.so.6
├── ./libXau.so.6
├── ./libxcb.so.1
├── ./libXdmcp.so.6
├── ./libXext.so.6
├── ./libXft.so.2
├── ./libXrender.so.1
├── ./libXss.so.1
├── ./_multibytecodec.so
├── ./remove.sh
├── ./termios.so
└── ./_tkinter.so

tl and tlc folders are also included but those have too many files to tree.

## (Un)Installing ADC on Linux

After extracting the tarball you can run `install.sh` to install to `/opt` and symlink to `/usr/local/bin/adc`.

You can run `remove.sh` to remove the `/opt` adc files and symlinks

## Running ADC

You can type
```bash
adc
```
to run ADC.

###### &copy; 2025 Mealman1551