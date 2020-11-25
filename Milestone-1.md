Deliverable: Enable networking
1. Change FW01 (only one of the ports), AD01, AD02, WKS01, WKS02, and mgmt01 to use the LAN adapter.
2. Start FW01
3. configure static WAN address on FW01 by selecting option 2, then the WAN adapter. Type in the new wan address and the subnet bit count. We will not enable dhcpv6. Enable dhcpv4 on LAN. Start the address range at 172.16.1.100, and the end at 172.16.1.254. Do not revert to http for the webgui.
4. Boot AD01 and change the admin password as prompted
5. Boot MGMT01 and accept the keyboard layout, set the admin password as prompted.
6. on AD01 run sconfig and type 2 for the computer name. Change it to ad02 and reboot.
7. On mgmt01 - log in and go to 172.16.1.1 in the browser. This is the pfsense config page.
8. Click next and set the hostname to fw01, domain to piccolo.local
9. We will TEMPORARILY set the dns to 8.8.8.8 for internet access untill we get DNS running.
10. Set the timeserver to America/New_York
11. Set the upstream gateway to 10.0.17.2 and click next. Accept the lan ip and click next.
12. Set the admin password and click next.
13. Click on Services>DHCP Server. Set the Other Options> Gateway to  172.16.1.1. Click Save at the bottom of the section.
14. On AD01 run `powershell` and then `Add-WindowsFeature AD-Domain-Services` this will install ADDS
15. Run Install-ADDSForest -DomainName piccolo.local -InstallDNS
16. Set a SafeModeAdministratorPassword as prompted.
17. select Y to allow reboot.
18. On mgmt01 in the PFSense GUI, go to Services> DHCP Server> Servers and set DNS servers to the ip of AD01. 
19. On mgmt01 go to control panel> System and Security> System > change settings> Change> and set computer name to mgmt01. Select domain and set it to piccolo.local. Log in with the credentials from AD01. Reboot.
20. log in as Administrater@piccolo.local.
21. In server manager click Add other servers to manage> find now> ad01. Click the arrow and click ok.
22. Click Add roles and features> Next> Rose based...> mgmt01.piccolo.local.
23. Select Next and then click Remote server Administration tools> Role administration Tools> DNS Server tools.
24. Also select AD DS and AD LDS Tools> ADDS Tools, and select Active Directory Administratice Center and AD DS Snap-Ins and COmmand-Line Tools.
25. Install
26.Click AD DS, right-click AD01, and click Active Directory Users and Computers.
27. Create an OU inde piccolo.local called piccoloUsers. Under that create two more OUs, Admins and Users.
28. Create needed users under these folders. Remember to set permissions.
29. On ad02 set a new computer name, and connect to the domain using sconfig.
30. Add ad02 to mgmt01 (step 21)
31. On ad02 install ad ds role using mgmt01.
32. On mgmt01 click more in the AD DS tab in server manager.
33. Click to Promote Server.
34. Select Add a domain controller to an existing domain. Choose piccolo.local and sign in as an admin.
35. Set a DSRM password as prompted
36. on ad02 in config set the preferred dns server to the ip of ad01 and the alternate as 127.0.0.1
37. on ad01 set the preferred dns server to the 127.0.0.1 and the alternate to the ip of ad02
38. On fw01 through mgmt01 set static addresses for ad01, ad02, and mgmt01.
39. on mgmt01 use the dns manager on ad02 to set the forwarders to ad01, and on ad01 set the forwarders to ad02.

