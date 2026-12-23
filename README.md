# Cave Story for Zeebo

Unofficial Cave Story port for the Zeebo console, based on CSE2, by Moon Sarito.

**Download:** see the **Releases** page (English and Brazilian Portuguese).

## The story behind this port

For those who don't know, the Zeebo is a very rare Brazilian console made by TecToy, with help from Qualcomm and later Zeebo Inc. It was released in Brazil, Mexico and, in a limited way, India, with a China launch also planned. It was a gift from my father and played a major role in my childhood.

When I was a kid, I used to download the Cave Story demo on the Wii and play it over and over. Some time later I finally got the full version, and then the 3DS one, which is where I beat the game for the first time. It has stayed in my memory ever since. That's why I wanted to try porting it to the console that defined so much of my youth. I know the Zeebo was a complete failure, but I wanted to show some love to such an important part of my childhood.

The biggest challenge is that there's very little documentation for the Zeebo. It was a massive headache to track down the Zeebo SDK and adapt CSE2 to BREW, the console's operating system. The development environment was old-school: the Zeebo SDK and BREW 4.0.2 on a Windows XP virtual machine (VirtualBox). At first, the game ran at half speed, the audio stuttered and the gamepad didn't work properly, so it took a long time to polish and test everything.

Now the game is fully playable from start to finish. It was tested on the SDK simulator (with the Zeebo GEC device), on the Zeebx emulator v0.8.0 and on three real Brazilian Zeebo consoles, and none of them showed crashes or bugs. It also works with ZeeLoader, an app that loads Zeebo games from the SD card.

There are two releases: English, and Brazilian Portuguese using the translation by Alex "Foffano", which is fitting, given how much the Zeebo is tied to Brazil.

## Performance

Because of limitations in the Zeebo SDK and BREW simulator I had installed, which didn't support OpenGL ES, the game doesn't use OpenGL ES 1.0 like most Zeebo ports do. It's rendered in software, so it barely uses the full potential of the Zeebo's GPU (ATI Imageon / Qualcomm Adreno 130). Performance isn't as good as it could be, but the game is fully playable on both the Zeebo and Zeebx. I intend to add OpenGL ES support in the future (which would probably let me reach a locked 50 fps, the maximum of CSE2), but not anytime soon.

## Frame modes (short version: play on AUTO)

The port has three performance modes: AUTO, PERF (performance, 50 fps) and EST (stable, 25 fps).

- On real hardware, AUTO is recommended, as it aims for the highest framerate the console can reach. EST (25 fps) is the most stable on the Zeebo and reduces screen tearing. PERF ended up having the opposite effect on the Zeebo and needs more work.
- On Zeebx, AUTO already runs at the maximum the CSE2 engine supports (as far as your machine allows), so there's no need for EST or PERF.

## How to play
- Zeebx: put the game folder, with its `mod` and `mif` folders, in the same folder as your other Zeebo games.
- Real Zeebo: you need an unlocked console to install the game.
- The Z-Wheel files are only needed if you want the game to appear in the Zeebo's original menu, under "Jogar" (Play), with its 3D animation. You don't need them to play on an unlocked Zeebo through ZeeLoader or the BREW menu (AppMgr). I recommend using the Z-Wheel Studios manager so you don't mess up your current Z-Wheel. Ask in the Telegram group below for the files.
- Just an extra: ZL + 4 on the Zeebo (ZL + 3 on Zeebx) opens a diagnostic screen. Playing with it open isn't recommended, since it is rendered in-game by the engine and costs framerate on the Zeebo.

## Thanks

Thanks to Layo and Pedro from the Hardwarelandia channel for testing on their Zeebos, to Kaio from the Zeebx Team, and to Alan for testing on ZeeLoader.

Special thanks to the members of Big N Furries, such as Fens, Giuseppe (MBJ) and Dianna Ruby (Shadow), for motivating me to stick with this port, however much of a headache dealing with BREW can be.

For more information, join the Zeebo Eterno group on Telegram: https://t.me/+CV4VWbrEUhgyNzMx

## Final words

I wanted to share Cave Story running on one of the most ironic consoles out there. It may not have been the most powerful, it didn't sell particularly well and its game library wasn't exactly impressive, but it holds a special place in my memory. Being able to bring a game that also shaped my life to this platform means a great deal to me.

## Credits

- Cave Story: Daisuke "Pixel" Amaya
- CSE2: Clownacy and contributors
- PT-BR translation: Alex "Foffano"

Fan project, not affiliated with Pixel, Nicalis or Zeebo.
