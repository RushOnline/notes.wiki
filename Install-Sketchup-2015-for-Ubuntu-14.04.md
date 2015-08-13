~~~
mkdir -p $HOME/.wines

env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup winecfg 

# *** Select "Windows 7" Windows version***

env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup wine Downloads/SketchUpMake-2015.exe 

#env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup wine C:/Program\ Files/SketchUp/SketchUp\ 2015/SketchUp.exe /DisableRubyAPI

/usr/bin/env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup wine C:/SketchUp2015/SketchUp.exe /DisableRubyAPI

# Use Ctrl+O shortcut to open file (menu will crash the program)

~~~