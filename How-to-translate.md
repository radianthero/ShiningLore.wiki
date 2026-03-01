An English/other language translation should be pretty doable. Since it's a PC game, it already includes an English font and will accept English text for login/typing to people in the game.

The game's strings are stored in Slserver\Misc\ZoneStringTable. Items/equips unknown.

While usually it's a bad thing when strings are stored server-side, because we have access to the files themselves, it's not so bad.

The game was created by a Korean company, but all the strings have since been changed to be Chinese. To edit them, you'll need a hex editor. I use 010, but HxD is another good option. You'll need to set the language to Chinese Simplified in order for the strings to be shown properly, or else they will be garbled.

The important thing about editing strings in this fashion is that the bytes must match up exactly, or else it may crash/show corrupted text. 

For an example.

我叫根特，多伦派三个弓箭手来调查盗贼隧道的情况，我是其中一员。 is 62 characaters long. Each character takes up 2 bytes, so while the text shown is only 31 characters, it's considered 62 characters long in the file. 

I will include the English Translations, but these are Machine translations, and not proofread, just enough to play the game.

File list - this will be updated as work is done, describing what the files in ZoneStringTable are for.

111 - Talking about what the Travel Center does.

121 - Talking about what the Travel Center does.

124 - Paying to go through a tunnel.

128 - Seems to be the same as 133

129 - Talking about what the Travel Center does.

133 - Talking about Thieves, Green and Red Towers.

140 - Doing a test to get a Saphire

142 - Entering the Ancient Ruins of the Lunar people

402 - A ghost asks for an item to help them pass on.

Shop - Unknown, it has a lot of names so perhaps the shop owner names? Mostly empty.

TZone1 - Unknown, lots of names, maybe test room? It makes reference to wines that give buffs to things like stats, skills, etc.

Quest - Unknown, mostly junk data.

Quest Sample - Provides a lot of text about presumably (making) new quests.
 
The good news is that English characters are only 1 byte long, so we have 62 characters to use to translate the original text.

This does include adding a bunch of spaces to pad out the total character length, if we translated the text, but need to fill out the rest of the characters.

Knowing Chinese would be the best way to translate something, but if you don't, you'll have to use DeepL, and have the context where a given string is shown.

Machine translation is pretty good nowadays, so it's fine to use it, as long as you tweak it. For example, the above text translated is

`My name is Gent. Dolo sent three archers to investigate the bandit tunnels, and I am one of them.`

This is 97 characters total, and our goal is 62, so we need to find ways to rephrase this to fit that goal. This does require some concessions to be made in order to reach our goal.

`我叫根特，多伦派三个弓箭手来调查盗贼隧道的情况，我是其中一员。`

`Hey, I'm Gent. I'm an archer investigating the bandit tunnels.`

This example would keep the overall message as it was, and reach our byte goal of 62 characters. Of course, we're missing some extra context about Dolo, and the other archers. This could be added in a previous or the next dialogue text. You may have to rephrase the whole dialogue if you want to keep it all together.



