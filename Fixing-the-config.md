The config file SlConfig.exe breaks once it's opened; this seems to be set to the resolution.

The reg is at Computer\HKEY_CURRENT_USER\SOFTWARE\Phantagram\Shining Lore Online

and shows `Resolution bc 6f b3 a8` but this is wrong/bugged, and needs to be changed to one of the following (these are resolutions the config already uses)

`Resolution  | REG_BINARY bytes (little-endian)`

`1920x1080 80 08 38 04`

`640x480 80 02 E0 01`

`720x480 D0 02 E0 01`

`720x576 D0 02 40 02`

`800x600 20 03 58 02`

`1024x768 00 04 00 03`

`1152x864 00 06 60 03`

`1176x664 A8 04 96 02`

`1280x720 00 05 D0 02`

`1280x800 00 05 20 03`

`1336x768 38 05 00 03`

`1440x1080 40 06 38 04`

`1600x900 40 06 80 03`

`1600x1024 40 06 00 04`

`1680x1050 90 06 18 04`

`1440x900 40 06 88 03`

If you're curious as how these numbers are made:

The game expects 4 bytes (DWORD) with this packing:

DWORD = Width + (Height << 16)

Width = lower 16 bits

Height = upper 16 bits

Little-endian storage in registry → low byte first

Example:

800x600 Width = 800 = 0x0320, Height = 600 = 0x0258

Packed = 0x02580320

Little-endian bytes = 20 03 58 02


For refresh rates

`50 Hz 32 00 00 00`
`59 Hz 3B 00 00 00`
`60 Hz 3C 00 00 00`
`100 Hz 64 00 00 00`
`119 Hz 77 00 00 00`
`120 Hz 78 00 00 00`
`144 Hz 90 00 00 00`

It's important that you don't re-open the config file once you edit the reg, as this will send garbage data to the reg.