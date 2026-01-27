# Purpose
This entry covers the processes of setting up Google Chrome Remote Desktop on Kali and Windows 10 workstations.
***
# Kali
## Downloading the .deb File
First, the .deb file for Chrome Remote Desktop needs to be downloaded on the Kali VM.

In a Chromium Web Browser tab, navigate to the home page for [Chrome Remote Desktop](https://remotedesktop.google.com/headless) to set up another computer and download the .deb file for Linux systems.

## Installing the .deb File
In a root terminal, run the command ```apt-get update``` to install the latest packages.

Then run ```sudo apt install ./chrome-remote-desktop_current_amd64.deb``` (reword the file name if it is different). Type ```Y``` when prompted to continue.

## Authorizing Remote Desktop
Next, exit the root terminal and navigate to the Downloads folder (```cd Downloads```).

Copy the command in the browser window to authorize Chrome Remote Desktop for Debian Linux. Then paste and run the command in the terminal.

When prompted, enter a 6-digit pin for accessing the VM and type in the sudo password for the user to start the host.

If everything has been performed successfully, the VM should now be visible and online in the Remote Access tab.

<img width="1272" height="328" alt="{C087FB86-9B29-4C4A-8398-ED1C5451D70B}" src="https://github.com/user-attachments/assets/79b55774-680d-4ee4-bfd5-63b1a77423a1" />

## Testing Remote Access
To test remote access, log out of the VM and log into it using Chrome Remote Desktop.

When prompted, enter your pin and launch the default session. You should now see the desktop for your VM.

<img width="776" height="596" alt="image" src="https://github.com/user-attachments/assets/8f4196a6-bf22-46ba-b45a-779cfa2698b1" />

***
# Windows
## Download the Application
First, navigate to the home page for [Chrome Remote Desktop](https://remotedesktop.google.com/headless) and click on **Set up remote access** to download Remote Desktop on the workstation. You will be redirected to a page to download the application.

<img width="1665" height="786" alt="image" src="https://github.com/user-attachments/assets/7edee46b-c8ae-47dc-ac84-0f135675f42e" />

## Running the .msi Installer
After the download has completed, run the installation package file to install Remote Desktop on the system.

<img width="750" height="227" alt="image" src="https://github.com/user-attachments/assets/bce5d7f1-48f0-4d9c-a70b-855f422867f5" />

## Authorizing Remote Desktop
After running the installation wizard, you can proceed with authorizing the application.

Just like Kali, you will be prompted to enter a 6-digit pin for accessing the VM.

If everything has been performed successfully, the VM should now be visible and online in the Remote Access tab.

<img width="1900" height="606" alt="image" src="https://github.com/user-attachments/assets/540332f0-55a0-4d3f-aaa8-e2e6ce2e81c4" />

## Testing Remote Access
To test remote access, log out of the VM and log into it using Chrome Remote Desktop.

When prompted, enter your pin. You should now see the desktop for your VM.

<img width="1571" height="969" alt="image" src="https://github.com/user-attachments/assets/61ddee62-729d-421a-b3fb-f40a424adf0f" />