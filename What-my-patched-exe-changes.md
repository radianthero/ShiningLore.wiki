Mostly for documentation for myself, but can be useful to others.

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

This doesn't break the double-byte routine, so GBK, JIS, etc, will still work, but the English one will work as well