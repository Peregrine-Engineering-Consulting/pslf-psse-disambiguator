# PSLF PSSE Disambiguator (PPD)
A utility program for running PSLF and PSSE easily on the same computer.
The purpose of the program is to allow left clicking to start a .sav file in
the windows file explorer to automatically determine which power flow simulation
program that the file should be opened in.

## Installation
1. Download the latest release from [here](https://github.com/Peregrine-Engineering-Consulting/pslf-psse-disambiguator/releases). Be sure to download the first zip file, and not either of the source files.
2. Extract the zip file.
3. Move the extracted folder to where you would like it to stay on your computer. This could be somewhere specific or it can just live in your downloads folder.
4. Open the folder and run pslf-psse-disambiguator.py. If windows smartscreen pops up and says that it's malware, click More Info and then Run Anyway. Follow the setup instructions.
5. After clicking "OK" the program will automatically set a file type association, and the program will run whenever you open a .sav file on your system.

You should only have to go into the folder and run pslf-psse-disambiguator.py once per install.
However, you can run the file again to modify your settings.

## Updating
1. Download and extract the release zip file.
2. Move or copy the extracted folder onto your old installation. Choose 'Yes' for any overwrite prompts.
3. Follow Installation steps 4 and 5.

## Installation problems or bug reports
If you have any problems installing PPD or you run into a bug while using it (characterized by an error window
popping up or some other crash), please contact me at charlie@peregrineengineering.com. If possible,
please include ppd.log in your bug report.

## Usage and features
PPD has 3 sections: A setup window, the disambiguator window, and an update check. 

### Setup
Use setup to select the correct location of pslf and psse. The setup window also contains
information that may make using PPD easier. The setup window will automatically check that
your enterred directories are valid, and all the setup information is saved to a configuration file.

### Disambiguator
The disambiguator window, for the most part, will never actually show up during normal use. It can
be forced to show by pressing the control key when the loading popup appears, or by checking the 'use prompt'
checkbox during setup. Note that it is **highly** recommended to leave the 'use prompt' checkbox unchecked, because
for the most part the disambiguator window is only for edge cases, malformed sav files, or other program types.
Whether or not the actual window is shown, under the hood 3 checks are run to determine
the type of the selected .sav file.

First, the program keeps a history lookup table, and checks that to see if
the selected .sav file has been opened previously. Second, the program checks the leading bytes of the .sav file.
PSLF and PSSE both save their loadflows with distinct leading bytes, so checking them this way is a simple and fast
method for checking. If both of the above fail and the installed PSLF and PSSE versions are both high enough to use
their python APIs, a third check is run where the programs are both run in the background, and whichever one successfully
opens the file is determined to be the correct program.

### Update checker
During every run, the program checks to see if this repository contains an update, and will show a window after the
program runs to allow the user to update. You can also snooze this reminder, and the snooze increment is as many
days as you want, but will be automatically capped at 14 days.


## Build Requirements
To build from source, you must have the pyinstaller, pywin32, psutil, pillow, and filelock modules installed.
Run `pyinstaller.exe pslf-psse-disambiguator.spec -y` to build. You can also run build.bat instead.
If the build succeeds the files will be in the dist directory.

## Release steps
1. Commit your changes. Use `build.bat` to build and test the changes locally before continuing with the release steps.
2. Determine the new version's number. Use `git tag` to see the list of past tagged versions. The version number should increase by one from the prior version's number. It should always be a v followed by a single number (no semantic versioning). Examples: `v5` or `v23` 
3. Bump the VERSION variable in consts.py, so that the update checker works. Commit the version change.
4. Tag the commit as a release. Use `git tag v[VERSION]`.
5. Push the commit and the tag to the remote repository. Use `git push origin main --tags`. Without `origin main`, the main branch will not be updated remotely.
6. Run `build.bat` to build the release. Don't skip this step! build.bat will clear the dist directory so that no runtime files are included in the release.
7. Zip the contents of the `dist/pslf-psse-disambiguator` directory to create the release package. The name of the zip file should be `pslf-psse-disambiguator-v[VERSION]`. It's best to use windows "Send to -> zip (Compressed Folder) on windows, since 7-zip's variable compression can cause the file to be unopenable with default windows unzipping utilities.
8. On Github, create a new release using the tag you just pushed. Upload the zip file created in the previous step as the release asset. Fill in the release notes as appropriate and publish the release.
