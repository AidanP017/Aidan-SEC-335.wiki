1. Start Chromium Web Browser on Kali VM.
2. Go to https://remotedesktop.google.com/headless.
3. Download the .deb file.
4. Open a root terminal and run ```apt-get update```.
5. Run ```sudo apt install ./chrome-remote-desktop_current_amd64.deb```
   * Type ```Y``` when prompted to continue.
6. Exit the root terminal and go to the Downloads folder: ```cd Downloads```.
7. Copy the command in the browser window to authorize Remote Desktop for Debian Linux.
8. Paste and run the command in the terminal.
9. Enter a 6-digit pin.
10. Type in the sudo password for the user to start the host.
11. The VM should now be visible and online in the Remote Access tab.

<img width="1272" height="328" alt="{C087FB86-9B29-4C4A-8398-ED1C5451D70B}" src="https://github.com/user-attachments/assets/79b55774-680d-4ee4-bfd5-63b1a77423a1" />

12. Log out of the VM.
13. Log into it using Remote Desktop.
14. Enter your pin.
15. Launch the default session.
16. Done!