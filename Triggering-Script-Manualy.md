You can techincally run the script manually, but you need the unique identifier (OID) for the recording from your DVR.  You can either search your DVR's database directly or turn on debug logging in the script settings (so that the OID is logged).

##  Windows
```
"C:\Program Files\Python36\python.exe" "C:\CustomApps\trigger.kodiscan\execute.py" 12345
```
The path to the Python executable needs to match your Python installation, and the path to the script needs to match the path on your system to the script.

## All Non-Windows Platforms
```
python3 /config/scripts/trigger.kodiscan/execute.py 12345
```
The path to the script needs to match the path on your system to the script.  This example is from a Docker instance where  is script is placed in the NextPVR scripts directory.
