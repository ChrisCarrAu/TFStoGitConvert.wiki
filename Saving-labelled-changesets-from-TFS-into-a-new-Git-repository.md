The [batch file](https://github.com/ChrisCarrAu/TFStoGitConvert/blob/master/convert.bat) under source control expects a folder named "working" under the current folder with a Git repository inside it.

It expects three parameters:
* %1 = subfolder under the main folder in TFS
* %2 = TFS label to retrieve
* %3 = Git Tag to apply to the code retrieved from TFS by label

You will also need to provide a .gitignore file to use that must be in the same folder as your batch file. You can download this from several places on the net.

The process that the batch file follows is:

## Extracting files from TFS
* Check that the working folder exists, and that it contains a git repository (or stop processing)
* Change folder to working
* Clear the working folder (but leaving the .git folder) - you will need to customise this bit.
* Connect to TFS - creating a local workspace named MyWorkspace
* Map the workspace to the current folder
* Get source from TFS by label
* Delete the local workspace we created above (MyWorkspace) - note that it executed a workspaces command first - this prevents the /delete command from random failures.

## Importing source into Git
* Create the readme.cmd file
* Copy .gitignore into the working folder
* Committing the source to your local Git repository, commit it and tag it with the new tag
