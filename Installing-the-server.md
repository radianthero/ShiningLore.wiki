# This assumes you're on XP. Haven't found a way to make it work correctly on Windows 10, might work on 7.
# Make sure to install the Chinese font, or else text won't display correctly.

You'll have to have downloaded the Shining Lore files, you can get them ([Here on Mega.nz](https://mega.nz/file/BSN1xDzY#v0p2QhRpJoZdIKVmaJWjIjD51IYQmtaWd5WPGqk90mI)) or from the ([Internet Archive](https://archive.org/details/ShiningLore))

In here, you'll see three folders. For now, you'll just want the ShiningLoreServerSetup.

# Important

You'll need to make a D drive manually; the program is expecting this to exist, and will give an error if you don't. I find it's easiest if you make a second drive, around 5 Gigs, and format it in Windows XP, then put it as the D drive.

Once extracted, you'll get a folder of Chinese characters. You'll then want to start the SlServerSetup. Once done, install the .reg as well. You can add it manually if you so wish. 

Once completed, you'll see a Load icon on the Desktop. Go to the D drive, and double-click on install.bat. 

Next, go to local\apache, and send the Apache to the deskop. You'll have to run it for the server to open.

# Important

The next steps will require both your Y and Z drive to be available. You don't have to make separate drives, but no other drives can have this. VMware/VirtualBox will set the shared folders to the Z drive by default.

Once load is opened, click Unlock. Once you're in the Load tab. Press the Y/Z buttons; this should launch you to the D tab. If it doesn't, go there, and go to the star folder. Select a .txt file (any is fine), repeat this for both Y and Z. If you didn't clear the Y/Z folders, the next steps won't work!

Press the top left button in load, this will save the dir for Y/Z, so any time you open the program after, it will load the dir again.

Press the button next to Step1, which loads the ChrDBServer. If it doesn't open, then the Y/Z drive is occupied; both must be available. Then, the Gateway button will launch the Gateway Server. 

In step 3, open the GuildServer, LogServer, and MessageServer. All the windows should be connected to each other at this point, which is a good sign.  

Now, go to the Zone tab,  and scroll down to NO. 35/Zone 204, and select it. Click Save Selected, Save to Server Files, then the button below Save Exist, which is in Chinese.

Now, back to the Load tab, you'll see two buttons that are ZoneServer, select the first one on the left. If opened correctly, the button will go green on the window, and the gateway server will open.

If you open the gateway server again, and scroll down to the middle, you'll see 35, 204 is now set to true!






