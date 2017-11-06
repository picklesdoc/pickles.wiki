# Release Process

We denote versions with x.y.z where x is the major version, y the minor version and z the revision number

1. Create a branch release-x.y.z
1. Update CHANGELOG.md to include the new release
	1. Release Number
	2. Date 
	3. New Feature(s) if any
	4. Bug(s) Fixed if any 
1. Check the version number in build.bat
1. Open a command line and run "build.bat". This will do the following:
	1. build the code
	2. run unit tests
	2. zip the runners
	3. create nuget and chocolatey packages 
	2. Unzip the files in the deploy folder by running "unzip x.y.z"
	3. Test the runners
		1. testRunnerCmd.cmd x.y.z
		2. testRunnerMsBuild.cmd x.y.z
		3. testRunnerPowerShell x.y.z
1. Run `DeployArtifacts.cmd x.y.z` - this will
   1. Run "DeployOutput.cmd x.y.z" - this will
      1. Generate outputs with new version (this is already done by the "test the runners" step)
      1. commit the changes to the repository
   1. Push the nuget packages to nuget gallery by running "DeployToNuget x.y.z"
   1. Upload the chocolatey packages to chocolatey by running "DeployToChocolatey x.y.z"
1. Push the release branch to GitHub
1. Merge to the develop branch
   1. Create a pull request from the release branch to the develop branch
   1. Wait for the continuous build to be green
   1. Merge the pull request
1. Merge to the master branch
   1. Pull the development branch to your local machine
   1. Pull the master branch to your local machine and check it out
   1. Merge development into master using `git merge develop --squash --strategy-option theirs`
   1. Commit the changes with a comment like "Version x.y.z"
   1. Push master to the remote and wait for the build to finish
1. Create a [release](https://github.com/picklesdoc/pickles/releases/) on GitHub
   1. called vx.y.z 
   1. with release notes
   1. tag it with 'vx.y.z' on branch master
   1. Upload file "$/deploy/pickles-RUNNER-x.y.z.zip" for each RUNNER to the release
1. Remove ready-to-be-released label from each issue/pr that is released, and add a "released in version [x.y.z](...)" comment.
1. Tweet using @PicklesDoc
 