from [Stev's report](https://github.com/HajimeKawahara/exojax/pull/592#issuecomment-2753016323) for v2.0

```sh
conda create -n exo39 python=3.9 -y
pip install astroquery vaex-astro msgpack ndindex pybind11 vaex cython shapely pytest
conda install -c conda-forge hdf5 pytables geos
pip install numpyro[cuda]==0.13.2 -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html
pip install specutils --upgrade
```