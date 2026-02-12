The way I secured the SSH login was I had to change the “PermitRootLogin” to “no.” To get there, I typed in “sudo vi /etc/ssh/sshd_config.” I found the line, and the replaced line is “PermitRootLogin no.”

/var/log/btmp is a binary file that specifically tracks failed login attempts.

journalctl -u sshd is a command used to query the systemd journal. It provides the full-service logs for the SSH daemon, including connection starts, key exchanges, and detailed error messages beyond just login failures. 