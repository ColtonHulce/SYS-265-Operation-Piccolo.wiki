Video demo at: [https://drive.google.com/file/d/17ncvSYQfNIj2u0rNSn43gojO00B3S3D0/view?usp=sharing](https://drive.google.com/file/d/17ncvSYQfNIj2u0rNSn43gojO00B3S3D0/view?usp=sharing)
1) Installed DHCP on dhcp01 and 02 through the following commands:

* yum install dhcp

* systemctl enable dhcpd

* iptables -A INPUT -p udp -m state --state NEW -m udp --dport 67 -j ACCEPT

* iptables -A INPUT -s 10.11.1.3/32 -p tcp -m state --state NEW -m tcp --dport 647 -j ACCEPT

2) Created and placed config files on GitHub found [here](https://github.com/ColtonHulce/SYS-265-Operation-Piccolo) 
(Utilized https://www.lisenet.com/2018/configure-dhcp-failover-with-dynamic-dns-on-centos-7/  and cross referenced with http://steronius.blogspot.com/2015/10/dhcp-failover-on-rhel-7.html for config files) set the pool to 172.16.1.100-150

3) Used git to pull config files to dhcp01/02
4) To get DHCP running properly we used:

* chmod 0600 /etc/dhcp/dhcpd.conf

* dhcpd -t -cf /etc/dhcp/dhcpd.conf

* systemctl restart dhcpd

5) Set wks01/02 to DHCP and verify that addresses are being assigned properly and DHCP 1 and 2 are working
6) Set up util (set networking, hostname, joined to the domain, etc) and set up mgmt02
7) Install Ansible on MGMT02
8) Create the user Ansible on util and create the file /etc/sudoers.d/sys265
9) On MGMT02 create the file /ansible/inventory.txt and place all hosts within the tag that you would like them in (we used Windows and Linux to separate).
10) To use Ansible on Windows hosts, install chocolatey through either their site or by using the following PS commands:

* wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1

* ls .\ansible.ps1

* Unblock-File .\ansible.ps1

* .\ansible.ps1 -Verbose

11) From MGMT02, test that ansible is working properly by using the commands "ansible all -m ping -i inventory.txt" or "ansible linux ping -i inventory.txt"
