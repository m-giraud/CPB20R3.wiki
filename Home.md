Welcome to the CPB20R3 wiki!
micromamba create -n cpbenv38 -c conda-forge python=3.8
micromamba activate cpbenv38

if os.path.exists("./src/external/pybind11"):
    subprocess.run(['rm', '-rf', 'src/external/pybind11'])#delete folder
subprocess.run(['git', 'rm', '-r','--cached', 'src/external/pybind11'])#take out git cache for pybind11
subprocess.run(['git', 'submodule', 'add',  '--force', '-b', 'v3.0', 'https://github.com/pybind/pybind11.git', './src/external/pybind11'])
subprocess.run(['cmake', '.']) 
subprocess.run(['make'])  
os.chdir("..")

sed -i '1i#include <cstdint>' /home/rbtl2404/dumuxOld/CPB20R3/dune-pybindxi/dune/pybindxi/attr.h