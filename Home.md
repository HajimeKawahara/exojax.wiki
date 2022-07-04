Welcome to the exojax wiki!

## Branches

- master: stable branch
- develop: default branch for developers. The recent document of the develop branch is [here](http://secondearths.sakura.ne.jp/exojax/develop/).

## Some info

- [Abbreviation and Terms](https://github.com/HajimeKawahara/exojax/wiki/Abbreviation-and-Terms)
- [On the inputs of LPF and MODIT](https://github.com/HajimeKawahara/exojax/wiki/input_lpf_modit)
- [exojax with double-precision](https://github.com/HajimeKawahara/exojax/wiki/Float-32-vs-Float-64)
- [Optimization with bounds](https://github.com/HajimeKawahara/exojax/wiki/Optimization-with-bounds)
<!---
- [Restarting NumPyro MCMC calculation](https://github.com/HajimeKawahara/exojax/wiki/Restarting-NumPyro-MCMC-calculation)
-->


## Comparisons and Validations
- [H minus opacity](https://github.com/HajimeKawahara/exojax/wiki/Comparison-of-H-minus-opacity)


## Code snippets using (not using) exojax
- [Conversion to/from the petitRadtrans form](https://github.com/HajimeKawahara/exojax/wiki/petitRadtrans)

## Known errors and how to solve them

### installation
- [Installation or updating JAX](https://github.com/HajimeKawahara/exojax/wiki/installing-or-updating-JAX)
- [Error about PyYAML when python setup.py install](https://github.com/HajimeKawahara/exojax/wiki/Error-about-yaml)
- [Installation on Windows w/ GPU availability](https://github.com/HajimeKawahara/exojax/wiki/Installation-on-Windows-w--GPU-availability)

### reading files
- [Error when reading a linelist](https://github.com/HajimeKawahara/exojax/wiki/Error-when-reading-a-line-list)
- [Error when reading a CIA file](https://github.com/HajimeKawahara/exojax/wiki/Error-when-reading-a-CIA-file)
### others
- [Error about vaex](https://github.com/HajimeKawahara/exojax/wiki/Error-about-vaex)
- [Error about cuDNN](https://github.com/HajimeKawahara/exojax/wiki/Error-about-DNN)
- [Error about NumPyro](https://github.com/HajimeKawahara/exojax/wiki/Error-about-NumPyro)

## Warnings

|  Warnings  |  refs  |
| :----      | ---- |
|It seems that the hdf5 file for the transition file was created using the old version of exojax<1.1. Remove .database/CO/12C-16O/Li2015/12C-16O__Li2015.trans.hdf5 and try again.|[#223](https://github.com/HajimeKawahara/exojax/pull/223). Remove hdf5 files in .database. |
|Warning: some of the line centers are outside of the wavenumber grid.| [#190](https://github.com/HajimeKawahara/exojax/issues/190)  |
|Warning!: hatnu is not np.float64 but ,... | [tutorial](http://secondearths.sakura.ne.jp/exojax/tutorials/opacity.html#important-note)  |
|Warning!: hatnu is not np.float64 but ,... | [tutorial](http://secondearths.sakura.ne.jp/exojax/tutorials/opacity.html#important-note)  |
|Warning: "extract" option is available only for .bz2 format. No "extract" applied | [#185](https://github.com/HajimeKawahara/exojax/pull/185) |
|Warning: negative cross section detected #=|autospec uses ``np.abs(xsm)`` for the negative cross section|
|Warning: Cannot load .broad. The default broadening parameters are used.|no .broad file found for ExoMol. See also [tutorial](http://secondearths.sakura.ne.jp/exojax/userguide/exomol.html#broadening-parameters)|
|Warning: Define molecid by yourself.|No molecid found in HITRAN/HITEMP. In this case, probably you did not use the file like `05_hit12.par`. In the case of `05_hit12.par`, `05` is molecid.|
|Warning: there exists negative or zero gamma. MODIT/DIT does not support this case.|[See #187](https://github.com/HajimeKawahara/exojax/pull/187#issuecomment-990615955)|
