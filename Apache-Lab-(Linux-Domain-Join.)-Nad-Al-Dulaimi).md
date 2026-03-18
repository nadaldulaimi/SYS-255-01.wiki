Step 1: sudo dnf install -y realmd sssd adcli samba-common-tools oddjob oddjob-mkhomedir

Step 2: Verify your machine can see the domain controller: sudo realm discover whatever.com

Step 3: Join the Domain: sudo realm join -U Administrator whatever.com

Step 4: Verify Join: id user@whatever.com
