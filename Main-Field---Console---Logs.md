## Users
PANDORÆ has a sort of command-line interface. This means that while you can perform routine operations by clicking buttons, some actions can only be performed by writing commands. Three elements come into play:
* **Main field:** if you type the `TAB` key while on the start page, it will select the main field. Type any command and hit enter to validate.
* **Console:** if you click the `<>` icon on the start page or within a `TYPE`, it will display the console. The console has the field, which behaves in the same way as the Main field. It also keeps a log of everything you've done since the start page has been opened or refreshed.
* **Logs:** Everything displayed in the console is kept in memory and then written on a text file when you quit PANDORÆ. You can find those logs in your User Data/logs folder. 

Here is a short list of commands:
* `toggle console:` toggles the console.
* `toggle menu:` toggles the menu (same as the `1` key shortcut). 
* `menu select type`: toggles the menu and the `TYPE` tab (same as the `3` key shortcut). 
* `menu select ext`: toggles the menu and the `EXT` tab. (same as the `4` key shortcut). 
* `chronotype` / `geotype` / `anthropotype` / `gazouillotype`: toggles the menu, the `TYPE` tab, and the designated tab.
* `reload`: refresh current session. 
* `unlock menu`: unlock menu if you're starting a fresh PANDORÆ install. 
* `start tutorial`: go back to tutorial.

* `zoom` / `unzoom`: zoom or unzoom if the current theme allows zooming.

## Developers
The console isn't, and doesn't aim to emulate, a browser console. It does log some of the most useful errors encountered by Node and/or the Window process, or a Worker process. However, it cannot be relied on for development purposes: it is designed as a means to track the different actions performed by the user leading to a specific result, not as an actual debugging tool. You can open the chromium console with the command "chromium console".

The console commands are a simple JS switch function which either triggers functions or send orders and arguments to the Main process for dispatch. 
