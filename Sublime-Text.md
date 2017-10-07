# hot keys
* command Palete: Ctrl + Shift + P
* show / hide sidebar: Ctrl + K, Ctrl + B
* change layout: Alt + Shift + 1; Alt + Shift + 2



# packages
* SideBarEnhancements
* gitgutter
* bracketHighlighter
* SublimeCodeIntel
* SublimeREPL
  1. build python system
  file: [python27.sublime-build]
{
    "cmd": ["C:\\Users\\iwga\\Anaconda2\\python.exe", "-u", "$file"],
    "file_regex": "^[ ]*File \"(...*?)\", line ([0-9]*)",
    "selector": "source.python"
}
  file: [python27repl.sublime-build]
{
    "target": "run_existing_window_command", 
    "id": "repl_python_run",
    "file": "config/Python/Main.sublime-menu"
}





