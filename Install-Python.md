This course requires Python3.  This page describes how to install Python 3 on your computer.

## Windows computers

If Python is not already installed on your Windows computer, then see the [downloads page](https://wiki.python.org/moin/BeginnersGuide/Download) of the Python Beginner's Guide.

## OS X and Linux computers

Later versions of Mac OS X and many distributions of Linux include Python pre-installed.
To check that Python is installed and ready for use, open a command line window, 
also call a _terminal window_, and enter the following command.

~~~
python --version
~~~

If you receive a message saying _command not found_, or something to that effect, then Python is not installed on your system.  See the [downloads page](https://wiki.python.org/moin/BeginnersGuide/Download) of the Python Beginner's Guide for installation instructions.

If the above command produces a version number, then that version of Python is installed on your system.
If the version number is less than 3, then run the following to see if version 3 is also installed.

~~~
python3 --version
~~~

If version 3 is not installed on your system, then you can install it to run alongside version 2.

## How to install Python3 in Mac OS X to exist alongside pre-installed Python 2

The command line tools from Xcode are needed.  If you do not have Xcode, then you should install it from the App Store.

After installing Xcode, run `xcode-select --install` in the terminal command line to install the command line tools.

You need to install Brew.  Enter `brew` at the command line to see if you have Brew already installed.  If the command isn't found, install it with the following command.

~~~
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
~~~

Now, you can run python3 with the following command.

~~~
python3
~~~

## Virtual Python3 environment

If you will work on a machine for which you do not have administrator privileges,
such as a lab machine on campus, you may need to setup Python3 to run in a virtual environment.
This will allow you to install Python modules without being an administrator.
It is also a good way for a group of developers to work together because it allows them
to work in a more uniform development environment.
See [[Working in a Python3 Virtual Environment]] for instructions on how to set this up.
