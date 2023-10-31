Welcome to the JupyterHub wiki for the Epilepsy group! These pages explain the use of Jupyter notebooks hosted for the group, as well as some various information.

# Login

To login to your notebooks, use your username and password from the ``recherche-bouassi-1`` server (hereafter "the server").
Users and passwords are shared here for ease of use, so as soon as you have a user on the server, you can start using Jupyter notebooks.

# Files

Once logged in, you will see your home page, with you files to the left, which is your ``/home`` directory on the server.
So any modifications to files in Jupyter will be reflected on the server, and vice versa.

# Kernels

Some kernels are pre-installed with the current configuration:

- Python 3; This comes with Python 3.11 (at time of writing) and many data science packages already installed such as NumPy, Matplotlib, Pandas, scikit-learn, SciPy, etc.
- Julia; Julia is "a flexible dynamic language, appropriate for scientific and numerical computing, with performance comparable to traditional statically-typed languages" and comes preinstalled with popular packages. The Pluto Notebook option is also provided.
- MATLAB Kernel; This is MATLAB, but inside a Jupyter notebook. There is also the "Open MATLAB" option which opens the usual MATLAB window, but inside your browser.
- R; Just like the Python 3 kernel, the R kernel comes ready to go, with many useful packages already installed.

The exact configuration of the kernels can be found [here][jupyter-datascience].
We are currently using the ``jupyter/datascience-notebook:python-3.11`` Docker image as a base, with MATLAB r2020b on top for the MATLAB Kernel.

[[/images/jupyter-home.png]]

## Custom kernels

You can add your own custom Python kernels with the process [[detailed here | How to create a new kernel on Jupyter]].

# FAQ

A list of common questions you might be asking yourself, [[look here to find some answers | FAQ]].

# Alternatives

If you prefer to use another editor to develop on the server, some alternatives are possible.
[[Visual Studio Code | Alternatives#Visual Studio Code]] is a free and very customizable editor that supports many languages and works well with Jupyter notebooks.

[jupyter-datascience]: https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html#jupyter-datascience-notebook
