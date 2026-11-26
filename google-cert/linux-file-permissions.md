# File permissions in Linux

## Project description
I work as a security professional supporting a research team at a large organization. My task was to review the file permissions in the projects directory and make sure they match the access each user should have. Using Linux commands, I listed the existing permissions, found access that was too broad, and corrected it. I removed write access for others, made an archived hidden file read-only, and limited the drafts directory to its owner, following the principle of least privilege.

## Check file and directory details
I used the `ls -la` command to check the permissions of the files and subdirectories in the projects directory. The `l` option displays the long format (permissions, owner, group, size and modification date), and the `a` option includes hidden files, whose names begin with a dot. The output showed these permissions:

```
drwxr-xr-x  .
drwxr-xr-x  ..
-rw--w----  .project_x.txt
drwx--x---  drafts
-rw-rw-rw-  project_k.txt
-rw-r-----  project_m.txt
-rw-rw-r--  project_r.txt
-rw-rw-r--  project_t.txt
```



![ls -la output before any changes](01-ls-la-before.jpg)



## Describe the permissions string
For example, `project_k.txt` has the permissions string `-rw-rw-rw-`. The first character shows the file type: a dash means a regular file, and `d` would mean a directory. Characters 2 to 4 are the user's (owner's) permissions: `rw-` means read and write, with no execute. Characters 5 to 7 are the group's permissions: `rw-`, also read and write. Characters 8 to 10 are other users' permissions: `rw-`, again read and write. This means anyone on the system could modify this file, which the organization does not allow.

## Change file permissions
The organization does not allow others to have write access to any file. `project_k.txt` was the only file where others had write access. I ran: `chmod o-w project_k.txt`. In this command, `chmod` changes permissions, `o` selects the others category, the minus sign removes a permission, and `w` is write. The permissions changed from `-rw-rw-rw-` to `-rw-rw-r--`, so others can now only read the file.



![chmod o-w on project_k.txt](02-chmod-project_k.jpg)



## Change file permissions on a hidden file
`.project_x.txt` is a hidden file because its name starts with a dot, so I used `ls -la` to see it. The research team archived it, so no one should be able to write to it, but the user and the group should be able to read it. I ran: `chmod u-w,g-w,g+r .project_x.txt`. This removes write permission from the user, removes write permission from the group, and adds read permission for the group. The permissions changed from `-rw--w----` to `-r--r-----`, as the screenshot shows.

*Note: in this screenshot, `project_m.txt` appears as `-rw-------` because I had already removed its group read permission earlier in the lab with `chmod g-r project_m.txt`.*



![chmod on the hidden file](03-chmod-hidden-file.jpg)



## Change directory permissions
Only researcher2 should be allowed to access the drafts directory and its contents. The directory was `drwx--x---`, which let the group execute (enter) it. I ran: `chmod g-x drafts`, which removes execute permission from the group. The permissions are now `drwx------`, so only the owner, researcher2, has access.



![chmod g-x on the drafts directory](04-chmod-drafts.jpg)



## Summary
I used `ls -la` to review the permissions, including hidden files, and `chmod` to correct them. I removed write access for others on `project_k.txt`, made the archived file `.project_x.txt` read-only for the user and group, and restricted the drafts directory to researcher2. These changes align the permissions with the team's authorization, reduce the risk of unauthorized changes, and follow the principle of least privilege.
