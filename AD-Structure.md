1. all users we create are under the piccoloUsers OU
2. Under piccoloUsers there are three OUs Admins, ServiceUsers, and GeneralUsers
3. Admins is for domain admin users
4. ServiceUsers are for users used by machines and services such as ansible.
5. General Users are non-admin Domain users.
6. There is also an OU called PiccoloGroups that is for all groups related to our domain.
6a) there is a group called linux-admins. For this to work, the line "%PICCOLO.LOCAL\\linux-admins  ALL=(ALL) ALL

7. The OU called PiccoloComputers is for all domain bound computer objects.
8. in this there is an RDP group used for computers allowed to rdp with eachother