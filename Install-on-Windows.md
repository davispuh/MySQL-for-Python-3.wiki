## Requirements
* [Python 3](http://www.python.org/download/)
* [MySQL Connector/C](http://dev.mysql.com/downloads/connector/c/), it must be 32-bit, because there's no 64-bit Python for Windows.
* [Visual Studio for Windows Desktop](http://www.visualstudio.com/downloads/download-visual-studio-vs) (it can be free Express version) or Windows SDK for Windows 7 (or any other compiler, ie. MinGW, but that isn't covered here)
* [MySQL for Python 3](https://github.com/davispuh/MySQL-for-Python-3/downloads)


## Step by step
1. Install [Python 3](http://www.python.org/download/)
2. Optionally add python to PATH or if you've multiple versions you can set it temporarily for that command-line. Also alternatively you can write full path.
3. Check if `python` works (Note. `python` (`python.exe`) refers to Python 3)
4. Install [MySQL Connector/C](http://dev.mysql.com/downloads/connector/c/).
5. Install [Visual Studio for Windows Desktop](http://www.visualstudio.com/downloads/download-visual-studio-vs)
6. Download and extract [MySQL for Python 3](https://github.com/davispuh/MySQL-for-Python-3/releases)
7. Open [Developer Command Prompt](http://msdn.microsoft.com/en-us/library/bb384838.aspx)
11. If you haven't put python in PATH you can temporary set it with `set PATH=location\to\python\;%PATH%` (or you can edit `win_build.cmd` with full path to python)
12. Now finally install it by launching `win_build` in opened command-line.
13. You can test if it was successfully installed by opening python and typing `import MySQLdb` (it shouldn't say anything if import was successful)


### Basic check
1. start MySQL server (if it's not running)
2. create `test.py` with contents from [Usage example](Usage example)
3. edit settings (root password, etc) accordingly
4. try it with `python test.py`

