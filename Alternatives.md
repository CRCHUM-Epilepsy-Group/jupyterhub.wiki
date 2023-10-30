While using alternative editors will not allow you to take advantage of all the kernels provided in the JupyterHub, they can still be prefered in some situations.

# Visual Studio Code

[Visual Studio Code][vscode] (often abbreviated VS Code) is one of the most popular integrated development environment (IDE) curently.
One big advantage of VS Code over Jupyter is the autocompletion and suggestions feature made available by the various extensions.

You can download the **[User Installer](https://code.visualstudio.com/download#)** on CHUM computers, without needing admin rights.
You will also need the [Remote - SSH][remote-ssh] extension installed for this to work.

## Login

We will first look at how to connect quickly, before setting up a more practical way in the future.

### Quick Login

This method is based on this [**Getting Started** section][remote-ssh].

1. Press ``F1`` and run the **Remote-SSH: Connect to Host...** command.
2. Enter you user and host in the following format in the input box that appears and press enter:
``USERNAME@recherche-bouassi-1``
3. If prompted, enter your password (we will setup [[passwordless login later | Alternatives#Passwordless Login]])
4. After you are connected, use **File > Open Folder** to open a folder on the server.

### Passwordless Login

<!-- setup passwordless login to the server -->

Passwordless login is the recommended way if you are planning on using VS Code often to code on the server, otherwise you will have to enter your password every time you login.
A good article explaining how to setup passwordless login (also known as key based authentication) can be found [here][key-based-auth], but assuming you are on a Windows computer accessing the (Linux) server, here are the main steps.
Reading the article first is suggested to understand the steps.

1. Create your local SSH key pair, with an optional comment ``-C computer_name`` to identify _your_ computer (not the server).
   ```sh
   ssh-keygen -t ed25519 -b 4096 -C computer_name
   ```

2. Run the following command in PowerShell to grant explicit read access to your username:
   ```ps
   icacls "privateKeyPath" /grant :R
   ```

3. Run the following command in a **local PowerShell** window, replacing ``$USER_AT_HOST`` as appropriate, to copy your local public key to the server.
   ```ps
   $USER_AT_HOST="USERNAME@recherche-bouassi-1"
   $PUBKEYPATH="$HOME\.ssh\id_ed25519.pub"

   $pubKey=(Get-Content "$PUBKEYPATH" | Out-String); ssh "$USER_AT_HOST" "mkdir -p ~/.ssh && chmod 700 ~/.ssh && echo '${pubKey}' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
   ```
   If prompted, enter your password.

Once done, we can go a little further and set up additional SSH configuration to make things easier.
In VS Code, start by pressing ``F1`` and run the **Remote-SSH: Open SSH Configuration File...** and select the file in ``C:\Users\your-user\.ssh\config``.

This is a configuration file for easy access to SSH servers you might have.
We will setup a configuration for ``recherche-bouassi-1`` as follow:
```
Host some-name-here
   HostName recherche-bouassi-1
   User USERNAME
```
Where ``some-name-here`` can be any name you wish, and USERNAME is your username on the server.
Now you should be able to connect VS Code to ``some-name-here`` easily, either with the **Remote-SSH: Connect to Host...** command, or the Remote Explorer button on the left toolbar, without having to enter your password every time.

## Opening a folder

Once you are connected to the host, you can open any folder in your ``/home`` directory:

[[/images/vscode-open-folder.png]]

Here we open the ``~/work`` directory, which already contains some notebooks.
If we open the ``python.ipynb`` notebook, our editor will look like this:

[[/images/vscode.png]]

## Kernel

When executing a cell or a notebook for the first time, we might be asked to select a kernel.
Select **Python Environments...**, and VS Code will look for installed Python environments on the server.
By default, a Python 3.11 environment will be installed in ``/opt/anaconda3/bin/python``

[[/images/vscode-kernel-prompt.png]]
[[/images/vscode-default-kernel.png]]

If you [[created a custom kernel previously | How to create a new kernel on Jupyter]], it will show up here too, when selecting a kernel.

[[/images/vscode-custom-kernel.png]]

[vscode]: https://code.visualstudio.com/
[remote-ssh]: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh
[key-based-auth]: https://code.visualstudio.com/docs/remote/troubleshooting#_quick-start-using-ssh-keys
