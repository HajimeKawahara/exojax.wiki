If you want to restart NumPyro MCMC calculation from the last state of the previous run (to run the code on a server with a job scheduler or for any other reason), you can do that by using ``mcmc._compile`` (see [here](https://github.com/pyro-ppl/numpyro/issues/1308)).

First, you need to save the last state of the initial MCMC run by
```python
rng_key = random.PRNGKey(0)
rng_key, rng_key_ = random.split(rng_key)
num_warmup, num_samples = 100, 200
kernel = NUTS(model_c,forward_mode_differentiation=True)
mcmc = MCMC(kernel, num_warmup=num_warmup, num_samples=num_samples)
mcmc.run(rng_key_, y1=nflux)

import pickle
with open("last_state.pickle", mode='wb') as f:
    pickle.dump(mcmc.last_state, f) # save the last state of this initial run
with open("samples.pickle", mode='wb') as f:
    pickle.dump(mcmc.get_samples(), f) # save the samples as well
```
(You can refer to the entire example code [here](http://secondearths.sakura.ne.jp/exojax/tutorials/MODITrv.html).)

Then, with the use of `mcmc._compile` before the run, you can restart the MCMC computation from the loaded state as follows.
```python
rng_key = random.PRNGKey(0)
rng_key, rng_key_ = random.split(rng_key)
num_warmup, num_samples = 100, 200
kernel = NUTS(model_c,forward_mode_differentiation=True)
mcmc = MCMC(kernel, num_warmup=num_warmup, num_samples=num_samples)
mcmc._compile(rng_key_, y1=nflux)

import pickle
with open("last_state.pickle", mode='rb') as f:
    last_state = pickle.load(f) # load the last state of the previous run
mcmc.post_warmup_state = last_state

mcmc.run(mcmc.post_warmup_state.rng_key, y1=nflux)
```