Welcome to the openmc wiki!

# Installing Parallel HDF5

So far I am just going with the current version of Intel MPI (2019.###) already installed on the system, so I have just module loaded that
```bash
module load intel/2019
```
Next we need to download the hdf5 source so we can compile with mpi support
```bash
wget https://support.hdfgroup.org/ftp/HDF5/releases/hdf5-1.10/hdf5-1.10.4/src/hdf5-1.10.4.tar.gz
```
Finally I followed the install instructions in the source code, `release_docs/INSTALL_parallel`
```bash
CC=/opt/intel/impi/2019.0.117/intel64/bin/mpicc ./configure --enable-parallel --enable-fortran --prefix=/path/to/install/dir
make
make check
make install
```
Builds and install successfully :thumbsup: :thumbsup:. But fails a couple of the tests :thumbsdown:.

# Install OpenMC

Clone repository
```
git clone https://github.com/mit-crpg/openmc.git
cd openmc
git checkout master
```
Make sure modules are loaded
```
module load intel/2019
module load cmake/3.##.##
```
Export environment variables specifying mpi compilers and parallel hdf library
```
export FC=/opt/intel/impi/2019.0.117/intel64/bin/mpif90
export CC=/opt/intel/impi/2019.0.117/intel64/bin/mpicc
export HDF_ROOT=/install/dir/specified/above
```
Now to configure with cmake and build/install with make
```
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/path/to/install/dir -DHDF5_PREFER_PARALLEL=on ..
make
make install
```
Seems to work. There were some errors about the Python directories, but they haven't been installed yet.

## Testing OpenMC
Download test data
```
wget -O nndc_hdf5.tar.xz $(cat <openmc_root>/.travis.yml | grep anl.box | awk '{print $2}')
tar xJvf nndc_hdf5.tar.xz
export OPENMC_CROSS_SECTIONS=$(pwd)/nndc_hdf5/cross_sections.xml

git clone --branch=master git://github.com/smharper/windowed_multipole_library.git wmp_lib
tar xzvf wmp_lib/multipole_lib.tar.gz
export OPENMC_MULTIPOLE_LIBRARY=$(pwd)/multipole_lib
```