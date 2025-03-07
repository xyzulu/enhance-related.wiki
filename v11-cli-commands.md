### Enhance ORCHD logs:
`docker logs -f orchd`

### Container Stats Rams / CPU / Net IO / Block IO:

With live updates:
`sudo docker stats`

No live Updates:
`docker stats --no-stream`

Tail Apache Logs:
`docker logs -f apache`

Tail LiteSpeed & OpenLiteSpeed Logs:
`docker logs -f openlitespeed` or `docker logs -f litespeed`

Tail Litespeed / OLS WAF logs :
`docker exec litespeed tail -f /usr/local/lsws/logs/security_audit.log`

`docker exec litespeed tail -f /usr/local/lsws/logs/auditlog-debug.txt`

`docker exec openlitespeed tail -f /usr/local/lsws/logs/security_audit.log`

`docker exec openlitespeed tail -f /usr/local/lsws/logs/auditlog-debug.txt`

Tail Nginx Logs:
`docker logs -f nginx`

Tail Docker Container Logs:
`tail -f /var/lib/docker/containers/*/*.log`

Tail System Logs or Restart syslog service:
`tail -f /var/log/syslog`

### Container Management
Entering a Container:
`docker exec -it apache bash` or `docker exec -it openlitespeed bash` or `docker exec -it litespeed bash` or `docker exec -it nginx bash` depending on your webserver type

To exit, simply type:
`exit`

### Restarting Apache Service in Enhance:
docker exec apache apachectl -k stop

docker exec apache apachectl -k start

docker exec apache apachectl -k restart


Graceful Restart of Apache (v11 only):

docker exec apache apachectl -k graceful


v11:

# OLS

docker exec openlitespeed /usr/local/lsws/bin/lswsctrl stop

docker exec openlitespeed /usr/local/lsws/bin/lswsctrl start

docker exec openlitespeed /usr/local/lsws/bin/lswsctrl restart

# Litespeed

docker exec litespeed /usr/local/lsws/bin/lswsctrl stop

docker exec litespeed /usr/local/lsws/bin/lswsctrl start

docker exec litespeed /usr/local/lsws/bin/lswsctrl restart


v11:# Mysql

docker stop mysql

docker start mysql

# Mariadb

docker stop mariadb

docker start mariadb

Restart Enhance orchd:


v11:

docker restart orchd

Reinstalling Default UFW Rules:

On each server run this :

apt install --reinstall appcd

Then, on the control panel server:

docker restart orchd

Listing All Containers and Checking Status:

docker ps -a

Cancel cPanel imports that failed and are still pending:

Run this command :

docker exec -it orchd-postgres psql -U enhance

Then run this command :

 update import_migrations set status = 'failed' where status = 'queued';

Cancel Hanged Pending Restores :

First run this :
docker exec -it orchd-postgres psql -U enhance

Then This :

update restores set finished_at = now() where finished_at is null;

Clear Unused Docker Images to save space:

docker image prune -a

This will clear from 1 GB to 5GB or more.


Diagnose Enhance Server Disk Usage:
du --exclude='/var/container_tmp/*' --exclude='/var/lib/docker/*' --exclude='/var/local/enhance/*' --exclude='/proc' --exclude='/sys' -h / 2>/dev/null | awk '$1 ~ /[0-9]G/'

or

du --max-depth=3 --exclude=/var/lib/docker/overlay2 --exclude=/var/local/enhance/containers --exclude=/proc --exclude=/sys -h /

And you can also run :

du --max-depth=2 --exclude=/var/local/enhance/containers /var/local/enhance -h

To find the accounts with the largest size, use:

du -sh /var/www/* | sort -rh

To find only the top 10 accounts by size, use:

du -sh /var/www/* | sort -rh | head -n 10

Find leftover .sql backup files :

find /*/*/*/.mysql_backup_enhance -type f -exec du -h {} \; -print

Search in Backups on Enhance Backup Server:

v12+:

grep target_db_name /backups/*/current/home/public_html/wp-config.php

v11:

grep target_db_name /backups/*/backup-subvolume/home/public_html/wp-config.php

or

v12+:

grep account_username /backups/*/current/home/.my.cnf

v11:

grep account_username /backups/*/backup-subvolume/home/.my.cnf

Search and Delete Snapshots on Enhance Backup Server :

# Search for Snapshots :

btrfs subvolume list /backups/ | grep 'website_id_here'

# Delete Snapshots with IDs:

btrfs subvolume delete --subvolid=id_from_list_command /backups/

Empty all syslog files

find /var/log/ -type f -name "syslog*" ! -name "*.gz" -exec truncate -s 0 {} \;

To clear the Main CP logs

v12+:

sudo -u postgres psql orchd

v11:

docker exec -it orchd-postgres psql -U enhance

then

delete from activities;

Force Disable of local MTA :

systemctl stop postfix

systemctl disable postfix

Enhance Appcd CLI Tool :

This CLI tool from Enhance you can use –help to find more info about it :

appcd-cli --help

List & View Main Running Processes:

Display a list of currently running processes on the server, specifically those managed by the Enhance system. It provides details such as the process ID (PID), executable path, and user ID (UID) for each process. This command is useful for monitoring and managing system processes, allowing administrators to quickly identify running services, their associated files, and any potential issues related to server resource usage.

appcd-cli list-processes

Reset LiteSpeed Webserver configs :

appcd-cli reset-webserver-config

Display Current Installed version :

appcd-cli version

These commands form the backbone of daily operations on an Enhance server. By familiarizing yourself with these commands, you can ensure smooth operation, quickly address issues, and maintain the security and performance of your server.

If you have any other useful commands that you regularly use to manage your Enhance server and aren’t listed here, we’d love to hear from you! Share your tips and tricks in the comments below to help others optimize their server management routines. Together, we can build a more comprehensive resource for the Enhance community.