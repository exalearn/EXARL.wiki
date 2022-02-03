We are using Sphinx to generate documentation for the repo. There are both hand-written and auto-generated (from in-code docstrings) pages covering various aspects of EXARL including installation, running and the various modules. 

## File layout

On the development branch, there is a docs/ directory at the top level. Within that, the source directory contains a conf.py file, which should be left alone (for the most part).

## Hand-written documentation

The source/usage directory contains hand-written docs, and they are referenced in source/index.rst. If you choose to add another hand-written doc, place it in source/usage and edit index.rst so it appears in the appropriate place. For more on formatting your hand-written docs, see this link: https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html

## Generated documentation

We generate documentation from in-code docstrings, and this is handled automatically by Sphinx (either with AutoDoc or AutoAPI). In-code docstrings should be done in numpy style, see the code itself for examples (candlelib in general has lots of docstring examples). For more on the numpy style, see this link: https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_numpy.html

## Building documentation

In order to build the documentation, you will need to install Sphinx and some additional packages, which are listed in docs/requirements.txt. Currently that is just sphinx-rtd-theme and sphinx-autoapi. Once those are installed, 'make html' from the docs directory will generate html documentation which will be placed in docs/built/html. 




