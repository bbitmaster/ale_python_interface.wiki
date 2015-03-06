These installation instructions were tested on a ubuntu 14.04 machine, but they should work across most unix distributions provided you have the proper packages. You will need git, g++, python, numpy, and for one of the example programs that displays to the screen you will need pygame and SDL.

Installation of ale_python_interface requires the installation of the Arcade Learning Environment. This interface currently **only works with the version of the arcade learning environment available on their repository** It does not work with the current 0.4.4 release, as they seem to have made changes to their API.

To install ALE from their github repository, run the following:
    git clone https://github.com/mgbellemare/Arcade-Learning-Environment.git
    cd Arcade-Learning-Environment
    cp makefile.unix makefile
    make
