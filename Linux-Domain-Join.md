# Joining a Linux system to Windows Active Directory

### Install Realmd
`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

### Join Your Domain
`realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

### View Current Domain
`realm list`