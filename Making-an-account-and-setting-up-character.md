This assumes the server is up and the client is able to connect to the server.

## Making accounts

There are a few ways to do this. For now, we'll manually put it in with SQL for testing purposes, then I'll show you the website way. 

If you didn't install the .reg in the ShiningLoreServer folder we extracted, then none of the steps will work, so make sure to have it.

Do `cd /d D:\usr\local\mysql\bin` then `mysql -u celes -p`. When it asks for a password, it's 12345. If done correctly, you'll get the welcome message.

From here, you'll do `USE sldb;` `INSERT INTO useraccount (Account, Password)`, then when it prompts you, `VALUES ('user', 'pass');` You can set user and pass to w/e you want.

If done correctly, you'll get a Query OK. You can now use that account to log in with the client. There are more values this accepts, which we'll go over later.

Now that the DB is tested to be working, we can do the HTML way.

Go to `http://localhost/reg/` This is the registration page for the normal user. If this doesn't load anything, make sure Apache is running from `D:\usr\local\apache`, and PHP is running from `D:\usr\local\php`. 

You should see this 

<img width="895" height="396" alt="image" src="https://github.com/user-attachments/assets/a79b951c-3cc0-45f8-9be3-de510030fc55" />


Enter a username and a password, then repeat the password and press the button at the bottom.

If done correctly, you'll see this page, for this example I'm usern and password is password

<img width="198" height="111" alt="image" src="https://github.com/user-attachments/assets/5f423403-9062-4a3f-819f-683fa7e05423" />

Now, to check our work, we'll go back to the database, and as we can see, we have the account added to our database

<img width="994" height="166" alt="image" src="https://github.com/user-attachments/assets/5222063b-df18-454a-bf16-ed22bcff48f3" />

Alternatively, you can use `http://localhost/reg/adminreg.htm` to make an admin account (this can also be done with sql directly)

Interestingly, there are no checks to see if you input the correct number of characters, and it ignores username, pass, ad (ad is short for admin). You also get to see 00-50, which equates to how much power an account has.

`Ordinary users 00` This is what most accounts should be. Default on regular account creation.
`Special Users 10` Tester/VIP/Event helper. Basically, a community admin, no real powers.
`Super-user 20` Start of some powers, like teleport, spawn a few items, and kick players.
`Administrator 30` Typical GM. Ban people, spawn items, modify create events, etc.
`Programmers 40` More for debugging, not really for powers against players, like check logs, reload zones, debug commands.
`Highest authority 50`. Basically controls everything, probably not helpful to actually give out.

<img width="698" height="440" alt="image" src="https://github.com/user-attachments/assets/99a1c93e-d4d6-478f-a4da-0b4059a702a1" />

Put in a user/pass and submit; this will add you as an admin. Now, to add it manually,

In mySQL, login in to `sldb;`

Put in the following command 

`USE sldb;

`INSERT INTO useraccount (Account, Password, Permission)`

`VALUES ('gm2', '123456', 30);`

If input correctly, you should see this

<img width="647" height="312" alt="image" src="https://github.com/user-attachments/assets/c41d94b0-a310-4fbc-915d-f23394e7122a" />

You also have the option to change LastConnectDate and LastConnectTime, but this isn't important; you may want to change the default if you so wish.



While it does work out of the box with the files, you may want to change some settings. In reg.php, you can change the dialogue to English, and you can change the limits of user/pass. 





Another option is to fill in the requirements in the URL of your web browser, for example.

http://localhost/reg/adminreg.php?username=gm1&pass=123456&ad=30 works, and it shows it created the account.

<img width="685" height="202" alt="image" src="https://github.com/user-attachments/assets/7b718d07-3c33-41cd-b556-cfc6fffd9763" />

And after checking the database, we can see

<img width="637" height="173" alt="image" src="https://github.com/user-attachments/assets/4f7f2033-c35f-4f0e-8a4a-1ba1ab342c74" />

It was created, and we recorded our Permission level.

Of course, you can use the normal website in `D:\usr\www\html\reg\adminreg.htm`

But you'll have to wire the website to the server, since it's just a webpage that doesn't accept any input on its own, unless you're using localhost


## Making the character


This is mostly so you don't end up clicking the wrong button. You can make up to 5 characters.

Choose an empty chair, and press the top button near the bottom

<img width="180" height="145" alt="image" src="https://github.com/user-attachments/assets/5af62487-8d56-4864-a5ed-d4878cbf5059" />

The game will then ask you for your name/gender. Press the bottom left once done with the selection.

<img width="234" height="115" alt="image" src="https://github.com/user-attachments/assets/c0366309-0fdc-42c9-96bb-39a97396c138" />

The game will start asking questions about you. I don't think it really matters much.

Once you go through a few questions, you'll see some red text.

<img width="316" height="326" alt="image" src="https://github.com/user-attachments/assets/8401154a-d9f6-49c0-99a5-2b33a51d2c34" />

This is asking you about your class. To switch between options, you press the left button; to choose the option you want, press the right one. 

Warrior (dps)
Alchemist (Upgrades gear)
Cook (Sorta healer)
Designer (Makes armor)
Engineer (Makes weapons)

You can train for other jobs, so the immediate choice isn't set in stone.

You can then add 3 points to different skills, in order:

Strength
Agility
Life
Intelligence
Will

This isn't that important. Once you choose the three points, choose the bottom left button

<img width="202" height="328" alt="image" src="https://github.com/user-attachments/assets/04859909-055a-4e63-8bda-4ca004b1d852" />

The game will then ask you if you want to do a tutorial or not. Left option for yes, right for no. Up to you, but recommended.

You can now edit your character's appearance.

Once you're done, press the top button

<img width="795" height="591" alt="image" src="https://github.com/user-attachments/assets/ef74f4a4-d56d-4c64-ae0f-113182e045a3" />

You'll then be taken back to the character select screen (I already made another character)

<img width="797" height="595" alt="image" src="https://github.com/user-attachments/assets/c9dd043e-3499-4b79-80af-a5fca1e9480c" />

The top button will now be play, the bottom left will be delete, and the bottom right will be exit.

Assuming all the server zones are loaded, you'll be loaded into the game

<img width="800" height="604" alt="image" src="https://github.com/user-attachments/assets/a74cf3c5-9be1-4689-97bf-c4dbc4929eab" />

The message server will display this 

<img width="591" height="64" alt="image" src="https://github.com/user-attachments/assets/99d80b21-3ee7-4d11-b60a-8a3f05a8d68b" />

The log server will also display

<img width="242" height="49" alt="image" src="https://github.com/user-attachments/assets/a28e242d-3eed-4b95-84f3-6b1a58b69a6b" />

Just like that, you're now in the game.






