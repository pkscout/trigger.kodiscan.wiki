## Python
trigger.kodiscan uses Python3. Most Linux installs at this point should have Python3 installed by default, but if not, you should be able to install it using your package manager. For OSX you will need to install homebrew and then use it to install Python3. For Windows, Python3 downloads are available at https://www.python.org/downloads/windows/.

### Other Modules
There are a few other modules that are required for the script to work properly.
```
pip3 install requests
pip3 install xmltodict
```

To use a faster scan complete check, you need to add the websocket-client module to your python install.
```
pip3 install websocket-client
```

To use the automatic thumbnail generation, you need to add the opencv-python module to your python install.  After install the script will generate thumbs automatically unless you turn it off in the settings.
```
pip3 install opencv-python
```

### Special Note for Docker Users
If you are using NextPVR in Docker, you might consider installing [my Docker image](https://hub.docker.com/r/pkscout1/nextpvr-python3) for NextPVR that adds Python3 and the needed Python 3 modules.

## trigger.kodiscan Software
Download the most current zip folder from the [Releases page](https://github.com/pkscout/trigger.kodiscan/releases). You may unzip it where ever you like.