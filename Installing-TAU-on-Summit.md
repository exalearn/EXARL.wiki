Instructions on installing TAU on Summit. This is required because there may be a mismatch between the python libraries that the already built module will provide and the custom Conda environment that an user would like to use.
`1>> Load required modules `
 `2>> activate custom conda environment - now my python 3.6 points to the location in my <env> `
 `3>> Download latest TAU (tau.tgz, I used version tau-2.29.1) `
 `4>> In the tau root folder run the configure command with following options `
 `$ ./configure -bfd=download -pythoninc=<path to conda env/include> -pythonlib=<path to conda env/lib> -python -mpi `
 `$ make install`

Run Python application via TAU
`1>> Load required modules`
 `2>> activate custom conda environment - now my python 3.6 points to the location in my <env>`
 `3>> provide path to tau/bin folder`
 `export PATH=/<path to tau root folder>/ibm64linux/bin:$PATH`
 `4>> run application`
 `$ jsrun <jsrun arguments> tau_python -tau-python-interpreter=python3.6 -T python,MPI <application.py>`
