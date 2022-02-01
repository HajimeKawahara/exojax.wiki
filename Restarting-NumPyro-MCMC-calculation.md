If you want to restart NumPyro MCMC calculation to run the code on a server,

You first need to save the previous state of the MCMC run by
```python
mcmc = MCMC(kernel, num_warmup=num_warmup, num_samples=num_samples)
mcmc.run(rng_key_, y1=nflux)

import pickle
filename = "last_state.pickle"
with open(filename, mode='wb') as f:
    pickle.dump(mcmc.last_state, f)
```

Then, you can restart the MCMC computation from the last state of the previous run as follows.
```python
mcmc._compile(rng_key)

import pickle
filename = "last_state.pickle"
with open(filename, mode='rb') as f:
    last_state = pickle.load(f)
mcmc.post_warmup_state = last_state

mcmc.run(mcmc.post_warmup_state.rng_key, y1=nflux)
```
