Util is a CentOS 7 box configured with an IP address of 172.16.1.22/24, and is domain joined to piccolo.local. It has a user named Ansible which is used for any Ansible commands.

| Requirement/POC | Test | Expected Results | Actual Results | Pass/Fail |
| --------------- | ---- | ---------------- | -------------- | --------- |
| 1/Colton Hulce | Run an Ansible playbook against util via MGMT02 to deploy a new application/test that it is functional. | Util will respond appropriately to the commands sent (respond to ping, install a program). | Util responded to various Ansible commands sent to it, and functioned properly with the service. | Pass |