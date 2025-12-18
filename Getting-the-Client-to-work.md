# You must use the new client found in NewSlOnline.rar, move that SlOnline.exe file into the LastClient folder from ShiningLoreLastClient2003.10.31.rar. Delete/back up the old one if you wish, but this file will always try to connect to the official Venus server in Shanghai. The new client will look for other servers.

You'll notice that anytime the SlOnline.exe file is opened, it will display the message to open the Launcher. This is to patch the game, but the servers are dead, and thus, this won't do anything.

Right-click on the exe for SlOnline, and send it to the desktop. This will create a shortcut and will let us modify the target. Right-click the new shortcut, go to properties, then in the target, at the end of the quotation marks, add a space, then type `/updatecomplete: /win /gwip:127.0.0.1`. 

<img width="326" height="140" alt="image" src="https://github.com/user-attachments/assets/688bef4a-3ef8-4cf6-9f53-4867138a88f5" />

Assuming that you have the server loaded up, and the zone server is connected, the game will boot into the login screen.

<img width="794" height="581" alt="image" src="https://github.com/user-attachments/assets/87caa957-80e6-48c9-8a2d-87e50283c2c2" />

If it doesn't, then you didn't add the command to the target.

# How to log on.

The files do come with php to register users, but I found that it was easier to add it manually. Follow these commands.

`cd /d D:\usr\local\mysql\bin` (you could add this to PATH instead, up to you)

`mysql -u celes -p`

`The default password is 12345. If you changed it manually, then you put it here.`

If you don't see the database, then you didn't add the .reg to the PC/added it manually. with the following command

`CREATE USER 'celes'@'localhost' IDENTIFIED BY '12345';`

`GRANT ALL PRIVILEGES ON sldb.* TO 'celes'@'localhost';`

`FLUSH PRIVILEGES;`

Once you're in mySQL

`USE sldb;`

`SHOW TABLES;`

You should then see 

<img width="209" height="120" alt="image" src="https://github.com/user-attachments/assets/4b3d80b8-b95d-423c-abab-072096dad064" />

and putting in

`DESCRIBE useraccount;`

<img width="559" height="262" alt="image" src="https://github.com/user-attachments/assets/c1ade544-763a-4cb0-a122-9caf5ff37554" />

It should show off the whole database. 

This means that we have everything that we need to log in

Next

`INSERT INTO useraccount (Account, Password)`

`VALUES ('user', 'pass'); (you can put whatever you want for the username/password.)`

You should then see 

<img width="418" height="55" alt="image" src="https://github.com/user-attachments/assets/0816e18b-8115-4d22-86b6-1b040aab6f88" />

And that's it, you've now made an account, and can log in to the game.