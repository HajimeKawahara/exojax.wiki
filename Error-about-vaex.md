
## loading plot...

Errors something like that
```sh
ERROR:MainThread:vaex:issue loading plot
...
ModuleNotFoundError: No module named 'vaex.viz'
```
even though vaex-viz is installed.

Try to reinstall vaex.

```sh
pip install -I vaex==4.4.0
```

Or install vaex components (vaex-viz, vaex-astro, etc.) first and then run
```sh
pip install vaex
```
rather than installing vaex and required vaex components simultaneously.

See [here](https://github.com/vaexio/vaex/issues/464).

## length??

```sh
  File "/home/kawahara/anaconda3/lib/python3.7/site-packages/vaex/hdf5/dataset.py", line 265, in _map_hdf5_array
    array = self._map_array(offset, dtype=dtype, length=len(data))
TypeError: _map_array() got an unexpected keyword argument 'length'
```

This solved the problem...

```sh
pip install -I vaex==4.5.0
```

