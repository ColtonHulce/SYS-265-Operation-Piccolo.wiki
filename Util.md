Set IP of 172.16.1.22/24, Join the machine to the domain, add DNS records, add user named ansible to be used for ansible, 

| Requirement/POC | Test | Expected Results | Actual Results | Pass/Fail |
| --------------- | ---- | ---------------- | -------------- | --------- |
| 1/Colton Hulce | Run an Ansible playbook against util to deploy a new application/test that it is functional. | Util will respond appropriately to the commands sent (respond to ping, install a program). | Util responded to various Ansible commands sent to it, and functioned properly with the service. | Pass |