# Adding new text to the game

The text in the game is client-side, not server-side, so you'll have to extract the files first. 

Text is read from `.sop` files in the /data/ folder in the client folder.

In the `天使电子书网页格式(电子书源文件)` folder (found in the `ShiningLoreServerSetup.rar`), go to the /tool folder. There's an archive called `soda.rar`; extract that and put it in the client folder `./Shining Lore/data/.

In CMD, cd to the /data/ folder, then type in `Soda.exe /e`. There are a few other parameters you can input, but this will extract everything, which is all you'll need.

Once done, you'll be left with `_ExeFile_Celes` (celes is the database name; unsure of its importance), `Event` (holds scripting stuff), `Graphic` (contains all the models for the game, which can be viewed with the PNXviewer in tools), `Misc` (Holds all .sox files. This will be the ones the game reads off of), `Sound` (Contains all music/sound effects the game uses), `Zone` (contains all the data for maps)

There is a SOX_viewer in /tool; however, this doesn't directly edit it, but can be useful for validation, since if the text isn't extracted correctly, you'll get an error. In order to edit the .sox, you'll need a hex editor. I like 010, but HxD is a fine choice, but any will do. You can do byte swapping, or use pointers to add in the text.

Once you finish editing your files, make sure you put them in the Misc folder. Go back to the cmd, and in the dir for /data/, type `Soda.exe /acd Misc`. This will recompile what you changed. Because this is based on 16/32 bit, doing /Misc will look for a c:/Misc/instead of relative folders.

Now, when the executable is run, it will read any text changes. 

One thing to note is that the client .exe also contains text, mostly for logging in/error messages. My exe has some changes made to it so it's in English.