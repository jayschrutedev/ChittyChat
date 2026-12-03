# Chitty Chat

**Your Twitch chat on your hand in PC VR.** Turn your hand and the chat appears, turn it away and it's gone.
A universal tool for **Quest 3 PC VR on Windows**. It was made for **Meta Horizon Link**, where nothing
like this existed so far, but it works no matter how your Quest is connected to the PC: Link cable,
SteamVR or Virtual Desktop (Air Link should work too, but hasn't been tested yet).

> 🧪 **Public beta.** Things may still break. Please report bugs (see [Reporting bugs](#reporting-bugs)).

**⬇️ [Download the latest version](https://github.com/jayschrutedev/ChittyChat/releases/latest)** (the green
"Code" button only contains this page, not the program).

🇩🇪 [Deutsche Anleitung weiter unten](#deutsch)

**Chat, metrics and settings – all inside VR**

<img src="bilder/uebersicht.jpg" width="640" alt="Chat on the left hand, VR menu in the middle, metrics panel on the right hand in Population: One">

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

- **Chat on your hand:** show it with a gesture (**show palm** or **check wrist**), or keep it **always visible**
- **Scroll** by swiping with your other controller, plus a **reading pause** while you look at it
- **Adjust in VR:** grab the panel, move it, and change its width and height with the stick
- **VR menu:** touch the gear on the panel and the settings window opens in VR
- **Emotes** (Twitch, BTTV, 7TV), **timestamps**, live status and viewer count
- **Hebrew and Arabic** messages are shown right-to-left, like on Twitch
- **Alerts:** follows, channel points, subs, raids, bits
- **Notifications by vibration and sound**, separately for chat and metrics: pattern (double or long),
  strength, sound, volume, and even **your own sound** (WAV)
- **Metrics panel** (optional): FPS with a traffic light (stable / tight / half rate – likely ASW), 1% low,
  framedrops, headroom, CPU and GPU render time, frame-time graph, CPU/max core/GPU/VRAM/RAM/upload and
  which part is the **bottleneck**. Optional warning when performance stays low.
- Colour schemes Blue, Green, Pink and Yellow · English and German
- **Support package:** one click creates a small ZIP for bug reports, without your login or user name
- **One-click updates** (from 0.3.2 on): downloaded and checked in the background, installed with one click
- **"?" info boxes** next to the trickier settings explain them right in the window, also in VR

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
- **Quest 3 connected to your PC:** **Meta Horizon Link** (cable), **SteamVR** and **Virtual Desktop** (via SteamVR)
  are tested. **Air Link** and Virtual Desktop's own runtime **VDXR** should work too, but haven't been tested yet.
  Other Quest models or PC VR headsets should work too, but are untested.
- A game that uses **OpenXR**. Games that only use OpenVR won't show the panel.
- Tested with **Population: One** (Meta Link, SteamVR, SteamVR + Virtual Desktop) and **Beat Saber**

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
- **SHA-256** of every setup file is listed in the release notes (GitHub shows it next to the file, too).
  In PowerShell: `Get-FileHash .\ChittyChat-Setup.exe`
- **VirusTotal** scan: linked in the release notes.

### Updating

**From 0.3.2 on:** Chitty Chat downloads a new version in the background and checks it (SHA-256). Then the bar
at the bottom shows **"Update X.Y.Z ready – Install now / Later"**. Click **Install now**: Windows asks once for
administrator rights, Chitty Chat installs the update and starts again. Your settings are kept.

**Coming from 0.3.0 or 0.3.1:** you'll see **"Version 0.3.2 available – Download"** one last time. Download the
setup and install it over the old version.

**Restart a running VR game** after an update, because the VR module is loaded when the game starts.

## Quick guide

| Setting | What it does |
|---|---|
| **Base hand** (left/right) | The hand the chat sits on. The other hand scrolls and grabs. |
| **Activation gesture:** Show palm / Check wrist | The movement that brings up the panel. **Where** the panel sits is set separately with *Adjust in VR*. |
| **Always visible (no gesture)** | Panel stays on your hand like a watch and is only hidden from behind |
| **Gesture detection:** Show delay | How long you have to look before the panel appears |
| **Gesture detection:** Angle tolerance | Higher = more forgiving |
| **Gesture detection:** Max. hand distance | How close your hand has to be to your head |
| **Timestamps** | Small time in front of every message (on by default) |
| **Metrics: Hand** (left/right) | Hand for the metrics panel. On your base hand it automatically uses the gesture the chat doesn't use. |
| **Framedrops** (metrics) | Frames the game didn't deliver in time |
| **Headroom** (metrics) | Time left per frame. Small or negative = the game is at its limit. |
| **Default** (Position) | Puts chat and metrics panel back to their default spot and size (asks first) |

**Adjust in VR:** grab a panel with the grip button of your other hand and move it; the stick makes it bigger
or smaller. While adjusting, **game controls are paused** (your hands still move). Finish by touching and
holding the **green check mark on the chat panel**, or with **Done** in the window.
The chat and the metrics panel each remember their **own position for each gesture**. Positions are always
relative to your controller: the panel moves with your hand, even if you place it further away.

**VR menu:** point at the window from a bit of distance (it can't be pulled closer than 50 cm).

### Notifications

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
Use a sound for the metrics warning, or put the metrics panel on your base hand.

**Sound and your stream:** choose your headset as output. Then the sounds normally don't end up in your stream.

## Troubleshooting

| Problem | Solution |
|---|---|
| **No panel in a game** | Only OpenXR games are supported. Games that only use OpenVR don't load the VR module. Is the VR module ON (tab System)? |
| **Chat disappeared in VR** | Chitty Chat must keep running. Closing it ends the chat in VR. |
| **New version installed, nothing changed in the game** | Restart the game. The VR module is loaded when the game starts. |
| **The dot in the VR menu flickers or disappears** | Don't pull the window too close, aim from a bit of distance. Over the title bar and the corner the dot is hidden on purpose. |
| **My hand seems to be behind the VR menu** | Normal: the window is always drawn on top of the game. |
| **Test vibration doesn't come** | The Link menu is open (Meta button). Vibration waits until it's closed. Vibration only works while a game with Chitty Chat is running. |
| **Vibration too weak** | Check **Strength** (100 % is the maximum) or choose **Long**. If the game vibrates the same hand, it can drown ours out. |
| **I don't notice the metrics warning** | It's off by default: switch it on in tab Notifications. Use the sound, or put the metrics panel on your base hand. |
| **SteamVR with your own controller bindings: can't grab or show the panel** | Add Chitty Chat's actions (grip, stick, trigger, vibration) to your binding. The default "Oculus Touch" binding works out of the box. |
| **Meta Link menu open, controllers don't react** | Close it with the Meta button first. While it's open, the game (and Chitty Chat) can't use the controllers. |
| **Windows warns during installation** | See [SmartScreen](#windows-protected-your-pc-smartscreen) above. |

Didn't help? → [Reporting bugs](#reporting-bugs).

## Reporting bugs

1. Chitty Chat → tab **System** → **Create support package**. A ZIP file appears on your desktop.
2. Open an [issue](https://github.com/jayschrutedev/ChittyChat/issues) or send an e-mail to **jayschrutedev@gmail.com**.
   Attach the ZIP and describe what happened, in which game and roughly when.

**What's in the support package:** the diagnostics (Windows, PC, headset, settings), the last log files
and the panel positions. **Not** in it: your Twitch login, the Client ID or your own sound files. Your
Windows user name is replaced. The file name contains your **ID** (e.g. `CC-7F3K`, shown in tab System)
and your Twitch login name, so I can match several reports. The package stays on your PC until you send it.

Log files are in `%APPDATA%\ChittyChat\Logs\`.

## Privacy

Chitty Chat only connects to:
- **Twitch** for login, chat, alerts, live status and emote images
- **BTTV** (betterttv.net) and **7TV** (7tv.io / 7tv.app) to load the channel's extra emotes
- **GitHub** for the update check

No tracking, no analytics, nothing is sent to me automatically. Your Twitch login is stored **encrypted**
on your PC only, and "Log out" deletes it. The ID (`CC-…`) is a random code that says nothing about you.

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
verbunden ist: Link-Kabel, SteamVR oder Virtual Desktop (Air Link sollte auch gehen, ist aber noch nicht getestet).

> 🧪 **Öffentliche Beta.** Es kann noch etwas haken. Bitte Fehler melden (siehe [Fehler melden](#fehler-melden)).

**⬇️ [Neueste Version herunterladen](https://github.com/jayschrutedev/ChittyChat/releases/latest)** (der grüne
Knopf „Code“ enthält nur diese Seite, nicht das Programm).

**Chat, Metrik und Einstellungen – alles direkt in VR**

<img src="bilder/uebersicht.jpg" width="640" alt="Chat an der linken Hand, VR-Menü in der Mitte, Metrik-Panel an der rechten Hand in Population: One">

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

- **Chat an der Hand:** per Geste einblenden (**Handfläche zeigen** oder **auf die Uhr schauen**) oder **dauerhaft sichtbar**
- **Scrollen** per Wischen mit dem anderen Controller, **Lese-Pause**, solange du hinschaust
- **In VR einstellen:** Panel greifen, verschieben und per Stick Breite und Höhe ändern
- **VR-Menü:** Zahnrad am Panel berühren, und das Einstellungsfenster öffnet sich in VR
- **Emotes** (Twitch, BTTV, 7TV), **Zeitstempel**, Live-Status und Zuschauerzahl
- **Hebräisch und Arabisch** werden wie auf Twitch von rechts nach links angezeigt
- **Alerts:** Follows, Kanalpunkte, Subs, Raids, Bits
- **Benachrichtigung per Vibration und Ton**, getrennt für Chat und Metrik: Muster (doppelt oder lang),
  Stärke, Klang, Lautstärke und sogar ein **eigener Ton** (WAV)
- **Metrik-Panel** (optional): FPS mit Ampel (stabil / knapp / halbe Rate – wohl ASW), 1 % Low, Framedrops,
  Puffer, Renderzeit CPU und GPU, Bildzeit-Diagramm, CPU/Kern max/GPU/VRAM/RAM/Upload und welcher Teil
  **bremst**. Auf Wunsch Warnung bei dauerhaftem Leistungsabfall.
- Farbschemata Blau, Grün, Pink und Gelb · Deutsch und Englisch
- **Support-Paket:** Ein Klick erstellt eine kleine ZIP-Datei für Fehlermeldungen, ohne Anmeldung und
  Benutzernamen
- **Updates mit einem Klick** (ab 0.3.2): im Hintergrund geladen und geprüft, mit einem Klick installiert
- **Infoboxen „?“** neben den kniffligeren Einstellungen erklären sie direkt im Fenster, auch in VR

<table>
<tr>
<td width="50%" align="center"><b>Hand wegdrehen – freie Sicht beim Zielen</b></td>
<td width="50%" align="center"><b>Greifen, verschieben, Größe ändern – direkt in VR</b></td>
</tr>
<tr>
<td><img src="bilder/zielen.jpg" alt="Zielen in Population: One ohne Chatfenster im Weg"></td>
<td><img src="bilder/einstellen.jpg" alt="Chat-Panel an der Handfläche im Einstell-Modus"></td>
</tr>
</table>

## Voraussetzungen

- **Nur Windows:** Windows 10 oder 11 (64 Bit), Administratorrechte für die Installation
- **Quest 3 am PC:** Getestet sind **Meta Horizon Link** (Kabel), **SteamVR** und **Virtual Desktop** (über SteamVR).
  **Air Link** und die eigene Laufzeit **VDXR** von Virtual Desktop sollten auch gehen, sind aber noch nicht getestet.
  Andere Quest-Modelle oder PC-VR-Brillen sollten auch gehen, sind aber nicht getestet.
- Ein Spiel mit **OpenXR**. Spiele, die nur OpenVR nutzen, zeigen das Panel nicht.
- Getestet mit **Population: One** (Meta Link, SteamVR, SteamVR + Virtual Desktop) und **Beat Saber**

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

**Download prüfen:** Die SHA-256-Prüfsumme und ein VirusTotal-Link stehen in den Release-Notizen
(GitHub zeigt die Prüfsumme auch neben der Datei). In PowerShell: `Get-FileHash .\ChittyChat-Setup.exe`

**Update ab 0.3.2:** Chitty Chat lädt eine neue Version im Hintergrund und prüft sie (SHA-256). Dann steht in der
Leiste unten **„Update X.Y.Z bereit – Jetzt installieren / Später“**. Auf **Jetzt installieren** klicken: Windows
fragt einmal nach Administratorrechten, Chitty Chat installiert das Update und startet neu. Die Einstellungen
bleiben erhalten.

**Von 0.3.0 oder 0.3.1 aus** kommt ein letztes Mal **„Version 0.3.2 verfügbar – Herunterladen“**. Setup
herunterladen und einfach drüber installieren.

**Ein laufendes VR-Spiel nach einem Update neu starten**, weil das VR-Modul beim Spielstart geladen wird.

## Kurzanleitung

| Einstellung | Bedeutung |
|---|---|
| **Basis-Hand** (links/rechts) | Die Hand mit dem Chat. Die andere Hand scrollt und greift. |
| **Aktivierungsgeste:** Handfläche zeigen / Auf die Uhr schauen | Die Bewegung, mit der das Panel erscheint. **Wo** es hängt, stellst du getrennt mit *In VR einstellen* ein. |
| **Dauerhaft sichtbar (ohne Geste)** | Panel bleibt an der Hand wie eine Uhr, nur von hinten unsichtbar |
| **Gestenerkennung:** Verzögerung | So lange musst du hinschauen, bis das Panel erscheint |
| **Gestenerkennung:** Winkel-Toleranz | Höher = großzügiger |
| **Gestenerkennung:** Max. Abstand Hand | Wie nah die Hand am Kopf sein muss |
| **Zeitstempel** | Kleine Uhrzeit vor jeder Nachricht (Standard: an) |
| **Metrik: Hand** (links/rechts) | Hand für das Metrik-Panel. An der Basis-Hand nimmt es automatisch die Geste, die der Chat nicht nutzt. |
| **Framedrops** (Metrik) | Bilder, die das Spiel nicht rechtzeitig geliefert hat |
| **Puffer** (Metrik) | Zeit, die pro Bild noch übrig ist. Klein oder negativ = das Spiel ist am Limit. |
| **Standard** (Position) | Setzt Chat- und Metrik-Panel auf Standardlage und -größe zurück (mit Rückfrage) |

**In VR einstellen:** Ein Panel mit der Greiftaste der anderen Hand greifen und verschieben, mit dem Stick
größer oder kleiner machen. Solange das läuft, ist die **Spiel-Steuerung pausiert** (die Hände bewegen sich
weiter). Beenden mit dem **grünen Haken am Chat-Panel** (antippen und halten) oder mit **Fertig** im Fenster.
Chat- und Metrik-Panel merken sich **je Geste eine eigene Lage**. Die Lage gilt immer relativ zum Controller:
Das Panel bewegt sich mit deiner Hand mit, auch wenn du es weiter weg platzierst.

**VR-Menü:** Aus etwas Abstand auf das Fenster zielen (näher als 50 cm lässt es sich nicht heranziehen).

### Benachrichtigungen

Reiter **Benachrichtigungen**. Oben wählst du die **Ausgabe** (Tongerät) für alle Töne.
**Chat** und **Metrik** haben jeweils eigene Einstellungen:

- **Vibration** an/aus · **Doppelt** oder **Lang** · **Stärke** 10–100 % · Test
- **Ton** an/aus · Klang (Pop, Marimba, Bubbles, Kristall oder **Eigener Ton …**) · **Lautstärke** · Test

**Eigener Ton:** eine unkomprimierte **WAV-Datei** wählen. Chitty Chat kopiert sie (sie funktioniert also
weiter, wenn du das Original löschst) und kürzt sie auf etwa 3 Sekunden. Auswählen geht nur am PC, in VR
kannst du den Ton danach wie die anderen auswählen und testen.

Beim Chat legst du außerdem fest, **wobei** benachrichtigt wird (alle Nachrichten oder nur Erwähnungen,
Follows, Subs …), und kannst eine **Ruhezeit** und **keine Meldung, während du aufs Panel schaust** einstellen.
Die Metrik-Warnung ist **standardmäßig aus**. Eingeschaltet kommt sie, wenn die FPS 5 Sekunden lang deutlich
unter der Bildrate der Brille liegen (höchstens alle 30 s).

**Tipp:** In schnellen Spielen vibriert die Waffenhand ständig, da spürst du eine Vibration oft nicht.
Für die Metrik-Warnung lieber den Ton nutzen oder das Metrik-Panel an die Basis-Hand hängen.

**Ton und Stream:** Als Ausgabe die Brille wählen. Dann landen die Töne normalerweise nicht im Stream.

## Problemlösung

| Problem | Lösung |
|---|---|
| **In einem Spiel erscheint kein Panel** | Nur OpenXR-Spiele werden unterstützt. Spiele, die nur OpenVR nutzen, laden das VR-Modul nicht. Ist das VR-Modul AN (Reiter System)? |
| **Der Chat ist in VR verschwunden** | Chitty Chat muss laufen. Schließen beendet den Chat in VR. |
| **Neue Version installiert, im Spiel ändert sich nichts** | Spiel neu starten. Das VR-Modul wird beim Spielstart geladen. |
| **Der Punkt im VR-Menü flackert oder verschwindet** | Fenster nicht zu dicht heranziehen, aus etwas Abstand zielen. Über Leiste und Ecke wird der Punkt bewusst ausgeblendet. |
| **Die Hand wirkt wie hinter dem VR-Menü** | Normal: Das Fenster liegt immer über dem Spielbild. |
| **Die Test-Vibration kommt nicht** | Das Link-Menü ist offen (Meta-Taste). Die Vibration wartet, bis es zu ist. Vibration geht nur, solange ein Spiel mit Chitty Chat läuft. |
| **Vibration zu schwach** | **Stärke** prüfen (100 % ist das Maximum) oder **Lang** wählen. Vibriert das Spiel an derselben Hand, kann es unsere Vibration überdecken. |
| **Ich merke die Metrik-Warnung nicht** | Sie ist standardmäßig aus: im Reiter Benachrichtigungen einschalten. Den Ton nutzen oder das Metrik-Panel an die Basis-Hand hängen. |
| **SteamVR mit eigener Controller-Belegung: Panel lässt sich nicht greifen/zeigen** | Die Aktionen von Chitty Chat (Griff, Stick, Trigger, Vibration) in deine Belegung eintragen. Mit der Standard-Belegung „Oculus Touch“ geht alles ohne Zutun. |
| **Link-Menü offen, Controller reagieren nicht** | Erst mit der Meta-Taste schließen. Solange es offen ist, kommen Spiel und Chitty Chat nicht an die Controller. |
| **Windows warnt beim Installieren** | Siehe Installation, Schritt 2. |

Hat nicht geholfen? → [Fehler melden](#fehler-melden).

## Fehler melden

1. Chitty Chat → Reiter **System** → **Support-Paket erstellen**. Auf dem Desktop erscheint eine ZIP-Datei.
2. Ein [Issue](https://github.com/jayschrutedev/ChittyChat/issues) eröffnen oder eine Mail an
   **jayschrutedev@gmail.com** schicken. Die ZIP anhängen und beschreiben, was in welchem Spiel und
   ungefähr wann passiert ist.

**Was im Support-Paket steckt:** die Diagnose (Windows, PC, Brille, Einstellungen), die letzten Logdateien
und die Panel-Positionen. **Nicht** drin: deine Twitch-Anmeldung, die Client-ID und eigene Tondateien. Dein
Windows-Benutzername wird ersetzt. Im Dateinamen stehen deine **Kennung** (z. B. `CC-7F3K`, zu sehen im
Reiter System) und dein Twitch-Login-Name, damit ich mehrere Meldungen zuordnen kann. Das Paket bleibt auf
deinem PC, bis du es selbst verschickst.

Die Logdateien liegen in `%APPDATA%\ChittyChat\Logs\`.

## Datenschutz

Chitty Chat verbindet sich nur mit:
- **Twitch** für Anmeldung, Chat, Alerts, Live-Status und Emote-Bilder
- **BTTV** (betterttv.net) und **7TV** (7tv.io / 7tv.app), um die zusätzlichen Emotes des Kanals zu laden
- **GitHub** für die Update-Prüfung

Kein Tracking, keine Statistiken, es wird nichts automatisch an mich geschickt. Deine Twitch-Anmeldung wird
**verschlüsselt** nur auf deinem PC gespeichert. „Abmelden“ löscht sie. Die Kennung (`CC-…`) ist ein
zufälliger Code und verrät nichts über dich.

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
