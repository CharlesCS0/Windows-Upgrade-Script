# Windows-Update-Script


# About

Windows Update Script is used to update apps on the Windows Operating System


# How to use

The .ps1 files uses the command:

```
winget update --all
```
Which you can copy and it will update all the software on your Windows device will be updated.

The purpose of the <kbd>.ps1</kbd> file is to automate this task so users will not need to open PowerShell and type the command.

Instead users can use the software "Task Schedular", to set when they want the command to run.

To test the <kbd>.ps1</kbd> file you can do the following:

Open PowerShell

```
cd "C:\path\to\your\folder"

dir

.\Wingetupdate.ps1
```

# System Requirements


# Links

Microsoft - https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade
