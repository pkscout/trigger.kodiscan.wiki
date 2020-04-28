In order for Kodi to know what is a TV show versus a movie, you need to save those types of recordings in different folders. You make call the TV show directory whatever you like, but the script by default looks for a directory called `TVShows` (no spaces). The movies folder **must** be called `Movies`.

## NextPVR
In next PVR you can set your default directory to whatever path you decide to set for your TV Shows (assuming that you mostly record TV Shows).  Assuming you did that, you need to add a second recording directory for the Movies. Unforunately, there is no way to do that from the GUI provided, so you have to edit your NextPVR `config.xml` file. Once you've opened it, look for a line that says something like:
```
    <RecordingDirectory>/recordings/TVShows/</RecordingDirectory>
```
Under that line add:
```
    <ExtraRecordingDirectories>Movies~/recordings/Movies~</ExtraRecordingDirectories>
```

Save the file and restart NextPVR. You should now have a second recording source called `Movies`. When you select something to record, you can select the recording directory you want. `Default` will be the TV show directory, so if you record a movie, just make sure to select the `Movies` recording directory.