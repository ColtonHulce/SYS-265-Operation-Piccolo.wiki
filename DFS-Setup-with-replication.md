Namespace Setup:
1. In DFS Management right click Namespaces and click Add Namespace
2. Browse for the server and select dfs01 and dfs02
3. Set Name to Users 
4. Click Edit Settings
5. Set the path to C:\DFSRoots\Users and set All users have read and write permissions.
6. Select Domain-based namespace
7. Click Create

Replication setup:
1. In DFS Management right click Replication Groups and select New replication group.
2. Select Multi-Purpose replication group
3. Name it Users
4. Add DFS01 and DFS02 as members
5. Use Full Mesh
6. Use Full bandwith
7. DFS01 is the primary member
8. Add C:\DFSRoots\Users as a replicated folder
9. Click Edit and enable replication on DFS02
