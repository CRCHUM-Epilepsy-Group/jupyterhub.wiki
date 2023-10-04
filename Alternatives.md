While using alternative editors will not allow you to take advantage of all the kernels provided in the JupyterHub, they can still be prefered in some situations.

# Visual Studio Code

[Visual Studio Code](vscode) (often abbreviated VS Code) is one of the most popular integrated development environment (IDE) curently.

You will need the [Remote - SSH](remote-ssh) extension installed for this to work.

## Login

We will first look at how to connect quickly, before setting up a more practical way in the future.

### Quick Login

This method is based on this [**Getting Started** section](remote-ssh).

1. Press ``F1`` and run the **Remote-SSH: Connect to Host...** command.
2. Enter you user and host in the following format in the input box that appears and press enter:
``USERNAME@recherche-bouassi-1``
3. If prompted, enter your password (we will setup [[passwordless login later | Alternatives#Passwordless Login]])
4. After you are connected, use **File > Open Folder** to open a folder on the server.

### Passwordless Login

<!-- setup passwordless login to the server -->

Passwordless login is the recommended way if you are planning on using VS Code often to code on the server, otherwise you will have to enter your password every time you login.
A good article explaining how to setup passwordless login (also known as key based authentication) can be found [here](key-based-auth), but assuming you are on a Windows computer accessing the (Linux) server, here are the main steps.
Reading the article first is suggested to understand the steps.

## Kernel

<!-- use the default kernel -->

<!-- use custom kernels created previously -->

[vscode]: https://code.visualstudio.com/
[remote-ssh]: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh
[key-based-auth]: https://code.visualstudio.com/docs/remote/troubleshooting#_quick-start-using-ssh-keys
