# Installation of jaxlib

See the original JAX page. 
https://github.com/google/jax#installation

from source, see https://jax.readthedocs.io/en/latest/developer.html#building-from-source


# just a memo 
## jaxlib update

I needed to update jaxlib because I want to use `jax.experimental.sparse` (Feb 20th,2022). This worked. 

```sh
pip install --upgrade "jaxlib" -f https://storage.googleapis.com/jax-release/jax_releases.html
```

yielding

```sh
Installing collected packages: jaxlib
  Attempting uninstall: jaxlib
    Found existing installation: jaxlib 0.1.64+cuda112
    Uninstalling jaxlib-0.1.64+cuda112:
    Successfully uninstalled jaxlib-0.1.64+cuda112
Successfully installed jaxlib-0.3.0
```

Then,

```sh
manbou ~/jax(main)>python
Python 3.8.5 (default, Sep  4 2020, 07:30:14)
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from jax.experimental.sparse import coo
```
It worked.