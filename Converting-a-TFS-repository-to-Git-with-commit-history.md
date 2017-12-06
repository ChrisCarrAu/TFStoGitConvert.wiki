To convert a TFS repository to a new Git repository with the existing TFS commit history kept intact:
## Create a map of TFS users to user name & email address
Firstly, you will need to create a map of TFS users to Git users. The easiest way to create the list of TFS users (TFS 2010) is via MSSQL with the following statement:
```SQL
SELECT disambiguation 
FROM [Tfs_Configuration].[dbo].tbl_security_identity_cache AS ic 
	JOIN tbl_Identity AS i ON i.TeamFoundationId=ic.tf_id 
WHERE ic.is_group = 0
ORDER BY disambiguation
```
Use this to create your mapping file with one entry per line in the format 
[TFSUserName]=[Username] <[email address]>
for example:
```
MyRepositoryName\ChrisCarr=Chris Carr <chris@appthem.com>
```
Name this file AUTHORS
## Install and configure git-tfs
To set up git-tfs on your local machine, install
* git-tfs
* VS 2013 with Team Explorer (if required)

Open the Developer Command Prompt and append the git-tfs location to the path environment value
```
set path=%path%;[git-tfs install location]
```

If you have not configured Git with a username and email address, you will also need to do this now:
```
git config --global user.name "[User name]"
git config --global user.email "[Email address]"
```
Note: If you do not have your user.name and user.email set, it will perform the clone operation but will fail right at the end with an ambiguous error.

## Perform clone of TFS repository to Git
Close any VS which is open to close connection to TFS
Copy AUTHORS into the folder from which you will execute the following statement.
Execute:
```
git tfs clone --branches=all --authors=AUTHORS [http://TFS Repository] [Folder to clone] [local Git repository folder name]
```
