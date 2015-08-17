~~~bash
gsettings set org.gnome.settings-daemon.plugins.keyboard active false
~~~

~~~javascript

/usr/share/gnome-shell/js/ui/status/keyboard.js:433 function InputSourceIndicator._modifiersSwitcher()

+ window.log("here I'm");

Alt+F2, R

tail -f ~/.cache/upstart/gnome-session-GNOME.log

Press Alt_R (or what you've assigned to switch modifier key)

Gjs-Message: JS LOG: here I'm

~~~