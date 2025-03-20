Before Enhance v12, mysql/mariadb ran in docker with a Restart=Always policy. Now, in v12 this isn't the case and it runs in a more traditional way. You can, if you choose, restore the behaviour with the following steps [taken from here](https://community.enhance.com/d/2603-mysql-self-recovery-for-crashesshutdowns):

* First open the override file:
`sudo systemctl edit mysql.service`
* Next, add this to your overrides file:  
`[Service]`  
`Restart=on-failure`  
`RestartSec=10`

* Now reload systemd:
`sudo systemctl daemon-reload`

* Last, restart MySQL:
`sudo systemctl restart mysql.service`

There should now be a override.conf file in /etc/systemd/system/mysql.service.d/, that file should just contain the 3 lines of customization you made.

***
### Other tips
Some of these values might be useful to test with:  
`max_user_connections=25`  
`tmp_table_size = 64M`  
`max_heap_table_size = 64M`  
`max_allowed_packet = 128M`  
`wait_timeout = 300`  
`interactive_timeout = 300`

These can be added to your Enhance server mysql settings [as explained here](https://enhance.com/docs/database-role/mycnf-settings.html)
[This script](https://gist.github.com/cPFence/98c359cfade030fd62adb6681312a97a#file-mariadb-sh) might be useful in gathering information as to how your database server has been doing over the past days. There is also the well known [MySqlTuner-perl script](https://github.com/major/MySQLTuner-perl) that works very well on Enhance
***
