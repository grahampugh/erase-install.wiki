Use the `--erase` parameter to initiate the erase and reinstall of the system volume.

If the `--erase` parameter is used alone, `erase-install.sh` will check for a cached installer in the working directory and in `/Applications`. If it finds one, it will use this installer for the erase-and-reinstall process described below. If it does not find one, it will download the latest compatible installer for the system on which the script is running. This is also compatible with the `--fetch-full-installer` and `--pkg` parameters described elsewhere.

The erase-and-reinstall process calls `startosinstall --eraseinstall` (`startosinstall` is a command-line tool included in the macOS installer app).

## Apple Silicon Mac

The `startosinstall` command requires user credentials to be supplied when run on an Apple Silicon Mac. When running this script on an Apple Silicon Mac, the user will be prompted to enter a username and password via `osascript` dialogs. The script checks that the user exists, is a "Volume Owner", and that the password is correct.

### --current-user

You can reduce the number of dialogs by adding the `--current-user` parameter to pre-select the logged-in user.

### --user

You can reduce the number of dialogs by adding the `--user` parameter to pre-select a user.

## Available drive space

macOS Big Sur requires 45 GB of spare drive space to perform an upgrade or erase-and-reinstall. If this space is not available, the user is informed via an `osascript` dialog and the script ends.

### --min-drive-space NN

This figure is lower on older versions of macOS. You can override the default minimum space required for `startosinstall` to run with the `--min-drive-space=NN` or `--min-drive-space NN` parameter, where `NN` is a value in GB. Example `--min-drive-space 30`.

## User dialog during download

If the system has the `jamfHelper` tool installed (`jamfHelper` is installed when enrolling into Jamf Pro), a notification message is displayed during the download process. Once the download is complete, the window is closed and the script moves on to the erase-and-reinstall process described below.

### --depnotify

If DEPNotify is installed, and the `--depnotify` parameter is used, a notification message is displayed using DEPNotify. 

## --confirm

If you wish for the user of the computer to confirm that they wish to erase the device before `startosinstall` is called, add the `--confirm` parameter. This will bring up a dialog either using `jamfHelper`, DEPNotify or a native `osascript` dialog asking the user to confirm that they wish to proceed. With `jamfHelper` and `osascript` dialogs, the default button is the "Cancel" button. With DEPNotify this is not possible as only one button can be displayed.

## User dialog during preparation for reinstallation

Once the erase-and-reinstall process is ready to begin, another dialog is launched. This is either a full-screen `jamfHelper` window or an `osascript` dialog if jamfHelper is not available. 

For Jamf users testing the script, you can add the `--no-fs` parameter to switch to a utility window instead of the full screen window. Or, you can use the `--no-jamfhelper` to switch to the `osascript` dialogs.

If the `--depnotify` parameter is used, and DEPNotify is installed on the client, a full-screen DEPNotify window is used.

## Additional options

There are various additional parameters that can customise the erase-and-reinstall workflow.

### Choosing a specific version of macOS to install

You can specify a specific OS, version or Build ID to download using the `--os`, `--version` or `--build` parameters. You can keep to the same OS as the current system using the `--sameos` parameter. You can keep to the same Build ID using the `--samebuild` parameter. See the section on downloading a specific version for more details of how these parameters work.

### Add packages to be installed after the reinstallation

You can place any signed packages in a folder named `extras` in the working directory. These packages will be installed on the system as part of the erase-and-reinstall process. **These packages must be signed.** 

The path to search for these packages can be overridden with the `--extras` argument:

    sudo /path/to/erase-install.sh --erase --extras /path/containing/extra/packages

### --check-power

If the `--check-power` option is used, the script will check if the computer is connected to AC power. If it isn't, it will wait for a default of 60 seconds for power to be added, and otherwise fail. 

The default time to wait can be altered by setting the `--power-wait-limit` option, e.g. `--power-wait-limit 180` for 3 minutes.

### --test-run

For testing out the script, you can add the `--test-run` parameter. This runs through the entire workflow up to but not including the `startosinstall` command. Instead, a `sleep 120` command is run.