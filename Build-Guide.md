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