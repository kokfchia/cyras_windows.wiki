Welcome to the cyras_windows wiki!

This works for windows 10 only.

Install vncviewer: [vncviewer download](https://www.realvnc.com/en/connect/download/viewer/windows/)

Download the zip file from [Cyras windows zip](https://github.com/kokfchia/cyras_windows/archive/master.zip)
Unzip it into your favorite directory.

In order to access Cyras app, you must run 2 scripts:
1.  `enroll.bat <id>`
where id is your 6 digit id provided by Cyras administrator.
example: `enroll.bat 100123`

When prompted you must enter your password provided by Cyras administrator.
This password will self expire in 15 minutes. During this 15 minutes, you can retry enrolling as many times as you like.
HOWEVER, if you retry 3 consecutive fail, you will be BAN-ed from retry.
You will know you have been banned when there was no prompt to asking for password. In this case, please contact your Cyras administrator.
AFTER 15 minutes password use, the password will expire.

2. `connect_me.bat <id>`
where id is your 6 digit id provided by Cyras administrator.
example: `connect_me.bat 100123`

This will start up vncviewer....



