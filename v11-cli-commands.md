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
`docker exec apache apachectl -k stop`

` docker exec apache apachectl -k start`

`docker exec apache apachectl -k restart`


Graceful Restart of Apache:
`docker exec apache apachectl -k graceful`

### OLS restarting

`docker exec openlitespeed /usr/local/lsws/bin/lswsctrl stop`

`docker exec openlitespeed /usr/local/lsws/bin/lswsctrl start`

`docker exec openlitespeed /usr/local/lsws/bin/lswsctrl restart`

# Litespeed

`docker exec litespeed /usr/local/lsws/bin/lswsctrl stop`

`docker exec litespeed /usr/local/lsws/bin/lswsctrl start`

`docker exec litespeed /usr/local/lsws/bin/lswsctrl restart`


### Mysql

Stop:
`docker stop mysql`
Start:
`docker start mysql`

### Mariadb

`docker stop mariadb`

`docker start mariadb`

### Restart Enhance orchd:

`docker restart orchd`

### Reinstalling Default UFW Rules:

On each server run:
`apt install --reinstall appcd`

Then, on the control panel server:
`docker restart orchd`

### Listing All Containers and Checking Status:

`docker ps -a`

### Failed or pending cPanel imports

To cancel, run this command:
`docker exec -it orchd-postgres psql -U enhance`
Then run this command:
`update import_migrations set status = 'failed' where status = 'queued';`

Cancel Hanged Pending Restores, first run:
`docker exec -it orchd-postgres psql -U enhance` then `update restores set finished_at = now() where finished_at is null;`

### Clear Unused Docker Images to save space:

`docker image prune -a`

### Search in Backups on Enhance Backup Server:

`grep target_db_name /backups/*/backup-subvolume/home/public_html/wp-config.php`

or

`grep account_username /backups/*/backup-subvolume/home/.my.cnf`

### Search and Delete Snapshots on Enhance Backup Server:

Search for Snapshots: `btrfs subvolume list /backups/ | grep 'website_id_here'`
Delete Snapshots with IDs: `btrfs subvolume delete --subvolid=id_from_list_command /backups/`

### To clear the Main CP logs

`docker exec -it orchd-postgres psql -U enhance` then `delete from activities;`