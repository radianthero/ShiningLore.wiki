## Installation (This works on Windows 10)

You can get the server/client files ([here on Mega.nz](https://mega.nz/file/BSN1xDzY#v0p2QhRpJoZdIKVmaJWjIjD51IYQmtaWd5WPGqk90mI)) or from the ([Internet Archive](https://archive.org/details/ShiningLore))

In here, you'll see three folders. For now, you'll want to open ShiningLoreServerSetup.rar 

If you're on an older OS, you'll need to manually create a D: drive, since the files will be installed into it. If you're on Windows 10, this will be done for you. 

Once extracted, you'll get a folder of Chinese characters. You'll then want to start the SlServerSetup and go through the installation. Once done, install the .reg as well. You can ignore the `电子书IE7修正版ForSLServerSetup` file; that's not required. If it's not installing properly, set compatibility mode to XP and try again. Also, make sure to install the Chinese font pack through Windows. 

Still in the folder with all the install stuff, make sure to keep `天使电子书网页格式(电子书源文件)` around (this is the only folder in the folder). This is your handbook for all things server-related, from commands to help with programs. It's all in Chinese, but it's easy enough to encode. 

## Opening the server

On the desktop, you'll see a badger icon with the word Load in the name. You'll need this to open the server programs, so don't delete this icon. For some reason, the program doesn't like to load if you open it with a locale emulator, so you'll see a lot of garbage, but it's easy enough to do.

Don't mess with anything, just press Unlock. 

<img width="324" height="80" alt="image" src="https://github.com/user-attachments/assets/2ca218d3-d4bb-446f-8427-109d3613e0d7" />

This will take you to the main part of the launcher. 

<img width="445" height="530" alt="image" src="https://github.com/user-attachments/assets/e8b74052-86c6-4b5a-b2c6-7512a36f950a" />

The first thing it asks you to do is to have a Y and Z drive available. Keep in mind that VMware/VirtualBox will default the shared drive to Z, so that needs to be changed if using it. 

Press the Y: and Z: buttons, then select a random text file in the D: drive. You can make one yourself called test.txt if you want. Once you select it for both, press the top-left button to save it. Now, anytime you open the program, you can press that button; it'll populate the Y and Z drives.

Now, press the big button to the left of Y/Z, called Step1; this will open the Character Database server. 

<img width="434" height="91" alt="image" src="https://github.com/user-attachments/assets/a341cec8-6b51-4507-b3cb-e9612bef9ee5" />

Next, in Step2, press the button that shows Gateway in the middle. 

If you get an OBSC error, do the following commands: `cd /d D:\usr\local\mysql\bin `, then `mysqld-nt.exe --console --basedir="D:\usr\local\mysql" --datadir="D:\usr\local\mysql\data"`

You can add this program to PATH if you want, but once it's opened, you don't have to reopen it, so it's not much of a hassle. Doing this will open the Gateway. This will take a few seconds to load.

In Step3, open the GuildServer, LogServer, MessageServer. If the Gateway server isn't open, these won't connect to anything.

<img width="434" height="111" alt="image" src="https://github.com/user-attachments/assets/6798502b-afb9-4b7a-8505-c53faba2bec0" />

Next, go to the Zone tab and make sure that all the NO. Zones are enabled. I'm unsure what 901,900,999 are, but they can be left off for now. Make sure you press Save Selected, Save to Server Files, then the button below Save Exist, which is in Chinese. 

<img width="442" height="398" alt="image" src="https://github.com/user-attachments/assets/f7802a80-dcc5-4dbe-80ed-d0d390f98f9b" />

Now, back in the Load tab, press the ZoneServer button that's on the right. This will now open all the zones one at a time. 

<img width="437" height="166" alt="image" src="https://github.com/user-attachments/assets/505110c7-003b-4c2b-9854-9a71d3356d0d" />

Once that's finished, people will now be able to connect to the server with the given IP.

<img width="512" height="538" alt="image" src="https://github.com/user-attachments/assets/97151da3-d48c-47e5-8372-47ef5c53cf88" />

# How to edit the default IPs so people can join the server

This is theoretical, since I haven't actually done a full test of it. But making the server and editing the addresses in a VM, before connecting on my host computer with the IP does let me join, so these steps should work fine.

Go to `D:\usr\www\html\config`; this is where the server config files exist.

The main thing you need to edit is `serverinfo.txt`, as this is where all the server ports are. Simply change the public/private server address, open your ports, then save. 

`notice.txt` is a text notice that gets displayed at the launcher; it seems to be disabled?

`notice2.txt` is another text notice that gets shown in-game 

`serverconfig` is where the URLs to register if pressed in the client, you'll have to change these manually to your own IP/website. 