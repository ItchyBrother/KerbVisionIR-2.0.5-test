# KerbVisionIR 2.0.5

Based on FlyMaker's 2.0.4-fm.1 source (8a34582d949594306dd6aa176dccaa7121bddb40).
See CHANGELOG.md for the December 4, 2026 changes.

## Build on Windows

Use a KSP 1.12 installation with Toolbar Controller and Click Through Blocker
installed. Build with Visual Studio MSBuild and the .NET Framework 4.8 targeting
pack, or a .NET SDK with .NET Framework 4.8 reference assemblies. The project's
NuGet restore uses KSPBuildTools and Krafs.Publicizer.

From the extracted source root in PowerShell, set the path to your local KSP
installation and build:

```powershell
$kspRoot = 'C:\Games\Kerbal Space Program'
dotnet msbuild .\Source\TUFX.csproj /restore /t:Build /p:Configuration=Release "/p:KSPRoot=$kspRoot" "/p:RepoRootPath=$($PWD.Path)"
```

With Visual Studio MSBuild, substitute `MSBuild.exe` for `dotnet msbuild`.
The project stages KerbVisionIR.dll in GameData/KerbVisionIR/Plugins under
the source root. GameData/KerbVisionIR contains the mod's runtime assets.
