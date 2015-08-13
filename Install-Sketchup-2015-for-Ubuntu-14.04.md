~~~
mkdir -p $HOME/.wines

env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup winecfg 

# *** Select "Windows 7" Windows version***

env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup wine Download/SketchUpMake-en.exe 

env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup wine C:/Program\ Files/SketchUp/SketchUp\ 2015/SketchUp.exe \
  /DisableRubyAPI

# Use Ctrl+O shortcut to open file (menu will crash the program)

~~~