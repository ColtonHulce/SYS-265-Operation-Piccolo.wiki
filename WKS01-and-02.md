WKS01 and 02 are win 10 machines that are used by users on the network
Their Ips are set by dhcp

They are joined to the domain piccolo.local

| Requirement/POC | Test | Expected Results | Actual Results | Pass/Fail |
| --------------- | ---- | ---------------- | -------------- | --------- |
| 1/Matthew Shelto | Join Workstation 1 and 2 to the domain |WKS01/02 can join piccolo.local successfully | wks01 and 02 could not find the dns record required| Fail |
| 1/Matthew Shelto | Join Workstation 1 and 2 to the domain |WKS01/02 can join piccolo.local successfully | wks01 and 02 successfully joined piccolo.local | Pass |