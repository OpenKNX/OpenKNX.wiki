A KiCAD library with symbols and footprints used or made by OpenKNX.

# Installation

1. `git clone https://github.com/OpenKNX/OpenKNX-KiCad-Lib.git`
2. go to KiCAD - Preferences - Manage Symbol libraries
   * add a row with name "OpenKNX" and a path to the OpenKNX_Symbol.lib in the checked out repo
3. go to KiCAD - Preferences - Manage Footprint libraries
   * add a row with name "OpenKNX" and a path to the OpenKNX.pretty folder in the checked out repo
4. for 3D models go to KiCAD - Preferences - Configure Paths
   * add a row with Name OPENKNX_3D and a full path to the OpenKNX.pretty/3D folder in the checked out repo