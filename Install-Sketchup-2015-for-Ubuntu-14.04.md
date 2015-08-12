~~~
env WINEARCH=win32 WINEPREFIX=$HOME/.wines/sketchup winecfg 

# *** Select "Windows 7" Windows version***

wine Download/SketchUpMake-en.exe 

wine C:/Program\ Files/SketchUp/SketchUp\ 2015/SketchUp.exe \
  /DisableRubyAPI

# Use Ctrl+O shortcut to open file (menu will crash the program)

~~~