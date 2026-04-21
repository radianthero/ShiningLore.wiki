# This assumes you're on Windows 10, but XP onwards should work fine.
# Make sure to install the Chinese font, and add Unicode to Chinese, or else text won't display correctly.

You'll have to have downloaded the Shining Lore files. You can get them ([Here on Mega.nz](https://mega.nz/file/BSN1xDzY#v0p2QhRpJoZdIKVmaJWjIjD51IYQmtaWd5WPGqk90mI)) or from the ([Internet Archive](https://archive.org/details/ShiningLore))

In here, you'll see three folders. For now, you'll just want the ShiningLoreServerSetup.

If you're on an older OS, then you need to manually make a D: drive, Windows 10 will do this for you.

Once extracted, you'll get a folder of Chinese characters. You'll then want to start the SlServerSetup. Once done, install the .reg as well. You can add it manually if you so wish. 

Once completed, you'll see a Load icon on the Desktop. 

# If you get an OBSC error, try running `mysqld-nt.exe --console --basedir="D:\usr\local\mysql" --datadir="D:\usr\local\mysql\data"` while in the `local\mysql` dir. 

# The next steps will require both your Y and Z drives to be available. 

You don't have to make separate drives, like with the D: for older OS, but no other drives can have this. VMware/VirtualBox will set the shared folders to the Z drive by default, so make sure to change the mounting point to something else. 

Once load is opened, click Unlock.

<img width="324" height="80" alt="image" src="https://github.com/user-attachments/assets/2ca218d3-d4bb-446f-8427-109d3613e0d7" />

You'll see Unlock, okay, then it will take you to a Load tab.

<img width="445" height="530" alt="image" src="https://github.com/user-attachments/assets/e8b74052-86c6-4b5a-b2c6-7512a36f950a" />

 Once you're in the Load tab. Press the Y/Z buttons; this should launch you to the D tab. If it doesn't, go there, and go to the star folder. Select a .txt file (any is fine), repeat this for both Y and Z. It should look like this once done correctly. In the bottom of the window, the Testing will turn to OK.

Press the top left button in load, this will save the dir for Y/Z, so any time you open the program after, it will load the dir again.

<img width="434" height="91" alt="image" src="https://github.com/user-attachments/assets/a341cec8-6b51-4507-b3cb-e9612bef9ee5" />

If you didn't clear the Y/Z folders, the next steps won't work! 

Press the button next to Step1, which loads the ChrDBServer. If it doesn't open, then the Y/Z drive is occupied; both must be available. Then, the Gateway button will launch the Gateway Server. 

In step 3, open the GuildServer, LogServer, and MessageServer. All the windows should be connected at this point, which is a good sign.  

<img width="434" height="111" alt="image" src="https://github.com/user-attachments/assets/6798502b-afb9-4b7a-8505-c53faba2bec0" />

Now, go to the Zone tab, check the Select All command, click Save Selected, Save to Server Files, then the button below Save Exist, which is in Chinese.

<img width="442" height="398" alt="image" src="https://github.com/user-attachments/assets/f7802a80-dcc5-4dbe-80ed-d0d390f98f9b" />

Now, back to the Load tab, you'll see two buttons that are ZoneServer; select the one on the right. If opened correctly, the button on the top left will go green on the window, and the gateway server will open. A lot of windows will open at this point; these are all the zone servers.

<img width="437" height="166" alt="image" src="https://github.com/user-attachments/assets/505110c7-003b-4c2b-9854-9a71d3356d0d" />

If you go to the gateway server again and select ServerList, these should now be set as true from false. The MessageServer will also go from waiting to connect.

That means that your server is now loaded and ready to be connected to by the client.

<img width="512" height="538" alt="image" src="https://github.com/user-attachments/assets/97151da3-d48c-47e5-8372-47ef5c53cf88" />

<img width="527" height="198" alt="image" src="https://github.com/user-attachments/assets/f881f8d2-1eb3-4d30-84ea-286b9170cd61" />

