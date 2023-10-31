Some Frequently Asked Questions and common problems.

# How do I see the content of the I: drive?

1. Login to the ``recherche-bouassi-1`` server through SSH or PuTTY.
2. In your home directory (``cd ~``) run the command ``smb_share``.
3. You will be prompted to enter your Windows password, enter it here.
4. If successful, go to the newly created ``smb_share`` directory (``cd smb_share``).
5. Files should be there! (check with ``ls``)

# The smb_share folder is empty, how do I fix it?

This happens when the ``smb_share`` folder is mounted **_after_** the Jupyter server is started. To correct this, we have to mount the ``smb_share`` folder **_first_** and start the Jupyter server **_after_**. So if you encounter this issue:

1. Make sure the ``smb_share`` folder is mounted and present on the server (``ls ~/smb_share`` should return a list of files).
2. In your Jupyter interface, restart your server:
   * Click File
   * Click Hub Control Panel
   * Click Stop My Server (red button)
   * Click Start My Server (blue button)
3. Files should be in the ``smb_share`` folder!

Restarting your Jupyter server will not affect other people's work, since every user has their own Jupyter server.

# Errno 2: no such file or directory .../bin/python

This happens when a kernel was installed from a virtual environment created with ``venv`` or ``pyvenv``.
These virtual environment managers do not install a stand-alone Python executable, but rather create a link to the system's Python executable, which Jupyter cannot see.

The solution is to [[create the environment with ``conda`` instead | How to create a new kernel on Jupyter#New kernel with conda]], as this will install a Python executable in the virtual environment, with the Python version of your choice.
You can then reinstall your packages in the newly created environment, and register it as a Jupyter kernel.

# My packages are installed with pip, can I create an environment with conda?

Yes! Once an environment is created with ``conda`` and activated, packages installed with ``pip`` will be in the environment.
And as mentionned [[previously | How to create a new kernel on Jupyter#New kernel with conda]], ``conda`` environments are more reliable as Jupyter kernels.
