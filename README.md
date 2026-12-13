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
Installation files [link]([url](https://drive.google.com/drive/folders/1Eww-PsyK7apk2_gmd-QhiiyEXznzAoER?usp=drive_link))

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
<br />

<p>3) Install / Enable Internet Information Services (IIS), with CGI enabled
<p>In the VM, type in the bottom search bar, "control panel", and click "open"
<img width="1055" height="952" alt="image" src="https://github.com/user-attachments/assets/76240be0-c60b-4f52-a9dd-8c3978205120" />
</p>
<br />

<p>Click "Programs"
<img width="1220" height="727" alt="image" src="https://github.com/user-attachments/assets/9d25d367-5f51-4dc8-b760-2791e76d9c2e" />
</p>
<br />

<p>Click "Turn windows features off" 
<img width="1159" height="684" alt="image" src="https://github.com/user-attachments/assets/d710cb0d-c023-4b1c-abce-ecf7fe8cec2a" />
</p>
<br />


<p> Hover over and click on "Internet Information Services", double click on "World Wide Web Services", "Application Development Features", and check the box to the left of "CGI"
<img width="1215" height="688" alt="image" src="https://github.com/user-attachments/assets/f71e2089-4b49-4aa5-b77a-916094e16d7c" />
</p>
<br />


<p> With CGI enabled, you will now be able to host a webpage on your own network. In order to confirm this, type 127.0.0.1 into your web browser. You should see this webpage show up.
<img width="1269" height="1355" alt="image" src="https://github.com/user-attachments/assets/20edbb12-bc80-4a4b-8068-5be7a62137d9" />
</p>
<br />

<p> 4) Download / Install various files from google drive
  <p>- PHP Manager for IIS 
  <p>- Rewrite Module
  <p>- PHP 7.3.8 (unzip)
  <p>- VC redist
  <p>- mySQL
<p>[[(Here is the link to download)]([url](https://drive.google.com/drive/u/1/folders/1Eww-PsyK7apk2_gmd-QhiiyEXznzAoER))
<img width="1194" height="803" alt="image" src="https://github.com/user-attachments/assets/6593a4ff-9a94-4343-ac21-8d03836e4b3d" />
</p>
<br />

<p>PHP Manager download
<img width="1125" height="637" alt="image" src="https://github.com/user-attachments/assets/d8743e99-de2b-44b3-8580-164677d759c0" />
<br />

</p>Rewrite Module download
<img width="1117" height="628" alt="image" src="https://github.com/user-attachments/assets/5ad98565-b8f6-42ab-ac53-7ba97462ecab" />
<br />

<p>Create a PHP directory
<p>Create a folder in the C Drive called PHP. Go to the download files from google drive and unzip the php 7.3.8 folder into this newly created PHP folder
<img width="1116" height="628" alt="image" src="https://github.com/user-attachments/assets/46b858c5-adbe-490b-9ff2-5c7058659015" />
</p>
<img width="1122" height="630" alt="image" src="https://github.com/user-attachments/assets/c2a9ed01-1eee-4ffa-965d-d0b732e68ddc" />
<br />

<p>VC redist file download
<img width="1355" height="609" alt="image" src="https://github.com/user-attachments/assets/6d04cbbd-ebca-476b-964a-05bfa0b0ab9a" />
<br />

<p>mySQL file download process
<img width="1373" height="629" alt="image" src="https://github.com/user-attachments/assets/01e1b7e2-18e3-45fa-9fa6-ffa3cc9fd36a" />
<img width="1125" height="840" alt="image" src="https://github.com/user-attachments/assets/2032602d-8e7f-4d84-b87e-bd170a5d4d29" />
<img width="1127" height="842" alt="image" src="https://github.com/user-attachments/assets/c2aef7b1-4f52-45c7-b3de-67372da609f1" />
<br />
  
</p>6) Open up Internet Information Services (IIS) Manager
Type IIS in the search bar at the bottom of the screen
</p><img width="1737" height="893" alt="image" src="https://github.com/user-attachments/assets/c00c18c3-0b0f-4e92-a6ec-5abb7c1cae9b" />
<br />

<p>7)Register PHP within IIS
Hover over to PHP Manager, regisyter new PHP version, then browse over to PHP folder in your C drive made earlier.
<img width="1907" height="1017" alt="image" src="https://github.com/user-attachments/assets/1c446207-3844-4420-99fd-5aff019bd8e9" />
<br />

<p>Open the application file php-cgi
<img width="1899" height="1131" alt="image" src="https://github.com/user-attachments/assets/d1311297-152e-477e-999c-66c2fa65f2df" />
<img width="1914" height="1010" alt="image" src="https://github.com/user-attachments/assets/475182ea-9d60-41b2-bb30-2cbca00bc5bb" />
<br />

<p>8) Reload IIS
Stop and start the server by right clicking on osTicket-vm
<img width="1902" height="1008" alt="image" src="https://github.com/user-attachments/assets/073c3169-e683-4b27-8e78-49a472c9d66f" />
<img width="1896" height="1013" alt="image" src="https://github.com/user-attachments/assets/bc4229b9-8289-4d03-b2a9-4f00a89ce8f1" />
<br />

