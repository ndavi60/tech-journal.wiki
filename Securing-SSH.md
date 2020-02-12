## How To: Securing SSH from Remote Root Access

Step 1: Use your text editor of choice to open up /etc/ssh/sshd_config

Step 2: Locate `#PermitRootLogin prohibit-password`

Step 3: Update it to `PermitRootLogin no`

Step 4: Save and Exit the file


