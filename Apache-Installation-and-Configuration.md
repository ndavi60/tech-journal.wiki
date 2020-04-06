## Install HTTPD
`Yum install httpd`

### Start HTTPD
`systemctl start httpd.service`

### Stop HTTPD
`systemctl stop httpd.service`

### HTTPD Status
`systemctl status httpd.service`

### Add Ports Permanently
`firewall-cmd --zone=public --add-port=80/tcp --permanent`

### Show Current Firewall Configuration
`firewall-cmd --list-all`
