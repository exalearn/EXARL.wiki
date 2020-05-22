# Enforcing python pep8 code style 

In order to produce consistent code, we are going to start enforcing most of the pep8 style conventions: [pep8 style conventions](https://www.python.org/dev/peps/pep-0008/). 

The easiest way to do this is to install [autopep8](https://github.com/hhatto/autopep8) via conda:

`conda install -c conda-forge autopep8`. 

For consistency you should install the following config file in `~/.config/pep8`:

>
    [pycodestyle]
    ignore = E221, E402
    statistics = True
    max-line-length = 99


