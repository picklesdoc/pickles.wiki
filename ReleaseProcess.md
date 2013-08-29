1. Check the version number, which is kept in several places
   1. /src/Pickles/VersionInfo.cs
   1. project.build
1. Do a pull to get the latest code from the repository
1. Perform a 'git tag vx.y' where x.y is the major and minor version number
1. Push the tag to github 'git push --tags'
1. Create a release on GitHub with release notes
1. Build all local nuget packages with command 'NuGetPackAll' run in the root of the working folder
1. Upload the nuget packages to nuget gallery
1. Grab latest build artifact from teamcity.codebetter.com and upload it to the amazon S3 storage area. Remember to set the appropriate access permissions!
1. Update the picklesdoc website to point to the new version
1. Increase the version number (in all places) and push the changes to github
1. Make an announcement on pickles-dev group.
