## Manual installation and manual update  
> ### Warnings:  
> > - As a result of these operations, your old hosts file records will be deleted if you have installed them before!  
  
> ### Installation:  
> > - Download the latest version "hosts" file from the [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) page.  
> > - Overwrite the "hosts" file you downloaded to the "hosts" file in the "etc/" folder on your Linux computer with root permission.  
> > - No need to restart Linux.  
  
> ### Updating:  
> > - You should periodically check for updates from the [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) page and download the latest "hosts" file here and repeat the installation process above.  
  
> ### Uninstallation:  
> > - Delete the "hosts" file in the "etc/" folder on your Linux computer.  
> > - The Linux system will automatically create the original hosts file later.  
  
-------------------------------
## Automatic installation and automatic update
> ### Warnings:  
> > - As a result of these operations, your old hosts file records will be deleted if you have installed them before!  
  
> ### Installation:  
> > - Download the latest version "turkish-ad-hosts-linux.sh" from the [Releases](https://github.com/symbuzzer/Turkish-Ad-Hosts/releases) page and double-click to run or open terminal and run these commands:  
> >   * "chmod +x ./turkish-ad-hosts-linux.sh"
> >   * "./turkish-ad-hosts-linux.sh"
> > - At the first run, the script will download the latest "hosts" file from Github to your computer and copy it to the required location. 
  
> ### Updating:   
> > - Every time you run Linux, the script will automatically perform the necessary updates.  
> > - Also you can manually update with running "etc/turkish-ad-hosts-linux.sh" command from terminal or double-clicking "turkish-ad-hosts-linux.sh" file in "etc/" folder.   
  
> ### Uninstallation:  
> > - Delete the "turkish-ad-hosts-linux.sh" file in the "/etc/profile.d/" folder on your Linux computer.  
> > - Delete the "hosts" file in the "etc/" folder on your Linux computer.  
> > - The Windows system will automatically create the original hosts file later.  