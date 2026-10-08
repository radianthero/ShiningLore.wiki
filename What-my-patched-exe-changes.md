Mostly for documentation for myself, this assumed the original client was unpacked from the UPX archive.

The Angel server is different from the original servers in small but important ways. When I say server, I'm referring to Angel.

This is what the game checks in order to connect to the server

Connection | What it's for | What the server expects

Gateway, port 2000 | login, character list | plaintext
Port 2001 | downloading the zone's data | plaintext
Zone, port 6401 | actually playing | scrambled

The original client scrambles all three, maybe for encryption. But the server only wants the third scrambled. That mismatch is why the original could never get past "Updating": the gateway couldn't read anything it sent, and hung on Updating, though still giving a keep-alive signal.

## Patch 1: `0075F082, 6A 01 to 6A 00`

Every connection object has a one-byte switch (at offset 0x34) that says "scramble my traffic". The switch isn't decided inside the connection. Whoever creates the connection passes it in as a 1 or a 0.

6A 01 is the instruction push 1, which is the game code saying "create a gateway-style connection, scrambling on". Changing it to 6A 00 (push 0) says "scrambling off". The zone connection is created somewhere else, with its own push 1.

6A 01 is the instruction push 1, which is the game code saying "create a gateway-style connection, scrambling on". Changing it to 6A 00 (push 0) says "scrambling off". The zone connection is created somewhere else, with its own push 1, which we left alone.

## Patch 2: `00758E62, EB 0E`

When the zone connection opens, the client sends a hello message. The original builds it like this:

generate 100 to 199 random bytes,
add them to the message,
add the character name and the other real fields,
send.

This server doesn't expect the random bytes, and the join only worked once they were gone. The patch is a short jump (EB 0E) that hops over step 2, including the instructions that prepare its arguments, so nothing is left half-done.

This copies what the modified client does for sending packets to the server. So the original client can connect to a zone.

## Patch 3 fixing the monospacing

The game never had an official release in English, so the monospacing is borked, since the way the engine draws stuff with bitmaps always makes it look squished.

So this is the original code 

`004fec5f  MOV ECX,[EBP-0xC8]     ; ECX = this`

`004fec65  MOV EDX,[EBP-0x80]     ; EDX = current x position`

`004fec68  ADD EDX,[ECX+0x20]     ; x += fixed cell width      <- the problem`

`004fec6b  MOV [EBP-0x80],EDX     ; store x`

`004fec6e  JMP 004fe443           ; go back to the top of the loop`

Because the devs made the text only for double-byte, instead of single-byte text, this broke the English badly. So I changed theproblem with a JMP, and a NOP for the left over

`004fec68 e9 a3 a2 31 00         JMP 00818f10`

`90                              NOP`

I then found a massive empty spot, and made my code cave


`00818f10  CMP  byte ptr [EBP + -0x2c],0x80`

`00818f14  JNC  0x00818f3c`

`00818f16  SUB  ESP,0x8`

`00818f19  MOV  EAX,ESP`

`00818f1b  PUSH EAX`

`00818f1c  PUSH 0x1`

`00818f1e  LEA  EAX,[EBP + -0x2c]`

`00818f21  PUSH EAX`

`00818f22  PUSH dword ptr [EBP + -0x94]`

`00818f28  CALL dword ptr [0x00819054]`

`00818f2e  MOV  EAX,dword ptr [ESP]`

`00818f31  ADD  ESP,0x8`

`00818f34  ADD  dword ptr [EBP + -0x80],EAX`

`00818f37  JMP  0x004fec6e`

`00818f3c  MOV  ECX,dword ptr [EBP + -0xc8]`

`00818f42  MOV  EDX,dword ptr [EBP + -0x80]`

`00818f45  ADD  EDX,dword ptr [ECX + 0x20]`

`00818f48  MOV  dword ptr [EBP + -0x80],EDX`

`00818f4b  JMP  0x004fec6e`

This doesn't break the double-byte routine, so GBK, JIS, etc., will still work, but the English one will work as well

## Patch 4: Further fixing English

The game makes a bubble above the player's head when they talk, and it puts it into the chat. The text in the bubble required more work to make it more seamless, since it kept being clipped too early. The frame was sized at 5 px per character, so it was too narrow for real letter widths. The text widget was built from the same narrow rectangle, so anything wider was clipped. That is why "man" became "mn" and "day" lost its "y".

In order to fix the bubble, this is done at `1119F6.` We increased the width of the cell from 5 to 6, giving the characters more room.


