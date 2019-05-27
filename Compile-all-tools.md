
# Compiling everything

To help with compilation, this project includes an helping script with several functions that can help you compile all software needed to run a simple T-REX model (for AUVs). To compile everything use the following:

```bash
git clone https://github.com/zepinto/delib-planning
cd europa_tools
source trex_utils.bash
build_all
```

After the previous you will have the *europa_tools* folder with **neptus**, **dune**, **trex** and **europa** subfolders. To start T-REX, use the command ```start_trex```. To start DUNE, use the command ```start_dune``` and, to start Neptus, use ```start_neptus```.

