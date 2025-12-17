# This assumes you're on Windows 10, but XP onwards should work fine.
# Make sure to install the Chinese font, and add Unicode to Chinese, or else text won't display correctly.

You'll have to have downloaded the Shining Lore files. You can get them ([Here on Mega.nz](https://mega.nz/file/BSN1xDzY#v0p2QhRpJoZdIKVmaJWjIjD51IYQmtaWd5WPGqk90mI)) or from the ([Internet Archive](https://archive.org/details/ShiningLore))

In here, you'll see three folders. For now, you'll just want the ShiningLoreServerSetup.

If you're on an older OS, then you need to manually make a D: drive, Windows 10 will do this for you.

Once extracted, you'll get a folder of Chinese characters. You'll then want to start the SlServerSetup. Once done, install the .reg as well. You can add it manually if you so wish. 

Once completed, you'll see a Load icon on the Desktop. Go to the D drive, and double-click on install.bat.

# The next steps will require both your Y and Z drives to be available. You don't have to make separate drives, like with the D: for older OS, but no other drives can have this. VMware/VirtualBox will set the shared folders to the Z drive by default, so make sure to change the mounting point to something else. 

Once load is opened, click Unlock.
<img width="324" height="80" alt="image" src="https://github.com/user-attachments/assets/2ca218d3-d4bb-446f-8427-109d3613e0d7" />


 Once you're in the Load tab. Press the Y/Z buttons; this should launch you to the D tab. If it doesn't, go there, and go to the star folder. Select a .txt file (any is fine), repeat this for both Y and Z. If you didn't clear the Y/Z folders, the next steps won't work!

Press the top left button in load, this will save the dir for Y/Z, so any time you open the program after, it will load the dir again.

Press the button next to Step1, which loads the ChrDBServer. If it doesn't open, then the Y/Z drive is occupied; both must be available. Then, the Gateway button will launch the Gateway Server. 

In step 3, open the GuildServer, LogServer, and MessageServer. All the windows should be connected at this point, which is a good sign.  

Now, go to the Zone tab, check the Select All command, click Save Selected, Save to Server Files, then the button below Save Exist, which is in Chinese.

Now, back to the Load tab, you'll see two buttons that are ZoneServer, select the first one on the left. If opened correctly, the button will go green on the window, and the gateway server will open.

If you go to the gateway server again, and select ServerList, these should now be set as true from false

That means that your server is now loaded and ready to be connected to by the client.

