# Building Stormcloud

At a high-level, building a new release of the Stormcloud client code involves several steps. For the Stormcloud Client, most of these steps are automated by the new build script, but understanding each step in the process is important. For the Stormcloud Installer, we do not have much of this automation in place yet. This page explains some of the motivation and reasoning behind the steps in the build process.

## Step 1: Compile Python code -> EXE (PyInstaller)
[More information here](https://github.com/runt1me/stormcloud/wiki/Compiling-Python-Code-(Pyinstaller))

We deliver Windows executables to our clients, but our client is still currently written in python. The tried-and-true way to convert Python source into an executable is with PyInstaller. PyInstaller effectively bundles a python interpreter, our python source, and all of our dependent python packages into a single file. On our client's devices, the footprint will be two processes, one python "bootloader" process and one child process which runs the actual Stormcloud code. 

There are pros and cons to doing things this way. The primary pro is that we get to maintain python code which enables rapid development speed and offers many clean APIs to do things on Windows without needing to get into the weeds. The primary cons are that PyInstaller executables are quite large (roughly 17MB for the Stormcloud client and 44MB for the installer), probably less performant, and that some low-budget antivirus products flag PyInstaller generated files as malicious due to the fact that actual malware authors sometimes use PyInstaller. 

Somewhere along the way in our development process, we discovered that recompiling PyInstaller from source, rather than using off-the-shelf PyInstaller from pip, introduces some entropy into the executable that gets produced, and, as a result, causes our executables to be less likely to be falsely flagged as malicious. The build machines that we currently work on have PyInstaller binaries installed that we previously built from source. 

Commands can be found on the PyInstaller page linked above.

## Step 2: Sign the finished executables produced by PyInstaller
[More information here](https://github.com/runt1me/stormcloud/wiki/Code-Signing)

We have an extended validation (EV) code-signing cert with SSL.com. This is used to verify the integrity of the executable files that we deliver to our customers. It's also required so that Windows does not pop a big, scary blue box up to the customer telling them that the code that they are about to run is not signed.

Previously we used SSL.com's cloud signing features, but they charged a lot of money to use that. Now, we have a YubiKey (physical access token) which has our private key which we use to sign executables. The Windows `signtool.exe` utility is used to sign the PyInstaller-produced files.

Commands can be found on the Code Signing page linked above.

## Step 3: Pushing signed executables to production servers

After the executables are signed, transfer them to the appropriate directory on the appropriate machine (currently `/var/www/stormcloud/sc-dist` on `www2`, but may change in the future). Currently, we are just doing this via SCP.