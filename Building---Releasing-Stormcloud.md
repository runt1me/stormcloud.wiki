# Building Stormcloud

At a high-level, building a new release of the Stormcloud client code involves several steps. Most of these steps are automated by the new build script, but understanding each step in the process is important. This page explains some of the motivation and reasoning behind the steps in the build process.

## Step 1: Compile Python code -> EXE (PyInstaller)
This is an overview, please see [this wiki page](https://github.com/runt1me/stormcloud/wiki/Compiling-Python-Code-(Pyinstaller)) for more information.

We deliver Windows executables to our clients, but our client is still currently written in python. The tried-and-true way to convert Python source into an executable is with PyInstaller. PyInstaller effectively bundles a python interpreter, our python source, and all of our dependent python packages into a single file. On our client's devices, the footprint will be two processes, one python "bootloader" process and one child process which runs the actual Stormcloud code. 

There are pros and cons to doing things this way. The primary pro is that we get to maintain python code which enables rapid development speed and offers many clean APIs to do things on Windows without needing to get into the weeds. The primary cons are that PyInstaller executables are quite large (roughly 17MB for the Stormcloud client and 44MB for the installer), probably less performant, and that some low-budget antivirus products flag PyInstaller generated files as malicious due to the fact that actual malware authors sometimes use PyInstaller. 

Somewhere along the way in our development process, we discovered that recompiling PyInstaller from source, rather than using off-the-shelf PyInstaller from pip, introduces some entropy into the executable that gets produced, and, as a result, causes our executables to be less likely to be falsely flagged as malicious. The build machines that we currently work on have PyInstaller binaries installed that we previously built from source. 

## Step 2: Code-signing for finished executables

## Step 3: Pushing code to production servers