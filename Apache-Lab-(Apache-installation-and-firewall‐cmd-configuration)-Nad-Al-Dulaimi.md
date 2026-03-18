Apache Installation


Step 1: sudo dnf update -y (To update) sudo dnf install httpd -y (To install)

Step 2: sudo systemctl enable --now httpd

Step 3: sudo systemctl status httpd (Verify)


firewall-cmd configuration

Step 1: sudo firewall-cmd --state (To check the firewall state)

Step 2: sudo firewall-cmd --permanent --add-service=http (Allows HTTP traffic)

Step 3: sudo firewall-cmd --permanent --add-service=https (If you plan to use HTTPS, this is the command)

Step 4: sudo firewall-cmd --reload (Reload the firewall to apply changes)

To test, enter your server's IP address or hostname. You should see the "HTTP Server Test Page".

