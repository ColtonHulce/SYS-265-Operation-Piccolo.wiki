DHCP01 is a CentOS7 machine responsible for providing DHCP services to the network
Its IP address is: 172.16.1.20

If DHCO01 goes down it fails over to DHCP02.

| Requirement/POC | Test | Expected Results | Actual Results | Pass/Fail |
| --------------- | ---- | ---------------- | -------------- | --------- |
| 2/Matthew Shelto | yum install dhcp | Installs DHCPD | Could not find mirrors| Fail |
| 2/Matthew Shelto | yum install dhcp | Installs DHCPD | DHCPD installed successfully| |pass|