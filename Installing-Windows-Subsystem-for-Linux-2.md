# Getting a Linux distribution from the Windows Store
> **Note:** You will be prompted multiple time to log in with your Microsoft account. This is entirely optional – the login windows can be dismissed with no impact to the installation.

1.  Press the <kbd>Win</kbd>+<kbd>R</kbd> keys to open the **Run** dialog box
2.  In the **Open** field, type `ms-windows-store:`, and select **OK**
3.  In the search window, type **"WSL"** and select **Run Linux on Windows**

    ![Windows Store search results](images/dev-environment/windows-store-1-search.png)

4.  On the **Run Linux on Windows** page, select your favorite distribution

    ![Windows Store distributions](images/dev-environment/windows-store-2-distributions.png)
    
5.  For this tutorial, I've chosen to install Debian – follow the wizard to install your distribution of Linux. You can dismiss any prompts to log in using your Microsoft account.

    ![Windows Store Debian installation](images/dev-environment/windows-store-3-debian.png)

# Configuring the WSL distribution
Once installed, launch your distribution by finding it from the Start menu. The first time you launch your distribution, it will run through some post-installation steps. Once completed, you will be prompted for a username and password.

![Debian post-installation](images/dev-environment/debian-post-install.gif)

# Upgrading the WSL distribution to version 2
> **Note**: The Command Prompt must be running with Administrator privileges.

The distribution will be installed using WSL 1 by default. You can see a list of installed distributions and their versions by running the `wsl --list --verbose` command. In this example, we can see that the Debian distribution I've just installed is running on WSL 1.

![Debian version 1 is installed](images/dev-environment/wsl-update-1.png)

 You can upgrade the distribution to run on WSL 2 using the command below.

```
wsl --set-version Debian 2
```

In this example, `Debian` is the distribution name, and `2` is the target version.

# Certifying that the distribution was updated to WSL 2
> **Note:** The WSL 2 VM starts on demand. If `hcsdiag` shows no output, try opening a console window to start the VM.

The `hcsdiag list` command can be used to manage lightweight virtual machines, such as the one used by WSL 2. We can ensure that the distribution is indeed running on WSL 2 by verifying that the VM is running when a WSL session is started.

![hscdiag showing the VM running](images/dev-environment/hcsdiag.png)
