Windows is the original development platform and is the one documented here. If you are developing on another platform, please use these instructions as a starting point and share with us the particular steps needed on your platform.


# Install software to access GitHub
There are several options available, some with command-line access and others with Explorer shell integration or stand-alone GUIs. The PyCharm development environment, which we recommend, can access git if it is installed from:
https://git-scm.com/downloads

# Install PyCharm Community IDE
https://www.jetbrains.com/pycharm/ This is the recommended development environment, but you can use your favorite Python development environment.

# Install QGIS
1. Visit https://www.qgis.org/en/site/forusers/download.html and under "For Advanced Users" get the OSGeo4W Network Installer (64 bit)
2. Run the installer and choose "Advanced Install" then "Install from Internet"
3. Root Directory: C:\OSGeo4W64 (adjust instructions below if not) and "Install For All Users". Allow it to "Create icon on Desktop" and "Add icon to Start Menu"
4. Local Package Directory: C:\OSGeo4W64\Temp Start menu name: the default is fine.
5. Select Your Internet Connection: probably "Direct Connection" or consult your local computer support.
6. Choose a Download Site: select the http://download.osgeo.org. 
7. Select Packages: (Note: for some packages there is a -dev version also available that you do not want.) In command line utilities, select: python-core, python-tools. python-tcltk, setup, shell. In desktop, select qgis-ltr-full. 
In libs, choose gdal-filegdb, python-devel and setuptools.
8. The next step will warn that additional packages need to be installed. Make sure "Install these packages" is selected, press Next, agree to several licenses, then wait a while for all the parts to be downloaded and installed. Make sure that your computer does not enter sleep mode during the download process.
9. NumPy and SciPy are not correctly installed by the default pip commands, so they need special steps: Download NumPy as a package from: http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy get the latest numpy+mkl that has cp27 and win_amd64 in the file name, for example: numpy-1.11.1+mkl-cp27-cp27m-win_amd64.whl
10. Download SciPy as a package from: http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy get the latest scipy that has cp27 and win_amd64 in the file name, for example: scipy-0.18.0-cp27-cp27m-win_amd64.whl
11. Download Pandas as a package from: http://www.lfd.uci.edu/~gohlke/pythonlibs/#pandas get the latest that has cp27 and win_amd64 in the file name, for example: pandas-0.19.0-cp27-cp27m-win_amd64.whl
12. To install pip, securely download [get-pip.py](https://bootstrap.pypa.io/get-pip.py).
Inspect get-pip.py for any malevolence and save it to C:\OSGeo4W64\bin

13. Open an OSGeo4W Shell using the icon the installer created on the desktop. Ignore insecure platform warnings and issue the following commands:
* pushd c:\osgeo4w64\bin
* python -m pip uninstall pip
* python get-pip.py
* python -m pip install --upgrade pip
* pip install qtconsole
* pip install enum34
* pip install matplotlib --upgrade
* It is fine if the following two uninstall commands fail:
* pip uninstall numpy
* pip uninstall scipy
* pip install numpy- filename downloaded above.whl
* pip install scipy- filename downloaded above.whl 
* pip install pandas- filename downloaded above.whl

14. In Control Panel/System/Advanced/Environment Variables/User, set some variables: (Note: PATH will likely already have a value. You can keep this value by putting the new value first, then a semicolon, then the existing value. Remove any existing parts of the path that reference Anaconda or Python.)

* OSGEO4W_ROOT=C:\OSGeo4W64 
* QGIS=C:\OSGeo4W64\apps\qgis
* QGIS_PREFIX_PATH=C:\OSGeo4W64\apps\qgis
* PATH=C:\OSGeo4W64\bin;C:\OSGeo4W64\apps\qgis\bin
* PYTHONHOME=C:\OSGeo4W64\apps\Python27
* PYTHONPATH=C:\OSGeo4W64\apps\qgis\python



