You can change the value for session_expiry to your desired timeout in seconds in  
`/var/local/enhance/orchd.json`  
(this is on your control panel server). Once changed, run  
`systemctl restart orchd`  
on your control panel server.

Taken from: https://community.enhance.com/d/3248-panel-user-session-timeout/3