If you want to restart NumPyro MCMC calculation from the last state of the previous run (to run the code on a server or for any other reasons), you can do this by using ``mcmc._compile`` (see [here](https://github.com/pyro-ppl/numpyro/issues/1308)).

First, you need to save the last state of the initial MCMC run by
```
rng_key = random.PRNGKey(0)
rng_key, rng_key_ = random.split(rng_key)
num_warmup, num_samples = 100, 200
kernel = NUTS(model_c,forward_mode_differentiation=True,max_tree_depth=7) #Here I set max_tree_depth because I did not have time to wait.
mcmc = MCMC(kernel, num_warmup=num_warmup, num_samples=num_samples)
mcmc.run(rng_key_, y1=nflux)

import pickle
filename = "last_state.pickle"
with open(filename, mode='wb') as f:
    pickle.dump(mcmc.last_state, f)
```

Then, loading the last state of the previous line from the file you saved, you can restart the MCMC computation from the last state of the previous run as follows.
```
mcmc._compile(rng_key)

import pickle
filename = "last_state.pickle"
with open(filename, mode='rb') as f:
    last_state = pickle.load(f)
mcmc.post_warmup_state = last_state

mcmc.run(mcmc.post_warmup_state.rng_key, y1=nflux)
```