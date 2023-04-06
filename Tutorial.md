## Preparation of input files

Executing *xyz2eds.py* without any options returns the syntax:

```
Usage: xyz2eds.py [options] xyz file(s) or data dir(s)

Options:
  -h, --help       show this help
```

The following command should prepare a set of 2 input files, however, the script expects an input file template (in this case named *gamess.tmpl*).

```bash
> xyz2eds.py h2o-hoh.xyz h4o2.xyz
There's no gamess template. I'm punching one - please check
```

The template file looks as follows; one should edit it accordingly. Apart from standard GAMESS(US) keywords there's $EDS group in which the arrays of charges (MCH), multiplicities (MMUL) and the numbers of the last atoms in each monomer (MNR) are given.

```

