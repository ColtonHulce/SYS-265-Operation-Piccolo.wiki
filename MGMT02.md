* MGMT02 is the ansible controller for the network.
* It runs ubuntu server 20
* Its IP address is:172.16.1.23

| Requirement/POC | Test | Expected Results | Actual Results | Pass/Fail |
| --------------- | ---- | ---------------- | -------------- | --------- |
| 2/Matthew Shelto | run ls on machines through ansible | lists files in home directory of ansible user | hung while connecting to util01 | Fail |
| 2/Matthew Shelto | run ls on machines through ansible | lists files in home directory of ansible user | successfully listed dirs | Pass |