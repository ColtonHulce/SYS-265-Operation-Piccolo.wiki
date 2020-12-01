DHCP02 is a CentOS7 machine responsible for providing DHCP services to the network
Its IP address is: 172.16.1.20


| Requirement/POC | Test | Expected Results | Actual Results | Pass/Fail |
| --------------- | ---- | ---------------- | -------------- | --------- |
| 2/ Matthew Shelto | dhcpd -t -cf /etc/dhcp/dhcpd.conf | Successful test of dhcpd.conf | test failed - invalid parameters | Failed |
| 2/ Matthew Shelto | dhcpd -t -cf /etc/dhcp/dhcpd.conf | Successful test of dhcpd.conf | test succeeded| Pass |