## How to use double-precision 

For instance, add

```python
from jax.config import config                                                  
config.update("jax_enable_x64", True)
```

See [here](https://jax.readthedocs.io/en/latest/notebooks/Common_Gotchas_in_JAX.html#double-64bit-precision) for more detail.

## Comparison between F32 and F64

### erfcx

![F32_erfcx](https://user-images.githubusercontent.com/15956904/130557682-29cfb6c8-4d98-46cb-b477-dcdb1c2da36e.png)
![F64_erfcx](https://user-images.githubusercontent.com/15956904/130557701-a79ae25f-0ad0-48b9-a1b9-981c3c5d3f45.png)

