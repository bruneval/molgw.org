# Running series of calculations with python

It is possible to automate **MOLGW** with a python package named `molgw`.

First install the package from the **MOLGW** source folder:
```sh
cd /path/to/molgw
pip install -e "utils/molgw/[plot]"
```
The `[plot]` option adds `matplotlib`, which is used in the notebooks below.

Then checkout the two jupyter notebooks:

```sh
jupyter notebook /path/to/molgw/docs/running_molgw_with_jupyter.ipynb
```

and

```sh
jupyter notebook /path/to/molgw/docs/gw100_benchmark.ipynb
```

More examples of python scripts are available in `/path/to/molgw/docs/example_python_scripts/`.
