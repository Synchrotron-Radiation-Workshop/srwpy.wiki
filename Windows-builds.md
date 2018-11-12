##  How to build the project on MS Windows

### Environment preparation:
- Free VM: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/
- Visual Studio: https://visualstudio.microsoft.com/downloads/
- MSBuild CLI: https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15
- Possible future solution: https://github.com/conda/conda-build/wiki/Windows-Compilers

### Compile SRWLIB:
- `cd C:\Users\IEUser\src\SRW\cpp\vc\`
- `> msbuild SRWLIB.vcxproj /maxcpucount:%NUMBER_OF_PROCESSORS% -property:Configuration="Release";Platform="x64"`