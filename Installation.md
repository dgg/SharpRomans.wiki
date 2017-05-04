# From Nuget
![SharpRomans NuGet](img/SharpRomans.nuget.png)

...and you are good to go.

# From Source
SharpRomans is really easy to compile.

## With Visual Studio

1. Clone the repository
1. Open `SharpRomans.sln` in Visual Studio 2017
1. _Build solution_
1. Assemblies to reference are available from `{project_root}/src/SharpRomans/bin/{configuration}/netstandard1.3`

## With another netcore-supported platform
1. Clone the repository
1. Open a shell that contains `dotnet` in its path and go to '{project_root}'
1. Execute `dotnet restore`
1. Execute `dotnet build src/SharpRomans`
1. Assemblies to reference are available from `{project_root}/src/SharpRomans/bin/{configuration}/netstandard1.3`

But it is even easier to build (compile, run unit tests and generate reports):

## From Windows
1. Clone the repository
1. Open a __Powershell__ shell
1. Execute `{project_root}\build.ps1`
1. Assemblies, reports and packages are available from `{project_root}/release`

## From a non-Powershell netcore-supported platform

You are left to use _dotnet_ commands to run tests and pack the artifacts.

1. Clone the repository
1. Open a shell that contains `dotnet` in its path and go to '{project_root}'
```sh
{project_root} $ dotnet restore -r netcoreapp1.1
{project_root} $ cd ./src/SharpRomanTests/
{project_root}/src/SharpRomanTests/ $ dotnet xunit -framework netcoreapp1.1
... tests run ...
{project_root}/src/SharpRomanTests/ $ cd ../..
{project_root} $ dotnet pack src/SharpRomans
```

* Assemblies are in `{project_root}/src/SharpRomans/bin/{configuration}/netstandard1.3`
* NuGet package in `{project_root}/src/SharpRomans/bin/{configuration}/`