`Before | 83 C4 0C 8B 55 F0 3B 55 CC 7E 08 8B 45 F0 89 45 90 EB 06 8B 4D CC 89 4D 90`

`After | 83 C4 0C 8B 45 F0 3B 45 CC 0F 4C 45 CC 89 45 90 8B 45 C8 C1 E8 02 01 45 C8`

But there was a new problem: the text was made from a widget, which included all the text boxes, including things like the login buttons and option buttons when you press escape. This bypasses that, so it only affects the bubble text. 

At `1F0B15`

`Before | 8B 45 0C 8B 4D 0C 8B 50 0C 2B 51 04 83 C2 01 52 8B 45 0C 8B 4D 0C 8B 50 08 2B 11 83 C2 01 52`

`After | 8B 4D 0C 8B 41 0C 2B 41 04 40 50 8B 41 08 2B 01 81 7D 10 00 00 10 41 75 02 01 C0 40 50 90 90`

## Patch 5: Adding slots 4/5 for characters.

This one was pretty simple; there's a hard-coded value of 3 for clickable areas. Moving it to 5 lets you click the extra two chairs. I'm unsure why this was restricted; maybe for server costs or to be given to subscribers? The Angel server already accepts 5 characters in the database, so it's not a problem. Didn't test it for 6+ characters, but there's probably not enough slots for it anyways.

`316B1A`  03 → 7F
`316B26`  04 → 7F


## Path 6: Removing startup arguments

Typically, you would have needed to use `/updatecomplete:0 /win /gwip: 127.0.0.1` in the Target in order to get the game to run

These are flags being forced to be set to get past some stuff

To remove the /updatecomplete:, you need to go to `369F88` and switch `29` to `3B`, which is just a jump to skip the Launcher

For the IP, the game stores a hardcoded value and accepts a custom one. The hardcoded one is from a dead server and will always fail; the /gwip: function lets you add the custom one. In order to remove the need, we skip the custom one with a NOP and fill in the hard-coded one for our own server. Keep in mind, if you're hosting a server, it'll be different than localhost, but my example will only show localhost

To remove the /gwip:, you need to do 2 edits first: in `312DE7` put `74 16` → `90 90`. Next, we'll add our own IP. Go to `48EF14` and change `31 31 2E 32 33 33 2E 34 30 2E 31 31 30 00` to `31 32 37 2E 30 2E 30 2E 31 00 00 00 00 00 00`. This adds a few 00s for padding and will then spell out the number 127.0.0.1. Now you can log into the server with the client without needing gwip.

Lastly is the /win command, and it is simple as well. The game checks whether it's on or off, defaults to on, so we just force it off. Change `369F54` from `74 07` → `90 90`

Now you no longer need to use add commands to the target, it runs as is

## Patch 7: Fixing the config resolution

You'll notice that when you open the config file, then the game, the resolution doesn't always change to what you want it to be. The Resolution value that SlConfig saves in the registry is a single number, the screen width. The original code compared it against only three widths:

1024 | 1024x768
1152 | 1152x864
1280 | 1280x960

If no comparison can be made, it defaults to 800x600. So in order to allow for a wider range or resolutions, we have to re do the whole formula.

At `36C633` you'll change

`8B 4D FC 89 4D F0 81 7D F0 00 04 00 00 74 40 81 7D F0 80 04 00 00 74 21 81 7D F0 00 05 00 00 74 02 EB 42 C7 05 E4 18 9C 00 00 05 00 00 C7 05 E8 18 9C 00 C0 03 00 00 EB 40 C7 05 E4 18 9C 00 80 04 00 00 C7 05 E8 18 9C 00 60 03 00 00 EB 2A C7 05 E4 18 9C 00 00 04 00 00 C7 05 E8 18 9C 00 00 03 00 00 EB 14`

To 

`8B 45 FC 3D 80 02 00 00 72 5B 3D 00 10 00 00 77 54 8D 14 40 C1 EA 02 3D 00 04 00 00 76 06 8D 14 C0 C1 EA 04 A3 E4 18 9C 00 89 15 E8 18 9C 00 EB 48 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90 90`

The 90s are maybe a bit sloppy, but it does get the job done. The config program doesn't have the options for 2560 x 1440, however, this can be enabled manually in the reg `Computer\HKEY_CURRENT_USER\SOFTWARE\Phantagram\Shining Lore Online` the `Resolution` reg can be set to `00 0A 00 00` and it will boot at the resolution. 