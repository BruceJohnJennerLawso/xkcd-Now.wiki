#xkcd-Now Build Guide#


##Linux##

xkcd-Now is primarily developed on linux, so installation is relatively easy. The required dependencies are g++ and SFML 2.1, which can be installed via your package manager. To install, simply clone the main repository anywhere you like on your system using

`git clone https://github.com/BruceJohnJennerLawso/xkcd-Now.git`

Then run the bash scripts located in the project folder,

`./compile`
`./link`

If all goes well, you should have a working executable named xkcd-Now located in the current directory. You can run the program with,

`./xkcd-Now`

and if You really like the program, you can make it executable anywhere by copying the executable and the Data folder to /usr/bin (will require root access to do this however).

##Windows##

The simplest way to use xkcd-Now on Windows is to check out the [Releases Page](https://github.com/BruceJohnJennerLawso/xkcd-Now/releases), which has a list of recent builds of the project for Windows.

If You absolutely must build from scratch, the process is a bit more complex. In order to build xkcd-Now from scratch on Windows, You will need a copy of Visual Studio 2010 and the SFML binaries found [here](http://www.sfml-dev.org/download.php). Start up MSVC++ 2010, follow the instructions for [setting up a SFML project in Visual Studio](http://www.sfml-dev.org/tutorials/2.2/start-vc.php), add the source file Now.cpp from the repo, and hit compile. If all goes well, make sure to copy the Data folder over to where Your executable was created, and try running the executable.

##OSX##

OSX is not officially supported yet, but to the best of my knowledge there should be few problems building the project with the linux setup instructions, so long as the dependencies are installed. If someone would be willing to test this for me I would be very grateful, as I do not have a copy of OSX available to develop on.

##Android/IOS##

With the Release of SFML 2.2, apparently it may now be possible to build SFML projects on Android and IOS, but I have no experience working with the NDK or anything else required to make that happen. Regardless, a widget version of the comic already seems to exist for Android, so there may not really be any point in making that happen. Stay tuned for any updates.