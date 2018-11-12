##  How to build the project on MS Windows

### Prepare the environment:
- Free VM: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/
- Visual Studio: https://visualstudio.microsoft.com/downloads/
- MSBuild CLI: https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=15
- Miniconda: https://conda.io/miniconda.html
- (Possible future solution: https://github.com/conda/conda-build/wiki/Windows-Compilers)

### Conda env and the repo:
- download & install miniconda, and create a Python env: `conda create -p C:\py36 python=3.6 git -y`
- install the packaging dependencies: `pip install setuptools wheels twine` or `conda install ...`
- `git clone https://github.com/srwpy/srwpy`

### Compile SRWLIB:
- `> cd C:\Users\IEUser\src\srwpy\core\vc\`
- `> msbuild SRWLIB.vcxproj /maxcpucount:%NUMBER_OF_PROCESSORS% -property:Configuration="Release";Platform="x64"`

### Compile the extension for Python:
- `> python setup.py bdist_wheel`