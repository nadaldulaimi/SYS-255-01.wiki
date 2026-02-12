1. Creating Users and Groups

To create a group, the command is "groupadd" (groupadd Marketing)
To add a user to the group, the command is "-G" (useradd -G Management Alice).

2. The Permission Model (rwx)

Read (r): Ability to view the contents of a file or list a directory.

Write (w): Ability to modify or delete a file.

Execute (x): Ability to run a file as a program or enter a directory.

3. Adjusting Permissions with chmod and chown

chown (Change Owner) 

chmod (Change Mode)

7 (4+2+1): Full permissions (rwx).

6 (4+2+0): Read and Write (rw-).

4 (4+0+0): Read-only (r--).

0 (0+0+0): No access (---).