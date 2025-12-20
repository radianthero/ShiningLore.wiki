# This is hypothetical, I haven't done it yet, but the instructions should be correct from my testing of hosting a lan server

You don't need Windows XP to host the servers; Windows 10 works just fine.

D:\usr\www\html\config has a lot of important things to change

serverconfig.txt is the file that has the ID for registration, so change the JoinPageURL to your IP

serverinfo.txt contains a list of servers that the server will connect to. Because we force the client to connect with /gwip, I'm unsure which server it connects to. Best best-case scenario is to change them all. The first number changes the public IP, the second changes the private IP. You can probably just leave private as localhost.

You also need to open ports 6101 -6999, but if you're able to figure out which server is which, you may only need to do just one of those ports. Port 80 is called for registration, and port 8808 is called in the load launcher; not sure of its purpose.

Notice.txt is used to make text show up on the launcher during login. Very limited space. Notice2.txt is unknown, but more than likely plays during the login of the server itself. 

# Making accounts

When we last made an account, it was through MySQL. This is fine for local testing, but if you want to make a server, you'll want to set up the reg.php properly. 

While it does work out of the box with the files, you may want to change some settings. In reg.php, you can change the dialogue to English, and you can change the limits of user/pass. 

To test that it's working, go to localhost/reg in your browser, with the server open. Put in a username/password, and you should see the page tell you what you just put in. You may want to change this as well.

Log in to mysql (found in D:), and do

`USE sldb;`

`SELECT * FROM useraccount WHERE Account='';` (in the quotations, put the username you entered)

You should then see something like this

<img width="715" height="524" alt="image" src="https://github.com/user-attachments/assets/98bf6f66-b6d6-4c8a-b295-8f72a6354bcc" />

That means that the user account has been created.

# What about GM? 

There is a GM reg that is separate page. Regular logins are localhost/reg/ for admins, it's localhost/adminreg/.

There are no checks to see if you input the correct number of characters, and it ignores username, pass, ad (ad is short for admin). You also get to see 10-50, which equates to how much power an account has.

`Ordinary users 00` This is what most accounts should be. Default on regular account creation.
`Special Users 10` Tester/VIP/Event helper. Basically, a community admin, no real powers.
`Super-user 20` Start of some powers, like teleport, spawn a few items, and kick players.
`Administrator 30` Typical GM. Ban people, spawn items, modify create events, etc.
`Programmers 40` More for debugging, not really for powers against players, like check logs, reload zones, debug commands.
`Highest authority 50`. Basically controls everything, probably not helpful to actually give out, other than to remove admins.


You could create one through SQL, or you can use the http://localhost/reg/adminreg.htm

In mySQL, login in to `sldb;`

and put in the following command 

`USE sldb;

`INSERT INTO useraccount (Account, Password, Permission)`

`VALUES ('gm2', '123456', 30);`

If input correctly, you should see this

<img width="647" height="312" alt="image" src="https://github.com/user-attachments/assets/c41d94b0-a310-4fbc-915d-f23394e7122a" />

You also have the option to change LastConnectDate and LastConnectTime, but this isn't important; you may want to change the default if you so wish.

Another option is to fill in the requirements in the URL of your web browser, for example.

http://localhost/reg/adminreg.php?username=gm1&pass=123456&ad=30 works, and it shows it created the account.

<img width="685" height="202" alt="image" src="https://github.com/user-attachments/assets/7b718d07-3c33-41cd-b556-cfc6fffd9763" />

And after checking the database, we can see

<img width="637" height="173" alt="image" src="https://github.com/user-attachments/assets/4f7f2033-c35f-4f0e-8a4a-1ba1ab342c74" />

It was created, and we recorded our Permission level.

Of course, you can just use the normal website in `D:\usr\www\html\reg\adminreg.htm`

Because of the importance of this website, you may want to password-protect it/change the url - along with the database/password when hosting your own server.

