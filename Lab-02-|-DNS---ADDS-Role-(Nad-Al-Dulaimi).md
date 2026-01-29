For this lab, I was assigned to set up a ADDS server and a DNS.

In order for me to connect to my own ADDS, I am to change the IP address to the new server, being 10.0.5.5. This allows my workstation computer to ping my ad01 PC.

To set up a server, “Manage” → Add Roles and Features → Active Directory Domain Services → Add features → Restart.

To manage my DNS, DNS Manager → Forward Lookup Zone → New Host (A or AAAA) → Create credentials → Done. Reverse Lookup Zone → New Zone → Enter my ADDS server IP address → Create credentials → Done.

To add users to your server, AD DS → Right click →  Active Directory Users and Computers → Users → New → User → First and Last name → adm being admin and regular account being none admin → Add adm account to the Domain group.

On wks01, add the new adm account. Success!!! 