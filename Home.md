## Welcome to the TFStoGitConvert wiki!

Converting TFS to Git while preserving labels is fraught.

Using the tfs-git command line tool, you can clone a TFS repository into a Git repository with labels, but what you end up with is suboptimal at best if you want to use this new repository as the base for future Git development.

What I ended up doing to preserve both the TFS commit history and the labels in Git was to create two repositories:

1. A conversion of the entire TFS repository without labels (for commit history) [link](https://github.com/ChrisCarrAu/TFStoGitConvert/wiki/Converting-a-TFS-repository-to-Git-with-commit-history)
1. A second run into a separate repository with complete changesets for each TFS label. [link](https://github.com/ChrisCarrAu/TFStoGitConvert/wiki/Saving-labelled-changesets-from-TFS-into-a-new-Git-repository)

The first repository keeps all of the commit history (because in this instance, the source TFS repository was being decommissioned)

The second repository was to be used as a base for future development.