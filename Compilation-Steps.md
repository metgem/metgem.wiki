# Install [miniconda](https://docs.conda.io/en/latest/miniconda.html)
Linux:
```bash
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O $HOME/miniconda.sh;
bash $HOME/miniconda.sh -b -p $HOME/miniconda;
export PATH="$HOME/miniconda/bin:$PATH"
conda init bash
```

Mac OS X:
```bash
wget https://repo.continuum.io/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -O $HOME/miniconda.sh;
bash $HOME/miniconda.sh -b -p $HOME/miniconda;
```

Windows:
> Download and install [miniconda](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe)

# Install compiler
Ubuntu Linux:
```bash
sudo apt install build-essential mesa-common-dev
```

Mac OS X:
```bash
xcode-select --install
```

Windows:
> Download and install [Visual Studio 2015 Community](https://stackoverflow.com/questions/44290672/how-to-download-visual-studio-community-edition-2015-not-2017). Select "Common Tools for Visual C++ 2015" and "Tools (1.4.1) and Windows 10 SDK (10.0.14393)".

# Install git (Linux or Windows)
Ubuntu Linux:
```bash
sudo apt install git
```

Windows:
> Download and install [Git for Windows](https://gitforwindows.org/)

# Clone repositories
metgem:
```bash
git clone https://github.com/metgem/metgem.git
```

libmetgem:
```bash
git clone https://github.com/metgem/libmetgem.git
```

PyQtNetworkView:
```bash
git clone https://github.com/metgem/PyQtNetworkView.git
```

forceatlas2:
```bash
git clone https://github.com/metgem/forceatlas2.git
```

# Install conda build
```bash
conda install conda-build conda-verify
```

# Install numpy, cython and pyqt in base environment
```bash
conda install cython numpy pyqt
```

# Compile libmetgem
```bash
conda build libmetgem/recipes --python=3.7
```

# Compile PyQtNetworkView
```bash
conda build PyQtNetworkView/recipes --python=3.7 -c conda-forge
```

# Compile forceatlas2
```bash
conda build forceatlas2/recipes --python=3.7
```

# Create metgem environment
```bash
cd metgem
conda env create -f environment.yml
```

# Activate metgem environment
```bash
conda activate metgem
```

# Install pywin32 (Windows)
```bash
conda install pywin32
```

# Install py2cytoscape
Linux or Mac OS X:
```bash
conda install py2cytoscape -c conda-forge
```

Windows:
```bash
pip install py2cytoscape
```

# Install libmetgem
```bash
conda install libmetgem --use-local
```

# Install PyQtNetworkView
```bash
conda install pyqtnetworkview --use-local -c conda-forge
```

# Install ForceAtlas2
```bash
conda install forceatlas2 --use-local
```

# Install igraph
Linux or Mac OS X:
```bash
conda install -c conda-forge python-igraph
```

Windows:
```bash
conda install -c vtraag python-igraph
```

# Install Invoke
```bash
conda install invoke
```

# Compile resources
```bash
cd packaging
inv rc
cd ..
```

# Run metgem
```bash
python gui.py
```

# Packaging
## Install dependencies
PyInstaller:
```bash
pip install pyinstaller
```
dmgbuild (Mac OS X):
```bash
pip install dmgbuild
```
## Run build
```bash
cd packaging
inv build
```