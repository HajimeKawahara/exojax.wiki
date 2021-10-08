
## loading plot...

Errors something like that
```sh
ERROR:MainThread:vaex:issue loading plot
```

Try to reinstall vaex.

```sh
pip install -I vaex==4.4.0
```

Or see [here](https://github.com/vaexio/vaex/issues/464).

## length??

```sh
  File "/home/kawahara/anaconda3/lib/python3.7/site-packages/vaex/hdf5/dataset.py", line 265, in _map_hdf5_array
    array = self._map_array(offset, dtype=dtype, length=len(data))
TypeError: _map_array() got an unexpected keyword argument 'length'
```
In this case, reinstall GPU version of JAX again

```sh
dolphin ~> pip install --upgrade "jax[cuda111]" -f https://storage.googleapis.com/jax-releases/jax_releases.html
```
