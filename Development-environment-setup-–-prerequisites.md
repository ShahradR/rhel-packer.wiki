# Verify Windows 10 build version
Windows Subsystem for Linux 2 requires Windows 10 build 18917 or higher to run. The main methods of verifying your build version are via the **About Windows** box, or the `ver` command.

## Verifying the build version using the "About Windows" box
You can verify your Windows build version by opening the **About Windows** box.

1.  Press the <kbd>Win</kbd>+<kbd>R</kbd> keys to open the **Run** dialog box
2.  In the **Open** field, type `winver`, and select **OK**
3.  The **About Windows** box will appear. Ensure that the build version is **18917** or higher.

    ![About Windows box](images/dev-environment/version-gui.png)

## Verifying the build version using the Command Prompt
The Command Prompt displays the Windows build version at startup. It can also be displayed by using the `ver` command, as shown below.

![Command Prompt "ver" output](images/dev-environment/version-cmd.png)

# Exposing CPU virtualization extensions
WSL 2 runs on a lightweight virtualization platform based on Hyper-V. As such, CPU virtualization extensions must be enabled. The steps to enable this will differ, based on your hardware.

If this tutorial is being implemented on a Hyper-V VM, the following cmdlet will expose the VM extensions to the guest.

> **Note:** The VM name is assumed to be `vagrant-vm` – update the example to reflect your VM's name.

```PowerShell
Get-VM -Name vangrant-vm | Set-VMProcessor -ExposeVirtualizationExtensions $true
```

## Installing the pre-requisite Windows features
To run a Linux distribution on Windows, both the **Virtual Machine Platform** and the **Windows Subsystem for Linux** features must be installed. This can be done both through the GUI or via PowerShell.

> **Note**: You must restart your computer at the end of this step to complete the process. Both methods will prompt you to restart when needed.

## Installing using PowerShell
> **Note**: PowerShell must be running with Administrator privileges.

The `Enable-WindowsOptionalFeature` cmdlet installs the pre-requisites needed to run WSL 2.

```PowerShell
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux,VirtualMachinePlatform
```

PowerShell will prompt you to restart your computer once the installation is complete.

## Installing using the GUI

1.  Press the <kbd>Win</kbd>+<kbd>R</kbd> keys to open the **Run** dialog box
2.  In the **Open** field, type `optionalfeatures`, and select **OK**
3.  In the **Windows Features** window, select **Virtual Machine Platform** and **Windows Subsystem for Linux**, and press **OK**.
4.  The wizard will install the selected features. When prompted to restart, select **Restart now**

    ![Windows Features Install](images/dev-environment/install-wsl-virt.png)
