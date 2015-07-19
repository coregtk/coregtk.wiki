# CoreGTK

The CoreGTK website can be found at: http://www.coregtk.org/

CoreGTK is an Objective-C language binding for the GTK+ widget toolkit. CoreGTK is free software, licensed under the GNU LGPL.

![](https://raw.github.com/coregtk/coregtk/a03ecd485316342a364b16ca7e05d1d6974830be/wiki/files/images/helloworld_windows.png) - ![](https://raw.github.com/coregtk/coregtk/a03ecd485316342a364b16ca7e05d1d6974830be/wiki/files/images/helloworld_mac.png) - ![](https://raw.github.com/coregtk/coregtk/a03ecd485316342a364b16ca7e05d1d6974830be/wiki/files/images/helloworld_linux.png)

Releases:
---------------------------
[All releases can be found on this page] (https://github.com/coregtk/coregtk/wiki/Releases)

Building & Installing CoreGTK:
---------------------------

CoreGTK is built on top of the GNUstep or Foundation libraries. You will need a compatible Objective-C compiler, runtime and foundation library. On Mac you should have all of the libraries you need once you install Xcode and X.org. On Windows you can download the libraries from [GNUstep directly](http://www.gnustep.org). On Debian/Ubuntu, this can be done using:

    apt-get install clang gnustep-core-devel

Depending on the version of CoreGTK you will also need to install either the gtk-2 or gtk-3 development headers. On Mac you can use [MacPorts](http://www.macports.org/). On Windows you can download them from the [GTK+ project directly](http://www.gtk.org/). On Debian/Ubuntu, this can be done using:

    apt-get install libgtk2.0-dev

or

    apt-get install libgtk-3-dev

The build will vary depending on platform.

On Linux run:

     make linux
    	
On Mac OSX run:

     make mac

On Windows run:

     make windows

Developers:
-----------

For developers wishing to "get started" with CoreGTK, they are encouraged to read the [Getting Started](https://github.com/coregtk/coregtk/wiki/Getting-Started) and [FAQ](https://github.com/coregtk/coregtk/wiki/FAQ) pages.

For developers wanting to help out with CoreGTK, please start by reading over the [Style Guide](https://github.com/coregtk/coregtk/wiki/Style-Guide).

Miscellaneous:
--------------

* Project News can be found [here](https://github.com/coregtk/coregtk/wiki/News).
* Please see [Thank You](https://github.com/coregtk/coregtk/wiki/Thank-You) for more.
* [Your donations are much appreciated!](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=YGP4LXR2XWJWA&lc=CA&item_name=CoreGTK&currency_code=CAD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted)