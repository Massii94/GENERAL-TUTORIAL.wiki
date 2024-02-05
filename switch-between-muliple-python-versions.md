1- install any python version you want (for example python3.8 and python3.9)
2- begin by adding the system's default version of Python to update-alternatives:

```
$ sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.8 1
$ sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 2
```
3- update-alternatives --list python3 should now list the alternative installations of python3 we've installed and added to update-alternatives:

```
$ update-alternatives --list python3
/usr/bin/python3.8
/usr/bin/python3.10
```
4- swapping Between Versions
Now we can swap between versions of Python! Run the following --config command to change the active version of Python you'd like to use:

```
$ update-alternatives --config python3
```
5- You should be hit with a prompt like the one below. This will list all the versions of Python your system recognizes. Select the version of Python you'd like to use by providing the "selection" number to the prompt:

```
There are 2 choices for the alternative python3 (providing /usr/bin/python3).

  Selection    Path                 Priority   Status
------------------------------------------------------------
  0            /usr/bin/python3.10   2         auto mode
* 1            /usr/bin/python3.10   2         manual mode
  2            /usr/bin/python3.8    1         manual mode

Press <enter> to keep the current choice[*], or type selection number:
```
6- Respond to the above prompt with the selection number representing the Python version you want to use.
reference: https://hackersandslackers.com/multiple-python-versions-ubuntu-20-04/