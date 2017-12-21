# hot keys
* command Palete: Ctrl + Shift + P
* show / hide sidebar: Ctrl + K, Ctrl + B
* change layout: Alt + Shift + 1; Alt + Shift + 2
* build python code with: Ctrl + B
* once in python interactive window: use Ctrl + ,,l to send line, block to console
* move among views: ctrl + 1, ctrl + 2, etc




# packages
* SideBarEnhancements
* gitgutter
* bracketHighlighter
* SublimeCodeIntel
* SublimeREPL
  1. build python system: https://www.youtube.com/watch?v=rIl0mmYSPIc&t=8s
  2. set hotkey: https://stackoverflow.com/questions/19181999/how-to-create-a-keyboard-shortcut-for-sublimerepl
  3. if eval does not work, look at this https://github.com/wuub/SublimeREPL/issues/271. Basically go to repl.py and modify is_alive function to return True.


## set up python env in sublime 3
* install sublime3Repl 
* modify C:\Users\ZichongW\AppData\Roaming\Sublime Text 3\Packages\SublimeREPL\config\Python\Main.sublime-menu if python executable is not found
* create file \\Sublime Text 3\Packages\User\py27Repl.sublime-build

`{
    "target": "run_existing_window_command", 
    "id": "repl_python",
    "file": "config/Python/Main.sublime-menu"
}
`

> {
    "target": "run_existing_window_command", 
    "id": "repl_python",
    "file": "config/Python/Main.sublime-menu"
}

* follow this post to set up cursor move: https://stackoverflow.com/questions/37321456/how-to-send-cursor-to-the-next-line-with-sublime-keymap
* send line use ctrl + enter







