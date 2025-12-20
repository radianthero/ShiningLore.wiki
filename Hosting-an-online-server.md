# This is hypothetical, I haven't done it yet, but the instructions should be correct from my testing of hosting a lan server

You don't need Windows XP to host the servers; Windows 10 works just fine.

D:\usr\www\html\config has a lot of important things to change

serverconfig.txt is the file that has the ID for registration, so change the JoinPageURL to your IP

serverinfo.txt contains a list of servers that the server will connect to. Because we force the client to connect with /gwip, I'm unsure which server it connects to. Best best-case scenario is to change them all. The first number changes the public IP, the second changes the private IP. You can probably just leave private as localhost.

You also need to open ports 6101 -6999, but if you're able to figure out which server is which, you may only need to do just one of those ports. Port 80 is called for registration, and port 8808 is called in the load launcher, not sure of its purpose.

Notice.txt is used to make text show up on the launcher during login. Very limited space. Notice2.txt is unknown, but more than likely plays during login of the server itself. 