</p>
<p>9) Install osTicket
<p>Go to the installation files folder in the google drive and unzip the osTicket folder
<p></p>Copy the “upload” folder into “c:\inetpub\wwwroot”
<p></p>Within “c:\inetpub\wwwroot”, Rename “upload” to "osTicket" 
<img width="1117" height="628" alt="image" src="https://github.com/user-attachments/assets/fbf72c58-07f2-4460-b8fd-50d612154d62" />
<br />

<p>10) Load the osTicket site
<p>After, stop and start the IIS server again like step 8
<p>Go to sites -> Default -> osTicket
<p>On the right, click “Browse *:80”
<img width="1911" height="1011" alt="image" src="https://github.com/user-attachments/assets/7cc1f5ee-a653-488a-b90d-0cc2f55cec98" />
<img width="1243" height="1356" alt="image" src="https://github.com/user-attachments/assets/a334c638-56db-4f5b-9ddd-3827ed02c910" /> 
<br />


<p>11) Enable extensions on osTicket
<p>Note that some extensions are not enabled
<p>Go back to IIS, sites -> Default -> osTicket
<p>Double-click PHP Manager
<p>Click “Enable or disable an extension”
<p>Enable: php_imap.dll
<p>Enable: php_intl.dll
<p>Enable: php_opcache.dll
<p>Refresh the osTicket site in your browser, observe the changes
<img width="1909" height="1015" alt="image" src="https://github.com/user-attachments/assets/902f9257-1c65-4170-9300-a5f2e8716685" />
<img width="1253" height="1352" alt="image" src="https://github.com/user-attachments/assets/cf235d23-9128-41e0-b115-38eeb59f7a2c" />
<br />

  
<p>12) Rename: ost-config.php
<p>From: C:\inetpub\wwwroot\osTicket\include\ost-sampleconfig.php
<p>To: C:\inetpub\wwwroot\osTicket\include\ost-config.php
<img width="1121" height="629" alt="image" src="https://github.com/user-attachments/assets/76f1c1c8-0a47-4704-9a50-c45f6d797d2a" />
<br />

<p>13) Assign Permissions: ost-config.php
<p>Disable inheritance -> Remove All
<p>New Permissions -> Everyone -> All
<img width="758" height="520" alt="image" src="https://github.com/user-attachments/assets/c3c1b4a3-72f1-4913-91bd-2c2b15aaf9c4" />
<img width="908" height="589" alt="image" src="https://github.com/user-attachments/assets/267d65c6-aca0-4dad-b8e9-816d5955f50f" />
<img width="762" height="512" alt="image" src="https://github.com/user-attachments/assets/eb8e81bb-95d8-42a6-b347-99489332c89f" />
<br />
  
<p>14) Continue Setting up osTicket in the browser (click Continue)
<p>Name Helpdesk
<p>Default email (receives email from customers)
<img width="1244" height="1352" alt="image" src="https://github.com/user-attachments/assets/0a2178c2-af3d-49c6-a1d9-6158f07235c7" />
<br />

<p>15) From the “osTicket-Installation-Files” folder, install HeidiSQL.
<p>Open Heidi SQL
<p>Create a new session, root/root
<p>Connect to the session
<p>Create a database called “osTicket”
<img width="1419" height="658" alt="image" src="https://github.com/user-attachments/assets/b769439f-d8ca-45db-b52a-2cd7d78a4b48" />
<img width="680" height="484" alt="image" src="https://github.com/user-attachments/assets/7da5b1cd-310c-4379-8838-b604842a33bd" />
<img width="928" height="585" alt="image" src="https://github.com/user-attachments/assets/1e840e05-051e-44e8-9876-f70b3671b40c" />
<br />
  
<p>16) Continue Setting up osTicket in the browser
<p>MySQL Database: osTicket
<p>MySQL Username: root
<p>MySQL Password: root
<p>Click “Install Now!”
<img width="1243" height="1346" alt="image" src="https://github.com/user-attachments/assets/d40a7c0b-bb92-4e1a-b2ae-578fbae32946" />
<img width="1235" height="1350" alt="image" src="https://github.com/user-attachments/assets/6f5445bd-815f-44bf-8443-70c22f770381" />
