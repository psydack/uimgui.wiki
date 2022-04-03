Welcome to the UImGui wiki!

Thanks for using the project.

# How to update UImGui 

If you have any suggestion or feedback, please feel free to comment on [Issues](https://github.com/psydack/uimgui/issues)

**Install [LuaJIT](https://luajit.org/download.html)**
- Mac you could use https://formulae.brew.sh/formula/luajit
- Windows you could use binary
- Linux (not tested)

**You’ll need GCC (or other as clang)**
- https://gcc.gnu.org/install/binaries.html
- Mac you could use `brew install gcc`
- Windows you could use MinGW
    - Don’t forget to put `MinGW\bin` into your PATH

**Clone repos below recursively**
- https://github.com/psydack/ImGui.NET
- https://github.com/psydack/ImGui.NET-nativebuild 

**Generate files**
- `generate-all.[sh or bat]`

**Copy new definitions to ImGui.NET project**
- `copy-jsons-to-generatecode-csharp.[sh or bat]`

