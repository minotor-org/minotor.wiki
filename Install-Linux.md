This page is an how-to build Minotor from sources on GNU/Linux based system.

**Requirements**

To build Minotor from the source code you will need to install some tools:
  * Qt 4.8 (C++ framework used to code Minotor)
  * QtCreator (IDE to write code and compile)
  * Git (to fetch source code and get updates)

Under Debian-based OS:

`sudo apt-get install qt4-dev-tools libasound2-dev gcc build-essential libqt4-dev qtcreator`

**Build**

In the folder of your choice, clone our Git repository:

`git clone https://github.com/neomilium/minotor.git`

Now start Qt creator (Qt/Tools/QtCreator/bin) and open the minotor.pro file located in Minotor root directory. The first time, you have to configure the build options:
  * Press "Manage...". This button appears if you move you mouse next to "Desktop Qt 5.4.1 GCC...." 
  * at the "Qt Versions" tab, click "Add..." and select the program "/usr/bin/qmake-qt4"
  * at the "Compilers" tab, check if you have a GCC 32 or 64 bit depending on your system
  * at the "Kits" tab, press "Add" and fill in the next values: (Name:Qt4) (Compiler:GCC) (Qt version:QT 4.*.*) Not 5.*.*!!
  * press OK
  * select Qt4 instead of "Desktop Qt 5.4.1 GCC...."
  * press "Config Project"

Now, you should have everything to compile and run minotor. First compilation may take some time, then you can run Minotor very fast.

**Tip:**\\
If you don't explicitly tell QtCreator to use Qt 4.8.x, it might not do so by default and use version 5 instead, which will prevent a successful compilation of the project and throw an error like this:

`/home/mo/Downloads/minotor/Core/minoanimation.h:25: error: QGraphicsScene: No such file or directory`
  `#include <QGraphicsScene>`
                           ^
To fix this, (in QtCreator) go to //Tools -> Options -> Qt Versions// and have a look at the version(s) listet there. If there's no Qt 4.8, click add and point it to the qmake-qt4 binary on your system.\\
For ArchLinux this would be ''/usr/bin/qmake-qt4''\\
Apply Changes and go to the tab labeled "Kits" (//Tools -> Options -> Kits//).\\
Click on "Desktop (default)" and under "Qt version" select your newly added Qt4.8\\

