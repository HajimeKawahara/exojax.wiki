# How to use double-precision 

For instance, add

```python
from jax.config import config                                                  
config.update("jax_enable_x64", True)
```
But, when using F64, XLA is not available.

See [here](https://jax.readthedocs.io/en/latest/notebooks/Common_Gotchas_in_JAX.html#double-64bit-precision) for more detail.

# Comparison between F32 and F64

## erfcx

### F32
![F32_erfcx](https://user-images.githubusercontent.com/15956904/130557682-29cfb6c8-4d98-46cb-b477-dcdb1c2da36e.png)

### F64
![F64_erfcx](https://user-images.githubusercontent.com/15956904/130557701-a79ae25f-0ad0-48b9-a1b9-981c3c5d3f45.png)

## hjert

### F32
![F32_hjert](https://user-images.githubusercontent.com/15956904/130558186-07cc0a93-7d29-4b1e-95f0-a132209ac1ff.png)

### F64
![F64_hjert](https://user-images.githubusercontent.com/15956904/130558136-065c253f-df3a-4836-a651-d07d3c458bdb.png)

## trans2E3

### F32
![F32_hjert](https://user-images.githubusercontent.com/15956904/130559053-1fb9268e-68d5-4ff5-9f19-a78aa1448e61.png)

### F64
![F64_hjert](https://user-images.githubusercontent.com/15956904/130559065-d2845ddb-8e28-4d80-acf2-1236952f10af.png)


