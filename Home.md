Welcome to the UImGui wiki!

Thanks for using the project.

# How to update UImGui 

If you have any suggestion or feedback, please feel free to comment on [Issues](https://github.com/psydack/uimgui/issues)

## Setup

**Install [LuaJIT](https://luajit.org/download.html)**
* Mac you could use https://formulae.brew.sh/formula/luajit
* Windows you could use binary
* Linux (not tested)

**Install [Visual Studio](https://visualstudio.microsoft.com/pt-br/vs/mac/)**
* It's necessary only .NET Framework SDK.  If you already have VS Studio installed, [instsall .NET only](https://dotnet.microsoft.com/en-us/download)
* It could be done using only NET.Core, but I didn't tested. If you could run without VS Studio, please leave a comment

**You’ll need GCC (or other as clang)**
* https://gcc.gnu.org/install/binaries.html
* Mac you could use `brew install gcc`
* Windows you could use MinGW
  * Don’t forget to put `MinGW\bin` into your PATH

**Clone repos below recursively**
* https://github.com/psydack/ImGui.NET
* https://github.com/psydack/ImGui.NET-nativebuild 

## Updating

WIP

## Generating files and dlls

1. **Generate files**
* run `generate-all.[sh or bat]`

2. **Copy new definitions to ImGui.NET project**
* run `copy-jsons-to-generatecode-csharp.[sh or bat]`

3. **Generate the code from definitions to csharp**
* run `dotnet run` inside `ImGui.NET/src/CodeGenerator` or open the `.sln` into Visual Studio and run the project CodeGenerator.
  * something like: `Outputting generated code files to ...` must to appear

4. **Copy generated code to each project src**
* run `CopyGenCodeToSrc.[sh or bat]` 
