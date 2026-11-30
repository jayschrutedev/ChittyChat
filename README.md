# Chitty Chat

**Your Twitch chat on your hand in PC VR.** Turn your hand and the chat appears, turn it away and it's gone.
A universal tool for **Quest 3 PC VR on Windows**. It was made for **Meta Horizon Link**, where nothing
like this existed so far, but it works no matter how your Quest is connected to the PC: Link cable,
Air Link, SteamVR, and it should also run with Virtual Desktop.

> 🧪 **Public beta.** Things may still break. Please report bugs (see [Reporting bugs](#reporting-bugs)).

🇩🇪 [Deutsche Anleitung weiter unten](#deutsch)

<!-- SCREENSHOT: Panel an der Hand in Population: One -->

---

## ⚠️ Read this first: anti-cheat and no warranty

Chitty Chat shows the chat inside your game with a small **OpenXR layer** (the "VR module").
While the VR module is switched on, Windows loads it into **every OpenXR game** you start.

- **Anti-cheat software may flag this.** Some games use anti-cheat systems that react to anything
  loaded into the game. This could, in the worst case, lead to a **kick or a ban**.
- I can't test every game and **can't guarantee** that any game will accept Chitty Chat.
- **For games with anti-cheat, switch the VR module off** before you start them:
  Chitty Chat → tab **System** → **VR module: OFF**. The game must be restarted after switching.
- Chitty Chat is provided **as is, without any warranty**. **You use it at your own risk.**
  I'm not liable for bans, lost progress, crashes or other damage.

---

## Features

- **Chat on your hand:** palm, wristwatch or both, or **always visible** like a watch
- **Scroll** by swiping with your other controller, plus a **reading pause** while you look at it
- **Adjust in VR:** grab the panel, move it, and change its width and height with the stick
- **VR menu:** touch the gear on the panel and the settings window opens in VR
- **Emotes**, live status and viewer count
- **Alerts:** follows, channel points, subs, raids, bits
- **Vibration and sound** per event. The sound plays only in the headset, so your stream normally
  doesn't capture it.
- **Metrics panel** (optional): FPS, frame times, frame drops, CPU/GPU/VRAM/RAM
- Colour schemes Blue, Green, Pink and Yellow · English and German
- **Diagnostics** with a "Copy diagnostics" button for support
- **Update hint** when a new version is available on GitHub

## Requirements

- **Windows only:** Windows 10 or 11 (64-bit), administrator rights for the installation
- **Quest 3 connected to your PC.** Every way works: **Meta Horizon Link** (cable or Air Link),
  **SteamVR** and **Virtual Desktop** (Virtual Desktop not tested yet, feedback welcome).
  Other Quest models or PC VR headsets should work too, but are untested.
- A game that uses **OpenXR**. Games that only use OpenVR won't show the panel.
- Tested with **Population: One** (Meta Link and SteamVR) and **Beat Saber**

## Installation

1. Download **`ChittyChat-Setup.exe`** from the [latest release](https://github.com/jayschrutedev/ChittyChat/releases/latest).
2. Run it. Windows may show a blue **"Windows protected your PC"** window (see below).
3. Start Chitty Chat and **log in with Twitch** (tile at the top right): enter the code shown in your
   browser and confirm. **The login is required.** Chitty Chat always shows the chat of **your own
   channel**, so it can't be used to read other people's chats.
4. Chitty Chat connects on its own. You can log out at any time in the Twitch tile.
5. Start your VR game, turn your hand, and there's your chat.

**Keep Chitty Chat running** while you play. If you close it, the chat disappears in VR. It doesn't
keep running in the background.

### "Windows protected your PC" (SmartScreen)

Chitty Chat isn't signed with a paid certificate, so Windows doesn't know it yet.
Click **More info** → **Run anyway**.

You can check the download yourself:
- **SHA-256** of every setup file is listed in the release notes.
  In PowerShell: `Get-FileHash .\ChittyChat-Setup.exe`
- **VirusTotal** scan: linked in the release notes.

### Updating

Chitty Chat tells you when a new version is out. Download the new setup and install it over the old
version. Your settings are kept. If a VR game is running, restart the game afterwards.

## Quick guide

| Setting | What it does |
|---|---|
| **Basic side** | The hand the chat sits on. The other one (off hand) scrolls and grabs. |
| **Palm / Wristwatch / Both** | Which hand movement shows the chat |
| **Always visible** | Panel stays on your hand like a watch and is only hidden from behind |
| **Show delay** | How long you have to look before the chat appears |
| **Angle tolerance** | Higher = more forgiving |
| **Max. hand distance** | How close your hand has to be to your head |
| **Frame drops** (metrics) | Frames the game didn't deliver in time |

**Adjust in VR:** grab the panel with grip or trigger of your other hand. Stick = width/height.
While adjusting, **game controls are paused** (your hands still move). Finish with **Done** or the
green check mark on the panel.

**Meta Link menu open?** Close it with the Meta button first. While it's open, the game (and
Chitty Chat) can't use the controllers.

**SteamVR with your own controller bindings:** you may have to add Chitty Chat's actions (grip,
stick, trigger, vibration) to your binding by hand. The default "Oculus Touch" binding works out of
the box.

## Reporting bugs

1. Chitty Chat → tab **System** → **Copy diagnostics**. It contains no password or token, and your
   Windows user name is replaced.
2. Open an [issue](https://github.com/jayschrutedev/ChittyChat/issues) or send an e-mail to **jayschrutedev@gmail.com**.
   Paste the diagnostics and describe what happened and in which game.

Log files are in `%APPDATA%\ChittyChat\`.

## Privacy

Chitty Chat only connects to:
- **Twitch** for login, chat, alerts, live status and emote images
- **BTTV** (betterttv.net) and **7TV** (7tv.io / 7tv.app) to load the channel's extra emotes
- **GitHub** for the update check

No tracking, no analytics, nothing is sent to me. Your Twitch login is stored **encrypted** on your
PC only, and "Log out" deletes it.

## Uninstall

Windows Settings → Apps → **Chitty Chat** → Uninstall. This also removes the VR module.
Your settings stay in `%APPDATA%\ChittyChat\` and can be deleted by hand.

## Third-party licences

Chitty Chat uses open-source components (Python, Pillow, websocket-client, PyInstaller, OpenXR).
Their licence texts are in **`THIRD_PARTY_LICENSES.txt`** in the program folder.

---

© 2026 Jay Schrute. All rights reserved. Free to use during the beta. No redistribution.
Twitch is a trademark of Twitch Interactive, Inc. Meta, Quest and Horizon are trademarks of Meta
Platforms, Inc. Chitty Chat isn't affiliated with Twitch or Meta.

---

<a id="deutsch"></a>
# 🇩🇪 Deutsch

**Dein Twitch-Chat an der Hand in PC-VR.** Dreh die Hand, und der Chat erscheint. Dreh sie weg, und er
ist wieder weg. Ein universelles Tool für **Quest 3 PC-VR unter Windows**. Entwickelt wurde es für
**Meta Horizon Link**, wo es so etwas bisher nicht gab. Es läuft aber egal, wie deine Quest mit dem PC
verbunden ist: Link-Kabel, Air Link, SteamVR, und auch mit Virtual Desktop sollte es laufen.

> 🧪 **Öffentliche Beta.** Es kann noch etwas haken. Bitte Fehler melden (siehe unten).

## ⚠️ Bitte zuerst lesen: Anti-Cheat und keine Garantie

Chitty Chat blendet den Chat über eine kleine **OpenXR-Erweiterung** (das „VR-Modul“) im Spiel ein.
Solange das VR-Modul eingeschaltet ist, lädt Windows es in **jedes OpenXR-Spiel**.

- **Anti-Cheat-Software kann darauf anspringen.** Manche Spiele reagieren auf alles, was ins Spiel
  geladen wird. Im schlimmsten Fall droht ein **Kick oder Bann**.
- Ich kann nicht jedes Spiel testen und **keine Garantie** geben, dass ein Spiel Chitty Chat akzeptiert.
- **Bei Spielen mit Anti-Cheat das VR-Modul vorher ausschalten:** Chitty Chat → Reiter **System** →
  **VR-Modul: AUS**. Danach das Spiel neu starten.
- Chitty Chat wird **ohne Gewähr** bereitgestellt. **Die Nutzung erfolgt auf eigene Gefahr.**
  Für Banns, verlorenen Spielfortschritt, Abstürze oder sonstige Schäden übernehme ich keine Haftung.

## Was es kann

- **Chat an der Hand:** Handfläche, Armbanduhr, beides oder **dauerhaft sichtbar** wie eine Uhr
- **Scrollen** per Wischen mit dem anderen Controller, **Lese-Pause**, solange du hinschaust
- **In VR einstellen:** Panel greifen, verschieben und per Stick Breite und Höhe ändern
- **VR-Menü:** Zahnrad am Panel berühren, und das Einstellungsfenster öffnet sich in VR
- **Emotes**, Live-Status und Zuschauerzahl
- **Alerts:** Follows, Kanalpunkte, Subs, Raids, Bits
- **Vibration und Ton** je Ereignis. Der Ton kommt nur in der Brille, dein Stream nimmt ihn normalerweise
  nicht auf.
- **Metrik-Panel** (optional): FPS, Bildzeiten, Framedrops, CPU/GPU/VRAM/RAM
- Farbschemata Blau, Grün, Pink und Gelb · Deutsch und Englisch
- **Diagnose** mit „Diagnose kopieren“ für den Support
- **Update-Hinweis**, sobald eine neue Version auf GitHub ist

## Voraussetzungen

- **Nur Windows:** Windows 10 oder 11 (64 Bit), Administratorrechte für die Installation
- **Quest 3 am PC.** Jede Verbindungsart geht: **Meta Horizon Link** (Kabel oder Air Link),
  **SteamVR** und **Virtual Desktop** (Virtual Desktop noch ungetestet, Rückmeldung willkommen).
  Andere Quest-Modelle oder PC-VR-Brillen sollten auch gehen, sind aber nicht getestet.
- Ein Spiel mit **OpenXR**. Spiele, die nur OpenVR nutzen, zeigen das Panel nicht.
- Getestet mit **Population: One** (Meta Link und SteamVR) und **Beat Saber**

## Installation

1. **`ChittyChat-Setup.exe`** vom [neuesten Release](https://github.com/jayschrutedev/ChittyChat/releases/latest) herunterladen.
2. Ausführen. Windows zeigt eventuell ein blaues Fenster **„Der Computer wurde durch Windows geschützt“**.
   Dann auf **Weitere Informationen** → **Trotzdem ausführen** klicken. Chitty Chat hat kein
   kostenpflichtiges Zertifikat, deshalb kennt Windows es noch nicht.
3. Chitty Chat starten und **mit Twitch anmelden** (Kachel oben rechts): den angezeigten Code im Browser
   eingeben und bestätigen. **Die Anmeldung ist Pflicht.** Chitty Chat zeigt immer den Chat deines
   **eigenen Kanals**. Fremde Chats lassen sich damit nicht mitlesen.
4. Chitty Chat verbindet sich danach von selbst. Abmelden geht jederzeit über die Twitch-Kachel.
5. VR-Spiel starten, Hand drehen, und da ist dein Chat.

**Chitty Chat muss laufen**, während du spielst. Schließt du es, verschwindet der Chat in VR. Es läuft
nicht im Hintergrund weiter.

**Download prüfen:** Die SHA-256-Prüfsumme und ein VirusTotal-Link stehen in den Release-Notizen.
In PowerShell: `Get-FileHash .\ChittyChat-Setup.exe`

**Update:** Chitty Chat zeigt an, wenn es eine neue Version gibt. Neues Setup herunterladen und einfach
drüber installieren. Die Einstellungen bleiben erhalten. Läuft gerade ein VR-Spiel, starte es danach neu.

## Kurzanleitung

| Einstellung | Bedeutung |
|---|---|
| **Basis Seite** | Die Hand mit dem Chat. Die andere (Offhand) scrollt und greift. |
| **Handfläche / Armbanduhr / Beide** | Mit welcher Bewegung der Chat erscheint |
| **Dauerhaft sichtbar** | Panel bleibt an der Hand wie eine Uhr, nur von hinten unsichtbar |
| **Verzögerung** | So lange musst du hinschauen, bis der Chat erscheint |
| **Winkel-Toleranz** | Höher = großzügiger |
| **Max. Abstand Hand** | Wie nah die Hand am Kopf sein muss |
| **Framedrops** (Metrik) | Bilder, die das Spiel nicht rechtzeitig geliefert hat |

**In VR einstellen:** Panel mit Griff oder Trigger der anderen Hand greifen, Stick = Breite/Höhe.
Solange das läuft, ist die **Spiel-Steuerung pausiert** (die Hände bewegen sich weiter). Beenden mit
**Fertig** oder dem grünen Haken am Panel.

**Link-Menü offen?** Erst mit der Meta-Taste schließen. Solange es offen ist, kommen Spiel und
Chitty Chat nicht an die Controller.

**SteamVR mit eigener Controller-Belegung:** Die Aktionen von Chitty Chat (Griff, Stick, Trigger,
Vibration) musst du eventuell von Hand in deine Belegung eintragen. Mit der Standard-Belegung
„Oculus Touch“ geht alles ohne Zutun.

## Fehler melden

1. Chitty Chat → Reiter **System** → **Diagnose kopieren**. Darin stehen kein Passwort und kein Token,
   und dein Windows-Benutzername ist ersetzt.
2. Ein [Issue](https://github.com/jayschrutedev/ChittyChat/issues) eröffnen oder eine Mail an **jayschrutedev@gmail.com** schicken. Diagnose
   einfügen und beschreiben, was in welchem Spiel passiert ist.

Die Logdateien liegen in `%APPDATA%\ChittyChat\`.

## Datenschutz

Chitty Chat verbindet sich nur mit:
- **Twitch** für Anmeldung, Chat, Alerts, Live-Status und Emote-Bilder
- **BTTV** (betterttv.net) und **7TV** (7tv.io / 7tv.app), um die zusätzlichen Emotes des Kanals zu laden
- **GitHub** für die Update-Prüfung

Kein Tracking, keine Statistiken, es wird nichts an mich geschickt. Deine Twitch-Anmeldung wird
**verschlüsselt** nur auf deinem PC gespeichert. „Abmelden“ löscht sie.

## Deinstallieren

Windows-Einstellungen → Apps → **Chitty Chat** → Deinstallieren. Das VR-Modul wird dabei mit entfernt.
Die Einstellungen bleiben in `%APPDATA%\ChittyChat\` und können von Hand gelöscht werden.

## Lizenzen von Drittanbietern

Chitty Chat nutzt Open-Source-Bestandteile (Python, Pillow, websocket-client, PyInstaller, OpenXR).
Deren Lizenztexte stehen in **`THIRD_PARTY_LICENSES.txt`** im Programmordner.

---

© 2026 Jay Schrute. Alle Rechte vorbehalten. Während der Beta kostenlos nutzbar. Weitergabe nicht
gestattet. Twitch ist eine Marke von Twitch Interactive, Inc. Meta, Quest und Horizon sind Marken von
Meta Platforms, Inc. Chitty Chat steht in keiner Verbindung zu Twitch oder Meta.
