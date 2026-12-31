<p align="center"><img src="bilder/icon.png" width="128" height="128" alt="Chitty Chat icon"></p>

<h1 align="center">Chitty Chat</h1>

**PCVR overlay tool for your Twitch chat – on your hand or fixed in the room.** Turn your hand and the chat appears, turn
it away and it's gone. Or place it next to you like a second monitor.

Built for **Quest and Meta Link PCVR on Windows**, where nothing like this existed so far.
It also works with **SteamVR** and **Virtual Desktop** (VDXR or SteamVR).

Tested with Quest 3. It should work with any other headset
on Windows PCVR in OpenXR games. **Testers wanted!**

> 🧪 **Public beta.** Things may still break. Please report bugs (see [Reporting bugs](#reporting-bugs)).

**⬇️ [Download the latest version](https://github.com/jayschrutedev/ChittyChat/releases/latest)** (the green
"Code" button only contains this page, not the program).

**▶️ [Watch the video tutorial on YouTube](https://www.youtube.com/watch?v=EmDWifB9-XI)**


**Chat, metrics and TTS – all inside VR in one tool**

<img src="bilder/uebersicht.jpg" width="640" alt="Chat on the left hand, VR menu in the middle, metrics panel on the right hand in Population: One">

---

## Features

- **Chat on your hand:** show it with a gesture (**show palm** or **check wrist**) or keep it **always visible**
- **Fixed in the room:** pull a panel off your hand and leave it where you want it, while buttons stay on your palm
- **Buttons on the panel**: aim with a pointer ray from your other hand and click: VR menu, adjust position, clip
- **Twitch clips from VR:** one button creates a clip of your stream (optional)
- **Scroll** by swiping with your other controller, plus a **reading pause** while you look at it
- **Adjust in VR:** grab a panel, move it to your palm, your wrist, your other hand or into the room
- **VR menu:** the whole settings window right in VR
- **Lurk mode:** read any Twitch channel's chat, e.g. a streamer buddy's – even without logging in
- **Text-to-Speech:** your chat read out loud, offline on your PC, with 8 natural voices and your own
  **Friendlist** (voice, pitch, speed and nickname per chatter)
- **Emotes** (Twitch, BTTV, 7TV), **Alerts**, **clock and timestamps** (12 h or 24 h), live status and viewer count
- **Notifications by vibration and sound**, separately for chat and metrics: pattern (double or long),
  strength, sound, volume, and even **your own sound** (WAV)
- **Metrics panel** (optional): FPS with a traffic light (stable / tight / half rate – likely ASW), 1% low,
  framedrops, headroom, CPU and GPU render time, frame-time graph, CPU/max core/GPU/VRAM/RAM/upload and
  which part is the **bottleneck**. On your hand, fixed in the room or **docked to the chat**.
- Both panels can be switched off separately (e.g. notifications only)
- Colour schemes Blue, Green, Pink and Yellow · English and German available
- **Support package:** one click creates a small ZIP for bug reports, without your login or user name
- **One-click updates:** downloaded and checked in the background, installed with one click

<table>
<tr>
<td width="50%" align="center"><b>Turn your hand away – clear view when aiming</b></td>
<td width="50%" align="center"><b>Grab it, move it, resize it – right in VR</b></td>
</tr>
<tr>
<td><img src="bilder/zielen.jpg" alt="Aiming in Population: One without a chat window in the way"></td>
<td><img src="bilder/einstellen.jpg" alt="Chat panel on the palm in adjust mode"></td>
</tr>
</table>

## Requirements

- **Windows only:** Windows 10 or 11 (64-bit), administrator rights for the installation
- **Tested with Quest 3:** **Meta Horizon Link** (cable and Air Link), **SteamVR** and **Virtual Desktop** (via SteamVR and VDXR).
- **Other headsets:** Quest 2, 3S and Pro should work the same way. Via SteamVR, **Index / Bigscreen Beyond,
  Steam Frame (PCVR), Pico, PSVR2 and Vive** should work too – **testers wanted!**
  With controllers other than Quest's, the panels may sit a bit crooked at first: fix it with *Adjust in VR*.
- A game that uses **OpenXR**. Games that only use OpenVR won't show the panels.
- Successfully tested with **Population: One** and **Beat Saber**.

## ⚠️ Be aware

Chitty Chat shows the chat inside your game with a small **OpenXR layer** (the "VR module").
While the VR module is switched on, Windows loads it into **every OpenXR game** you start.

- **Anti-cheat software may flag this.** Some games use anti-cheat systems that react to anything
  loaded into the game. This could, in the worst case, lead to a **kick or a ban**.
- Some anti-cheat systems simply block the VR module. Example: in **Forefront** (Easy Anti-Cheat) the game runs
  normally, but no panels appear.
- I can't test every game and **can't guarantee** that any game will accept Chitty Chat.
- **For games with anti-cheat, switch the VR module off** before you start them:
  Chitty Chat → tab **System** → **VR module: OFF**. The game must be restarted after switching.
- Chitty Chat is provided **as is, without any warranty**. **You use it at your own risk.**
  I'm not liable for bans, lost progress, crashes or other damage.


## Installation

1. Download **`ChittyChat-Setup.exe`** from the [latest release](https://github.com/jayschrutedev/ChittyChat/releases/latest).
2. Run it. Windows may show a blue **"Windows protected your PC"** window (see below).
3. Start Chitty Chat and **log in with Twitch** (tile at the top right): enter the code shown in your
   browser and confirm. Then Chitty Chat shows the chat of **your own channel**, with alerts, live status and clips.
   **No Twitch account?** Use **Lurk mode** instead (see [Lurk mode](#lurk-mode)): it shows the chat of any
   channel, but only the chat.
4. Chitty Chat connects on its own. You can log out at any time in the Twitch tile.
5. Start your VR game, turn your hand, and there's your chat.

**Keep Chitty Chat running** while you play. If you close it, the chat disappears in VR. It doesn't
keep running in the background. **The panels only appear while a VR game is running** – not in the Meta
Link home or menu.

### "Windows protected your PC" (SmartScreen)

Chitty Chat isn't signed with a paid certificate, so Windows doesn't know it yet.
Click **More info** → **Run anyway**.

You can check the download yourself:
- **SHA-256** of every setup file is listed in the release notes (GitHub shows it next to the file, too).
  In PowerShell: `Get-FileHash .\ChittyChat-Setup.exe`
- **VirusTotal** scan: linked in the release notes.

### Updating

Chitty Chat downloads a new version in the background and checks it (SHA-256). Then the bar at the bottom shows
**"Update X.Y.Z ready – Install now / Later"**. Click **Install now**: Windows asks once for administrator rights,
Chitty Chat installs the update and starts again. Your settings are kept.

**Coming from 0.3.0 or 0.3.1:** you'll see **"Version X.Y.Z available – Download"** instead. Download the setup and
install it over the old version.

**Restart a running VR game** after an update, because the VR module is loaded when the game starts.


_ _ _ _ _

## User's guide

**▶️ Prefer a video? [Watch the tutorial on YouTube](https://www.youtube.com/watch?v=EmDWifB9-XI)**

The settings window has the tabs **VR Panels · Chat & Clips · Notifications · Text-to-Speech · System · Help**.
Everything in it is also available in VR through the VR menu.

### Where a panel sits: "Hand" and "Position"

Each panel (chat and metrics) has its own settings in the **VR Panels** tab:

- **Hand:** left or right.
- **Position:**

| Position | What it means |
|---|---|
| **Palm** | The panel sits on the palm side of your hand. |
| **Wrist** | The panel sits on your wrist, like a watch. |
| **Fixed in room** | The panel stays at one spot in your real room, like a second monitor. It's always visible. |
| **Docked to chat** | Metrics only: the metrics panel sits right at an edge of the chat and appears together with it. |

The exact spot is up to you: set it with *Adjust in VR*. If the metrics panel is on the same hand as the chat, it
automatically takes the position the chat doesn't use.

### When it appears: "Show panel"

For panels on your hand:

- **Gesture** – the panel appears when you need it. With *Palm*: turn your palm towards your face. With *Wrist*: look
  at your wrist like at a watch.
- **Always** – the panel stays visible all the time.

Panels fixed in the room are always visible.

### Buttons on the panel

Aim with the **ray of your other hand**, **look at the button** and **pull the trigger**. A button only reacts while
you're looking at it, so you don't press anything by accident while shooting. When you click a button, the trigger
doesn't go to the game.

- **Gear** – opens the VR menu
- **Four arrows** – *Adjust in VR* (while adjusting, the same button becomes a **check mark** to finish)
- **Re-pose** (circular arrow) – brings panels that are fixed in the room back in front of you
- **Camera** – creates a Twitch clip (only if the clip button is switched on)

The buttons sit in one line at the chat panel. If the chat is switched off, they move to the metrics panel. As soon as
a panel is **fixed in the room**, the buttons (gear, Re-pose, clip) also appear in the **palm of the chat panel's hand**
(or on a panel that sits on that palm).

### Adjust in VR

Start with the four-arrow button or *Adjust in VR* in the window. **Game controls are paused** while adjusting
(your hands still move).

- **Grab** a panel with the grip or trigger of your other hand and move it.
- **Size:** while holding it, or just **pointing at it**, the stick changes width and height.
- A **label** above the panel shows where it goes when you let go, with a short tick in the controller:
  **→ Palm side**, **→ Wrist side**, **→ Other hand**, **→ Fixed in room**, **→ Docked**.
  - Close to the hand it's on: the side of the hand is detected (palm or wrist).
  - Pulled a bit further: it moves to the **other hand**.
  - Pulled far away: it becomes **fixed in the room** and hangs on the ray of your hand. Move the stick forward or back
    to push it further away or pull it closer.
  - Pull a room panel close to a hand: it snaps back onto that hand.
  - Metrics panel close to an edge of the chat: it docks there.
- Finish with the buttons below the **instruction board** ("Keep position – back to the settings" / "… back to the
  game"), the **check mark** on the panel or **Done** in the window.

Positions on the hand are always relative to your controller: the panel moves with your hand, even if you place it
further away. **Default** (under *Quick positioning*, next to *Adjust in VR*) puts both panels back to their default spot
and size (asks first).

### Panels off

In the **VR Panels** tab you can switch the chat panel and the metrics panel off separately. If the chat panel is off,
its sound and vibration go off too – the **Notifications** tab then offers to turn them on without a panel
(notifications only). If both panels are off, only the gear is left in VR: show the palm of the chat panel's hand and
it appears, so you can still open the VR menu.

## Clips

Create a Twitch clip of your stream without leaving VR.

1. Tab **Chat & Clips** → switch on **Clip button on panel** and choose the **length** (15, 30 or 60 seconds).
2. The first time, Chitty Chat asks you to **sign in to Twitch once more** (same code as the first login), so it's
   allowed to create clips. Nothing needs to be set up on Twitch itself.
3. In VR, aim at the **camera button** and pull the trigger. The panel shows when the clip is done.

- Clips only work **while you're live**. Offline, the panel shows **"You're offline"**.
- The clip is saved in your Twitch account under **Clips**. Its title is the **stream date and a number**,
  e.g. `2026-12-07 #1` (German: `07.12.2026 #1`).
- After each try, the clip button waits about **10 seconds** ("Clip already in progress"), so you can't create two clips
  by accident.
- **Last clip** in the *Chat & Clips* tab shows the time of your latest clip with a link to open it.
- No clip button in Lurk mode: clips only work in your own channel.

## Lurk mode

Read the chat of **any Twitch channel** in VR, e.g. while you play with a streamer buddy. Works **without a Twitch
account**, too.

1. Click the **Twitch tile** at the top right. In its menu, choose **Lurk-Mode** and enter the channel name.
2. The tile turns orange (**Lurk-Mode · #channel**) and the panel shows **LURK · #channel** at the top.
3. Back to your own chat: choose **My channel** in the same menu (only when you're logged in).

The channel name is kept for next time. In Lurk mode you get the chat with emotes, reading pause, sound and vibration.
Alerts and clips only work in your own channel. Live status and viewer count need a Twitch login.
If you go live while you're in Lurk mode, Chitty Chat tells you ("You're live – you're reading #channel") but
**doesn't switch** on its own.

## Notifications

Tab **Notifications**. At the top you choose the **Output** (sound device) for all sounds.
**Chat** and **Metrics** each have their own settings:

- **Vibration** on/off · **Double** or **Long** · **Strength** 10–100 % · Test
- **Sound** on/off · sound (Pop, Marimba, Bubbles, Crystal or **Own sound …**) · **Volume** · Test

**Own sound:** choose an uncompressed **WAV** file. Chitty Chat copies it (so it keeps working if you
delete the original) and cuts it to about 3 seconds. Picking the file only works on the PC; in VR you
can then select and test it like the others.

For the chat you also choose **when** to notify (all messages or only mentions, follows, subs …) and
can set a **cooldown** and **no notification while you're looking at the panel**.
The metrics warning is **off by default**. When switched on, it goes off when FPS stays clearly below your
refresh rate for 5 seconds (at most every 30 s).

**Tip:** In fast games your weapon hand vibrates all the time, so you may not feel a vibration there.
Use a sound for the metrics warning, or put the metrics panel on your chat hand.

**Sound and your stream:** choose your headset as output. Then the sounds normally don't end up in your stream.

## Text-to-Speech

Tab **Text-to-Speech**, **off by default**. Chitty Chat reads your chat out loud – **offline on your PC**, nothing is
sent anywhere. While it's on, it uses about **1 GB of RAM**.

- **Output:** the sound device for the voice only (default: Automatic = your headset). Notification sounds keep their own.
- **Voice:** **Different per chatter** (default) gives every chatter their own voice that never changes, or pick one of
  the **8 voices** for everyone. **Volume**, **Speed** and **Test**.
- **Read names** ("Jay says: …"), **Read my own messages** (off by default), **Shorten long messages** and
  **Shorten repeated letters** ("hiiiiii" → "hii").
- **Don't read (names):** comma-separated names, pre-filled with common bots (Nightbot, StreamElements, Streamlabs …).
- Commands (`!`), emote-only messages and other scripts are skipped, links are read as "link". At most 3 messages wait;
  when more come in, the oldest waiting one is dropped. Alerts go first.

**Friendlist …** gives single chatters their own **voice**, **pitch** and **speed**, plus an optional **nickname** that
is read instead of their Twitch name. It always applies, whatever is selected under *Voice*. Changes are saved at once.

**Read alerts** (only with your Twitch login, in your own channel): channel points, subs/resubs and bits (on by default),
follows and raids (off by default), with the message. Gift subs are announced once.

**Language:** English only.

**Text-to-Speech and your stream:** the voice comes from the app **"Chitty Chat"**, together with the notification
sounds. In OBS add an *Application Audio Capture* for Chitty Chat if you want it in the stream, or choose your headset
as output to keep it out.

## Quick guide

| Setting | What it does |
|---|---|
| **Hand** (left/right) | The hand the panel sits on. The chat panel's hand also holds the palm buttons. The other hand aims, scrolls and grabs. |
| **Position** | Palm · Wrist · Fixed in room · Docked to chat (metrics only) |
| **Show panel** | Gesture · Always (panels fixed in the room are always visible) |
| **Show delay** | How long you have to look before the panel appears |
| **Angle tolerance** | Higher = more forgiving |
| **Text-to-Speech** | Own tab: reads the chat out loud (off by default). *Friendlist* for voices per chatter |
| **Clock / Timestamps** | Tab *Chat & Clips*: clock in the panel and a small time in front of every message (both on by default) |
| **Time format** | Auto (like Windows) · 24 h · 12 h – for clock and timestamps |
| **Colour scheme** | Tab *System*: Blue, Green, Pink or Yellow |
| **Framedrops** (metrics) | Frames the game didn't deliver in time |
| **Headroom** (metrics) | Time left per frame. Small or negative = the game is at its limit. |
| **Default** (Position) | Puts chat and metrics panel back to their default spot and size (asks first) |

## Troubleshooting

| Problem | Solution |
|---|---|
| **No panels in VR** | The panels only appear **while a VR game is running**, not in the Meta Link home or menu. Only OpenXR games are supported. Is the VR module ON (tab System)? Are the panels switched on (tab VR Panels)? |
| **No panels in one particular game** | The game may only use OpenVR, or its anti-cheat blocks the VR module (e.g. Forefront with Easy Anti-Cheat). |
| **Chat disappeared in VR** | Chitty Chat must keep running. Closing it ends the chat in VR. |
| **New version installed, nothing changed in the game** | Restart the game. The VR module is loaded when the game starts. |
| **A button on the panel doesn't react** | Aim with the ray of your **other** hand, **look at the button** and pull the trigger. |
| **A panel fixed in the room is out of sight** | Press **Re-pose** in the palm of your free hand – it brings the panel back in front of you. Or *Default*. |
| **Panels sit crooked (controllers other than Quest)** | Use *Adjust in VR* to place them where you like. |
| **Clip button: "You're offline"** | Clips only work while you're live on Twitch. |
| **No clip button / no alerts** | You're in Lurk mode: they only work in your own channel. Switch back with **My channel** in the Twitch tile. |
| **Clip button doesn't appear / asks for a login** | Switch it on in tab *Chat & Clips* and sign in to Twitch once more when asked. |
| **The dot in the VR menu flickers or disappears** | Don't pull the window too close, aim from a bit of distance. Over the title bar and the corner the dot is hidden on purpose. |
| **My hand seems to be behind the VR menu** | Normal: the window is always drawn on top of the game. |
| **Test vibration doesn't come** | The Link menu is open (Meta button). Vibration waits until it's closed. Vibration only works while a game with Chitty Chat is running. |
| **Vibration too weak** | Check **Strength** (100 % is the maximum) or choose **Long**. If the game vibrates the same hand, it can drown ours out. |
| **I don't notice the metrics warning** | It's off by default: switch it on in tab Notifications. Use the sound, or put the metrics panel on your chat hand. |
| **SteamVR with your own controller bindings: can't grab or show the panel** | Add Chitty Chat's actions (grip, stick, trigger, vibration) to your binding. The default "Oculus Touch" binding works out of the box. |
| **Meta Link menu open, controllers don't react** | Close it with the Meta button first. While it's open, the game (and Chitty Chat) can't use the controllers. |
| **Text-to-Speech: no voice** | Is it switched on? Check the **Output** in tab Text-to-Speech and press **Test**. With *Automatic*, the voice goes to your headset even when it isn't on your head. |
| **Windows warns during installation** | See [SmartScreen](#windows-protected-your-pc-smartscreen) above. |

Didn't help? → [Reporting bugs](#reporting-bugs).

## Reporting bugs

1. Chitty Chat → tab **System** → **Create support package**. A ZIP file appears on your desktop.
2. Open an [issue](https://github.com/jayschrutedev/ChittyChat/issues) or send an e-mail to **jayschrutedev@gmail.com**.
   Attach the ZIP and describe what happened, in which game and roughly when.

**What's in the support package:** the diagnostics (Windows, PC, headset, controllers, settings), the last log files
and the panel positions. **Not** in it: your Twitch login, the Client ID or your own sound files. Your
Windows user name is replaced. The file name contains your **ID** (e.g. `CC-7F3K`, shown in tab System)
and your Twitch login name, so I can match several reports. The package stays on your PC until you send it.

Log files are in `%APPDATA%\ChittyChat\Logs\`.

## Privacy

Chitty Chat only connects to:
- **Twitch** for login, chat, alerts, live status, emote images and – only if you switch on the clip button –
  creating clips (permission `clips:edit`). In **Lurk mode without login**, Chitty Chat only reads the public chat
  of that channel, without any account.
- **BTTV** (betterttv.net) and **7TV** (7tv.io / 7tv.app) to load the channel's extra emotes
- **GitHub** for the update check and downloading updates

**Text-to-Speech** runs completely on your PC. Your chat is never sent to a voice service.

No tracking, no analytics, nothing is sent to me automatically. Your Twitch login is stored **encrypted**
on your PC only, and "Log out" deletes it. The ID (`CC-…`) is a random code that says nothing about you.

## Uninstall

Windows Settings → Apps → **Chitty Chat** → Uninstall. This also removes the VR module.
Your settings stay in `%APPDATA%\ChittyChat\` and can be deleted by hand.

## Third-party licences

Chitty Chat uses open-source components (Python, Pillow, websocket-client, PyInstaller, OpenXR) and, for
Text-to-Speech, the **Kokoro-82M** voice model, ONNX Runtime, NumPy, CMUdict and g2p_en.
Their licence texts are in **`THIRD_PARTY_LICENSES.txt`** in the program folder.

---

© 2026 Jay Schrute. All rights reserved. Free to use during the beta. No redistribution.
Twitch is a trademark of Twitch Interactive, Inc. Meta, Quest and Horizon are trademarks of Meta
Platforms, Inc. Chitty Chat isn't affiliated with Twitch or Meta.


