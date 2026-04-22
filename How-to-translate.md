An English/other language translation should be pretty doable. Since it's a PC game, it already includes an English font and will accept English text for login/typing to people in the game.

The game was created by a Korean company, but all the strings have since been changed to be Chinese. To edit them, you'll need a hex editor. I use 010, but HxD is another good option. You'll need to set the language to Chinese Simplified in order for the strings to be shown properly, or else they will be garbled.

The important thing about editing strings in this fashion is that the bytes must match up exactly, or else it may crash/show corrupted text. 

For an example.

我叫根特，多伦派三个弓箭手来调查盗贼隧道的情况，我是其中一员。 is 62 characaters long. Each character takes up 2 bytes, so while the text shown is only 31 characters, it's considered 62 characters long in the file. 
 
The good news is that English characters are only 1 byte long, so we have 62 characters to use to translate the original text.

This does include adding a bunch of spaces to pad out the total character length, if we translated the text, but need to fill out the rest of the characters.

Knowing Chinese would be the best way to translate something, but if you don't, you'll have to use DeepL, and have the context where a given string is shown.

Machine translation is pretty good nowadays, so it's fine to use it, as long as you tweak it. For example, the above text translated is

`My name is Gent. Dolo sent three archers to investigate the bandit tunnels, and I am one of them.`

This is 97 characters total, and our goal is 62, so we need to find ways to rephrase this to fit that goal. This does require some concessions to be made in order to reach our goal.

`我叫根特，多伦派三个弓箭手来调查盗贼隧道的情况，我是其中一员。`

`Hey, I'm Gent. I'm an archer investigating the bandit tunnels.`

This example would keep the overall message as it was, and reach our byte goal of 62 characters. Of course, we're missing some extra context about Dolo, and the other archers. This could be added in a previous or the next dialogue text. You may have to rephrase the whole dialogue if you want to keep it all together.


In the tools folder of the server install folder, there's a SOX viewer. You can't edit the files directly, but is still useful. If there's an issue with formatting, this will tell you. If you try to load a server zone, and a SOX is wrong, it will give an error the SlServer.

# Adding it to the game

Editing the .sox file is not enough, it won't be read at all. In the `/tools` folder, there's a file called `soda.rar`, extract that, and put it in the client folder `./Shining Lore/data/.

In a CMD, cd to it, then do `Soda.exe /e`. There's a few other paramaters you can input, but this will extract everything, which is all you'll need.

Once done, you'll be left with `_ExeFile_Celes` (celes is the data base name, unsure of its importance), `Event` (holds scripting stuff), `Graphic` (contains all the models for the game, which can be viewed with the PNXviewer in tools), `Misc` (Holds all .sox files. This will be the ones the game reads off of), `Sound` (Contains all music/sound effects the game uses), `Zone`, (contains all the data for maps)

Once you finish editing your files, go back to the cmd, and in the dir for /data/ type `Soda.exe /acd Misc` this will recompile what you changed. Because this is based on 16/32 bit, doing /Misc, it will look for a c:/Misc/, instead of relative folders.