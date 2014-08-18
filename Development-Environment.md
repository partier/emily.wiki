For those of you not super python savvy, here's how to get a dev environment up and running generically in windows:

* Acquire [Python 2.7.8](https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi)

Be sure to select "Install for all users" in the python installer, or it can trip up the path environments

* Install pip

To do this, you're going to need the [get-pip.py](https://bootstrap.pypa.io/get-pip.py) script. Execute the script with Python. By default:

        C:\Python27\python get-pip.py

* Install virtualenv

        C:\Python27\Scripts\pip install virtualenv

* Setup a virtual environment for the workspace

To keep your system install clean, create a Python environment exclusive to the workspace. By default:

        C:\Python27\Scripts\virtualenv C:\emily\env

* Activate the virtual environment

We need to activate the virtual environment, so we no longer have to worry about pathing for Python commands. From here on out, we'll be able to reference the virtual environment without pathing, and not worry about messing up the global install.

        C:\emily\env\Scripts\activate.bat

* Install library dependencies

Pip has the ability to automatically roll forward to the project dependencies listed in a text file. By convention, we use *requirements.txt* if available.

        pip install -r requirements.txt

Now onto text editing

* Acquire [Sublime Text 3](http://www.sublimetext.com/3)

* Install Package Control

Copy the Package Control installation code from [their site](https://sublime.wbond.net/installation). In Sublime, press *Ctrl + `* to access the Python console. Paste the installation code, press *Enter*. Press *Esc* to close the console.

* Install Anaconda

Anaconda is a one-step Python IDE plugin for Sublime. In Sublime press *Ctrl + Shift + P* to open the command window. Select *Package Control: Install Package*. Select *Anaconda*. Restart Sublime.

* Enable Anaconda

For Anaconda to work appropriately, it needs a reference to the version of Python to use. Edit *gatsby.sublime-workspace* to include:

        "settings" : 
        {
            "python_interpreter" : "C:\emily\env\Scripts\python.exe"
        }

The pathing here must be absolute, due to restrictions in the linter inside of Anaconda. Be sure to add it to the workspace file, NOT project, as it is not checked into source control. Restart Sublime once to be safe

* Don't use tabs

When editing in Sublime, be sure to use spaces for indenting instead of tabs. Tab size is controlled in the bottom right of the window next to the syntax type indicator. We're looking for Spaces: 4.