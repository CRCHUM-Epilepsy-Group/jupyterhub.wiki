This page explains how to create a Python kernel for a Jupyter Notebook.
Custom kernels can be important when you want to have seperate dependancies for a specific project, or when you wish to not have all your packages installed in the same environement.

By default, several kernels are already installed, with the Python, Julia and R languages, and most scientific packages already installed, but there might be situations where other packages are necessary.

[[/images/jupyter-launcher.png|launcher]]

# Connect to the server

To create a new Python kernel, we must do it from the ``recherche-bouassi-1`` server directly.
First, log in through SSH, where ``USERNAME`` is your user account on the server:
```sh
$ ssh USERNAME@recherche-bouassi-1
```

Unless you set passwordless SSH login, it will ask you for your password.
If you use PuTTY instead, you will need to configure your session accordingly.

You should now see something similar in a terminal:
```sh
USERNAME@recherche-bouassi-1:~$
```

# New kernel with ``conda``

We are now ready to create a new [virtual environment][conda-env] with ``conda`` and register it as a Jupyter kernel. One advantage of ``conda`` over ``venv`` is that installing a different version of Python inside the environment is much easier.

The first command is to create the environment:
```sh
conda create --name new_env
```

To create an environment with a specific version of Python:
```sh
conda create --name new_env python=3.11
```

We can then install the kernel itself into the newly created environment:
```sh
conda activate new_env  # Activate the new environment
conda install ipykernel
```

You can install the required packages here, both with conda or pip, or later when needed:
```sh
conda activate new_env  # If not already activated!
conda install scipy scikit-learn astropy other-packages-here
pip install tensorflow seaborn
```

Then we can register the kernel to Jupyter:
```sh
python -m ipykernel install --user --name new_env --display-name "New Env (Python 3.11)"
```

And it should now show up on the Jupyter Launcher page.

[[/images/jupyter-new-env.png|new-env]]

Note that the ``--name new_env`` and ``--display-name "New Env (Python 3.11)"`` options in the previous command can be whatever you like, and do not need to be the same name as the virtual environment created with ``conda``.
But to keep things easier to manage it is recommended to name them in a similar way.

If you ever want to delete a custom kernel, you can with the following commands:
```sh
jupyter kernelspec uninstall new_env  # Unregister the kernel to Jupyter
conda remove -n new_env --all  # Remove the virtual environment completely (optional)
```

More details on managing environments can be found on [conda's documentation][conda-manage-env].

# New kernel with ``venv``

Kernels with ``venv`` might break eventually, since they use the system's Python executable instead of installing a new executable for each environment, so use at your own risk!

Starting from [[Connecting to the server | How to create a new kernel on Jupyter#Connecting to the server]], once connected with your user, run the following commands to create a new virtual environment and register it as a Jupyter kernel.

First, create the environment:
```sh
cd ~  # move to your /home directory
python -m venv new_env
```

This will create a directory named ``myenv`` in the current directory.

We can then install the kernel itself into the newly created environment:
```sh
source ~/new_env/bin/activate  # Activate the new environment
pip install ipykernel
```

You can install the required packages here, or later when needed:
```sh
source ~/new_env/bin/activate  # If not already activated!
pip install scipy scikit-learn astropy other-packages-here
```

Then we can register the kernel to Jupyter:
```sh
python -m ipykernel install --user --name new_env --display-name "New Env (Python 3.X)"
```

And it should now show up on the Jupyter Launcher page.

Note that the ``--name new_env`` and ``--display-name "New Env (Python 3.11)"`` options in the previous command can be whatever you like, and do not need to be the same name as the virtual environment created with ``venv``.
But to keep things easier to manage it is recommended to name them in a similar way.

If you ever want to delete a custom kernel, you can with the following commands:
```sh
jupyter kernelspec uninstall new_env  # Unregister the kernel to Jupyter
rm -r ~/new_env  # Remove the virtual environment completely (optional)
```

[conda-env]: https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/environments.html
[conda-manage-env]: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html
[reference]: https://medium.com/@nrk25693/how-to-add-your-conda-environment-to-your-jupyter-notebook-in-just-4-steps-abeab8b8d084
