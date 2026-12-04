# Windows-Upgrade-Script


# About

Windows Upgrade Script is used to upgrade apps on the Windows Operating System


# How to use

The <kbd>.ps1</kbd> files uses the command:

```
winget upgrade --all
```
Which you can copy and it will upgrade all the software on your Windows device will be upgraded.

The purpose of the <kbd>.ps1</kbd> file is to automate this task so users will not need to open PowerShell and type the command.

Instead users can use the software "Task Scheduler", to set when they want the command to run.

To test the <kbd>.ps1</kbd> file you can do the following:

Open PowerShell

```
cd "C:\path\to\your\folder"

dir

.\Wingetupgrade.ps1
```

After the PowerShell Script runs you might get this:
```
Do you agree to all the source agreements terms?
[Y] Yes [N] No
```
Y - Accepts the agreements and allows the PowerShell script to continue

N - Declines the agreements and prevents updates from the affected source

# Test Platforms

Windows 10 or 11

**Note: this command has been tested on Linux Mint and does not work.**

# Links

Microsoft - https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade
