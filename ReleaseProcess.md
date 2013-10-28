1. Check the version number, which is kept in several places
   1. /src/Pickles/VersionInfo.cs
   1. project.build
   1. Release.ps1
1. Open a powershell and run Release.ps1
1. Create a [release](https://github.com/picklesdoc/pickles/releases/) on GitHub with release notes, tagging it with 'vx.y.z' where x is the major version, y the minor version and z the revision number
1. Close the 'vx.y' milestone and create a new one
1. Upload the nuget packages to nuget gallery
1. Grab latest build artifact from teamcity.codebetter.com and upload it to the amazon S3 storage area. Remember to set the appropriate access permissions!
1. Update the picklesdoc website to point to the new version
1. Generate outputs with new version and add to website
1. Make an announcement on pickles-dev group.
1. Tweet using @PicklesDoc
