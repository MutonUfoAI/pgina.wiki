# Developer Notes

## Rolling a release

0. Make sure you are in the correct branch for the release you are rolling (e.g. master, v3.0, etc).
1. Update version information in:
    * `pGina/src/Core/Properties/SharedAssemblyInfo.cs`
    * `pGina/src/CredentialProvider/CredentialProvider.rc`
    * `pGina/src/Gina/Gina/Gina.rc`
    * `pGina/Installer/installer.iss`
2. Update CHANGELOG.md
3.  Run msbuild:
    * `msbuild /t:Clean pGinaBuild.msbuild.xml`
    * `msbuild pGinaBuild.msbuild.xml`
4.  Commit changes, and tag as "v3.x.y.z"
    * `git commit`
    * `git tag v3.x.y.z`
5.  Push changes and tag to github
    * `git push`
    * `git push origin v3.x.y.z`
6.  Run Inno and build installer
7.  Upload exe to downloads in github
8.  Update the web site download link.
9.  Email pgina-general and pgina-devel lists with template mail:

```
Hello! We are excited to announce a new revision of pGina has been made available today.  Highlights of this revision are:
 [ contents of changelog, abbreviated to highlights if necessary ]
Download information and a full description of changes are available on our site: http://www.pgina.org
 
Thanks,
The pGina Team
```