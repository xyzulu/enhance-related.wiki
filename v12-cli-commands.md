### Enhance ORCHD logs:
View logs for orchd service:
`journalctl -u orchd.service`

View logs in real-time:
`journalctl -u orchd.service -f`

View logs for the last hour:
`journalctl -u orchd.service --since "1 hour ago"`

View the last 100 logs:
`journalctl -u orchd.service -n 100`

### Tail Apache Logs:

View logs for Apache service:
`journalctl -u apache2.service`

View logs in real-time:
`journalctl -u apache2.service -f`

View logs for the last hour:
`journalctl -u apache2.service --since "1 hour ago"`

View the last 100 logs:
`journalctl -u apache2.service -n 100`

### Tail LiteSpeed & OpenLiteSpeed Logs:

View logs for lshttpd service:
`journalctl -u lshttpd.service`

View logs in real-time:
`journalctl -u lshttpd.service -f`

View logs for the last hour:
`journalctl -u lshttpd.service --since "1 hour ago"`

View the last 100 logs:
`journalctl -u lshttpd.service -n 100`


### Tail Litespeed / OLS WAF logs :

`tail -f /usr/local/lsws/logs/security_audit.log`

`tail -f /usr/local/lsws/logs/auditlog-debug.txt`

### Tail Nginx Logs:

View logs for nginx service:
`journalctl -u nginx.service`

View logs in real-time:
`journalctl -u nginx.service -f`

View logs for the last hour:
`journalctl -u nginx.service --since "1 hour ago"`

View the last 100 logs:
`journalctl -u nginx.service -n 100`


### Tail All Web Server Logs for all accounts :

`tail -f /var/local/enhance/webserver_logs/*.log`

Tail Web Server Logs for one website:
`tail -f /var/local/enhance/webserver_logs/{uuid}.log`
^ Replace {uuid} above with the website ID. You can find this via the UI or via cli

### Tail Mysql Logs:
View logs for mysql service:
`journalctl -u mysql.service`

View logs in real-time:
`journalctl -u mysql.service -f`

View logs for the last hour:
`journalctl -u mysql.service --since "1 hour ago"`

View the last 100 logs:
`journalctl -u mysql.service -n 100`

### Tail System Logs or Restart syslog service:
View the syslog:
`tail -f /var/log/syslog`

Restart the syslog service:
`systemctl restart syslog.service`

### Search for IP addresses:
View Most Active IPs in the webserver logs:
`tail -n 500 /var/local/enhance/webserver_logs/*.log | grep -E '"[^"]*" "[^"]*" "[A-Z]+ [^"]*" "[^"]*" "[^"]*" "[^"]*" "[^"]*" "[^"]*"' | awk '{print $1}' | sort | uniq -c | sort -nr`

### Edit Cronjob for a particular user:
`crontab -e -u username`

## Restarting Services:
Apache:
start
`systemctl start apache2.service`
stop
`systemctl stop apache2.service`
restart
`systemctl restart apache2.service`

### Litespeed & Openlitespeed Server:
Start: 
`/usr/local/lsws/bin/lswsctrl start`
Stop
`/usr/local/lsws/bin/lswsctrl stop`
Restart
`/usr/local/lsws/bin/lswsctrl restart`

Restart Mariadb or Mysql :
`systemctl restart mysql.service`

Restart ORCHD:
`systemctl restart orchd.service`


## Reinstalling Default UFW Rules:

On each server run:
`apt install --reinstall appcd`

Then, on the control panel server:
`systemctl restart orchd.service`

### cPanel imports
Cancel failed cPanel or are still pending:
`sudo -u postgres psql orchd`

Cancel Hanged Pending Restores :

First run this :

v12+:

sudo -u postgres psql orchd

v11:

docker exec -it orchd-postgres psql -U enhance

Then This :

update restores set finished_at = now() where finished_at is null;

Apply Latest Ubuntu Updates :

apt update && sudo apt -y upgrade

Change Web server Type from the CLI on Main Control Panel :

On the main control panel :

appcd-cli change-webserver apache

Tip : you can replace apache with the server type you want , possible values: apache, dummy-web-server, lite-speed, open-lite-speed, nginx

List all Usernames for all accounts on the Enhance Server :

cat /etc/passwd | grep /var/www

Import Big DB via Command Line on Enhance:

su - username

mysql -u db_username -p database_name < your_backup.sql

Clear Unused Docker Images to save space (v11 only):

docker image prune -a

This will clear from 1 GB to 5GB or more.

Tip: If you are on v12 and not using Docker, you can save space by running these commands:
docker stop bkupd bkupfilerd

systemctl disable docker

apt-get remove docker-ce

rm -rf /var/lib/docker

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