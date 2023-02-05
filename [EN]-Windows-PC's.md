## Manual installation and manual update  
> Warnings:  
> > - As a result of these operations, your old hosts file records will be deleted if you have installed them before!  
  
> Installation:  
> > - Download the latest version "hosts" file from the [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) page.  
> > - Overwrite the "hosts" file you downloaded to the "hosts" file in the "My Computer > C:\Windows\System32\drivers\etc" folder on your Windows computer.  
> > - No need to restart Windows.  
  
> Updating:  
> > - You should periodically check for updates from the [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) page and download the latest "hosts" file here and repeat the installation process above.  
  
> Uninstallation:  
> > - Delete the "hosts" file in the "My Computer > C:\Windows\System32\drivers\etc" folder on your Windows computer.  
> > - The Windows system will automatically create the original hosts file later.  
  
-------------------------------
## Automatic installation and automatic update
> Warnings:  
> > - As a result of these operations, your old hosts file records will be deleted if you have installed them before!  
> > - If you use this script, every time you start Windows, if the hosts file has been updated, the script will welcome you for the update process!  
  
> Installation:  
> > - Download the latest version "turkish-ad-hosts-windows.bat" from the [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) page and double-click to run.  
> > - At the first run, the script will download the latest "hosts" file from Github to your computer and copy it to the required location. 
  
> Updating:   
> > - Every time you run Windows, the script will automatically perform the necessary updates. If there is no update, you will not encounter any interface. If there is an update available, the script will greet you when Windows starts.  
> > - Also, if you want to manually check and install updates, simply run the "Turkish-Ad-Hosts" shortcut in the Start menu.
  
> Uninstallation:  
> > - Delete the "startup.bat" file in the "My Computer > C:\Users\ %yourusername%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup" folder on your Windows computer.  
> > - Delete the "hosts" file in the "My Computer > C:\Windows\System32\drivers\etc" folder on your Windows computer.  
> > - The Windows system will automatically create the original hosts file later.  