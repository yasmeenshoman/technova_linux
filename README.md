## Task 3: Finance Group, Users, and File Permissions (task3.sh)

Automates setting up access control for the Finance department and restricting unauthorized access to confidential report files:

- Group & Users: Creates the finance group and user accounts (technova_finance01 and technova_it01) with home directories (-m).
- Directory & File: Creates /home/TechNova/Finance (mkdir -p) and reports.txt (touch).
- Ownership: Sets technova_finance01 as the owner (chown) and finance as the group (chgrp).
- **Permissions (640):**
  - Owner (technova_finance01): read and write (rw- = 6)
  - Group (finance): read only (r-- = 4)
  - Others (including technova_it01): no access (--- = 0)
- Access Test: The final two lines (sudo su - technova_it01 and cat ...) are commented out (#) so the script runs cleanly end-to-end, and can be run manually to verify Permission denied for technova_it01.

#!/usr/bin/env bash
sudo groupadd finance
sudo useradd -m technova_finance01
sudo useradd -m technova_it01
sudo mkdir -p /home/TechNova/Finance
sudo touch /home/TechNova/Finance/reports.txt
sudo chown technova_finance01 /home/TechNova/Finance/reports.txt
sudo chgrp finance /home/TechNova/Finance/reports.txt
sudo chmod 640 /home/TechNova/Finance/reports.txt
# sudo su - technova_it01
# cat /home/TechNova/Finance/reports.txt
