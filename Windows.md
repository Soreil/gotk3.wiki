#Windows build instruction

To install _gotk3_ on Windows you will need:  
- _MSYS2_ for _Mingw-x64_, _gtk3-devel_, _GNU Gettext_
- _libi18n.h_ from _GNU Gettext_ copied in to the Gotk3 folder and the include changed to a "" include instead of <>
- _Go_ 1.5
- Set the _PKG_CONFIG_PATH_ variable to the folder where _MSYS2_ installed libraries

## Building
After setting up the dependencies you can build gotk3 from the Mingw shell using the Windows Go install. Using the older 1.4 release provided by MSYS2 will fail to build, as will the development 1.6 build.

To build use the command
`go get github.com/gotk3/gotk3/gtk`
This command will also install the other gotk3 libraries: GDK, Cairo, Pango and Glib.