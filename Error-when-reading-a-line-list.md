This error occurs when you try to read the linelist

```sh

EOFError                                  Traceback (most recent call last)
~/anaconda3/lib/python3.8/site-packages/exojax-0.5.5-py3.8.egg/exojax/spec/exomolapi.py in read_states(statesf)
    123     try:
--> 124         dat = pd.read_csv(statesf,compression="bz2",sep="\s+",usecols=range(4),names=("i","E","g","J"))
    125     except:

```

## How to deal with

This looks a download or save error. Remove your database and try again. 
