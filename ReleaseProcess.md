1. Do a pull to get the latest code from the repository
2. Perform a `git tag vx.y` where x.y is the major and minor version number
3. Push the tag to github
4. Build local nuget package with command `build pack` run in the root of the working folder
5. Upload the nuget package to nuget gallery
6. Grab latest build artifact from teamcity.codebetter.com and upload it to the amazon S3 storage area.
7. Make an announcement on pickles-dev group.