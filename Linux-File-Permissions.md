## How To:

### Create Users
`useradd` bob

### Create Groups
`groupadd` marketing

### Add Group Members
`usermod -aG` marketing bob

### Change Group
`chgrp` marketing products.txt

### Changing RWX
`chmod u+rwx,g+rwx,o+rwx` products.txt OR /marketing

