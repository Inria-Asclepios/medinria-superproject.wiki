# On macOS:

Download Xcode on the AppStore.
In the meantime download CMake.

Create a ssh key: https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

And add it to your Github account.

Install Homebrew using this website: https://brew.sh

Then in the Terminal: ```brew install boost```

## To install Qt 4.8.7
Download the tar.gz package from here: https://download.qt.io/official_releases/qt/4.8/4.8.7/

Then follow this: http://doc.qt.io/qt-4.8/install-mac.html

#### Notes:
- if you use macOS Sierra, run ```./configure -no-phonon```: https://github.com/jcfr/qt-easy-build/issues/27
- Apply this patch for El Capitan and more recent macOS versions: https://github.com/Homebrew/formula-patches/blob/master/qt/el-capitan.patch
- if  after ```./configure```, you encounter 
> -bash: ./configure: /bin/sh^M: bad interpreter: No such file or directory

   open *configure* with vi, then press Esc and type ```:set fileformat=unix```, save with ```:x!```.
- After creating *.profile* in your home directory, restart your computer
- Check that qt is well installed: ```qmake --version```