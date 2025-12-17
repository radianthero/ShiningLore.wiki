This step is pretty easy.

You'll notice that anytime the SlOnline.exe file is opened, it will display the message to open the Launcher. This is to patch the game, but the servers are dead, and thus, this won't do anything.

Right-click on the exe for SlOnline, and send it to the desktop. After that, right-click it, go to properties, then in the target, at the end of the quotation marks, add a space, then type /updatecomplete: /win /gwip:127.0.0.1. Assuming that you have the server up, and the zone is connected, the game will boot into the login screen.

The files do come with php to register users, but I found that it was easier to add it manually. Follow these commands.

`cd /d D:\usr\local\mysql\bin` (you could add this to PATH instead, up to you)

`mysql -u celes -p`

`password is 12345`

If you don't see the database, then you didn't add the .reg to the PC/added it manually. with the following command

`CREATE USER 'celes'@'localhost' IDENTIFIED BY '12345';`

`GRANT ALL PRIVILEGES ON sldb.* TO 'celes'@'localhost';`

`FLUSH PRIVILEGES;`

Once you're in mySQL

`USE sldb;`

`SHOW TABLES;`

You should then see 

`+----------------+
| Tables_in_sldb |
+----------------+
| useraccount    |
+----------------+`

and 

DESCRIBE useraccount;
+-----------------+-------------+------+-----+------------+-------+
| Field           | Type        | Null | Key | Default    | Extra |
+-----------------+-------------+------+-----+------------+-------+
| Account         | varchar(20) |      | PRI |            |       |
| Password        | varchar(20) |      |     |            |       |
| Char1           | varchar(24) | YES  |     |            |       |
| Char2           | varchar(24) | YES  |     |            |       |
| Char3           | varchar(24) | YES  |     |            |       |
| Char4           | varchar(24) | YES  |     |            |       |
| Char5           | varchar(24) | YES  |     |            |       |
| Permission      | int(4)      |      |     | 0          |       |
| LastConnectDate | varchar(24) | YES  |     | 2004-01-01 |       |
| LastConnectTime | varchar(24) | YES  |     | 11:11:11   |       |
+-----------------+-------------+------+-----+------------+-------+

This means that we have everything that we need to log in

Next

INSERT INTO useraccount (Account, Password)
VALUES ('testuser', 'testpass'); (you can put whatever you want for the username/password.)

You should then see 

Query OK, 1 row affected (0.00 sec)

And thats it, you've now made an account, and can log in to the game.

