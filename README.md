<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />


<h2>Video Demonstration</h2>

- ### [YouTube: How To Install osTicket with Prerequisites](https://www.youtube.com)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 11</b> (25H2)

<h2>List of Prerequisites</h2>
Installation files: (google drive link)

<h2>Installation Steps</h2>

<p>1) Create a Virtual Machine (VM)
<p>You will need to create a virtual machine (VM) in your Microsoft Azure account. To begin, click on the top search bar and type virtual machine. From there go to create -> virtual machine. Fill in a resource group name, VM name, region, image, & size. For image, select Windows 11 Pro (or Windows 10 Pro) . For size, shoot for one with 4 vCPUs. From there just fill out a username and password. *MAKE SURE TO SAFELY STORE THIS PASSWORD FOR LATER*. Click review and create at the bottom of the page.
<img width="1949" height="1271" alt="image" src="https://github.com/user-attachments/assets/93cd93f8-f2b3-4be7-bc45-d339f21c7e39" />
<p>
</p>
<br />

<p>2) Access your VM through the Remote Desktop Connection Application
<p>Open the remote desktop connection application and connect to your newly created virtual machine. You do this by locating the Public IP address (on the page above) and copying it into the remote desktop application. Fill in the username and password you created in the previous step.
<p><img width="2146" height="778" alt="image" src="https://github.com/user-attachments/assets/a4e1d499-919c-4d19-9d36-4d1d580b5132" />
</p>

<p>3) Install / Enable Internet Information Services (IIS), with CGI enabled
<p>In the VM, type in the bottom search bar, "control panel", and click "open"
<img width="1055" height="952" alt="image" src="https://github.com/user-attachments/assets/76240be0-c60b-4f52-a9dd-8c3978205120" />
</p>

<p>Click "Programs"
<img width="1220" height="727" alt="image" src="https://github.com/user-attachments/assets/9d25d367-5f51-4dc8-b760-2791e76d9c2e" />
</p>

<p>Click "Turn windows features off" 
<img width="1159" height="684" alt="image" src="https://github.com/user-attachments/assets/d710cb0d-c023-4b1c-abce-ecf7fe8cec2a" />
</p>
<p>

</p>
<br />

<p> Hover over and click on "Internet Information Services", double click on "World Wide Web Services", "Application Development Features", and check the box to the left of "CGI"
<img width="1215" height="688" alt="image" src="https://github.com/user-attachments/assets/f71e2089-4b49-4aa5-b77a-916094e16d7c" />
</p>
<p>
</p>
<br />

<p> With CGI enabled, you will now be able to host a webpage on your own network. In order to confirm this, type 127.0.0.1 into your web browser. You should see this webpage show up.
<img width="1269" height="1355" alt="image" src="https://github.com/user-attachments/assets/20edbb12-bc80-4a4b-8068-5be7a62137d9" />
</p>
<p>

</p>
<br />

<p> 4) Download / Install PHP Manager for IIS and Rewrite Module
[[(Here is the link to download)]([url](https://drive.google.com/drive/u/1/folders/1Eww-PsyK7apk2_gmd-QhiiyEXznzAoER))
<img width="1194" height="803" alt="image" src="https://github.com/user-attachments/assets/6593a4ff-9a94-4343-ac21-8d03836e4b3d" />
</p>
<p>
<img width="1125" height="637" alt="image" src="https://github.com/user-attachments/assets/d8743e99-de2b-44b3-8580-164677d759c0" />

</p>
<br />
<img width="1117" height="628" alt="image" src="https://github.com/user-attachments/assets/5ad98565-b8f6-42ab-ac53-7ba97462ecab" />

<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />

<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>
<p>
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.
</p>
<br />
