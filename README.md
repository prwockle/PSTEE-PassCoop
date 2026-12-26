# **Planescape: Torment Passenger Co-op**
<img src="ui1.png">
"Passenger Co-op" multiplayer mod for **Planescape: Torment - Enhanced Edition**.


One player hosts, plays the Nameless One and owns the story. Up to 3 friends join and ride along as party members, walking the streets, fighting, and voting on responses in dialogue.


The game already shipped with a dormant multiplayer engine, so this mod switches it on, gives it screens drawn with the game's own art, and fixes the crashes it ran into along the way.

**This was an experiment, shared as it is.** It has had light testing (see "How well is it tested?"). Back up your saves.
No updates or support are promised.



#### **What is Passenger Co-op?**

Passenger Co-op is a 'subgenre' of co-op where one player leads the game and controls the narrative, while other players join to simply 'exist' in the world with the lead player and influence their progress in subtle ways, just to experience the un-altered 'singleplayer' experience with a friend. Great for people who have beaten a game but want to watch their friend beat it for the first time, or simply as a more interactive way to watch a live playthrough.

**Comments? Requests? Bug fixes? <a href="https://discord.com/channels/1493728394297212988/1582938137041313874/1582938137041313874">Let me know on Discord</a>.**



## Features
<img src="ui2.png">
* **Host** and **Join** buttons on the start screen: one click to open a saved game, one click to join it.
* The lobby hands each joining player a free party member and readies everyone; the host just presses Start Game.
<img src="gif2.gif">
* A shared world: explore, change areas, fight. The second player sees dialogue and suggests answers.
* Chat: Enter opens it, Enter sends and closes it. Each line plays a sound and floats over the speaker's character, in combat too.
<img src="gif1.gif">
* A **Players** button in the game: kick, set what each player may do, hand characters to players, let someone rejoin.
* Optional add-on **No Combat Music**: ordinary fights keep the background music that was already playing.



## Requirements

* Windows 10 or 11.
* Planescape: Torment - Enhanced Edition **version 3.2.2.0**, one copy per player. Developed and tried with the GOG version. The Steam version
is untested. The installer checks the game's exe and refuses to patch a different build.
* **Every player installs the mod**, in the same version.



## Install

1. Optional but wise: back up the folder `Documents\Planescape Torment - Enhanced Edition` (your saves and settings).
2. If you downloaded the zip, right-click it, choose Properties, tick **Unblock** if that box is there, then extract it anywhere outside the
game folder.
3. Close the game and run **Install PSTEE-PassCoop.cmd**. It finds the game (or asks for its folder) and asks two questions:

   * *Turn Debug Mode on?* Say yes if you want chat text to float over characters. Debug Mode also enables the game's Ctrl+Space console.
   * *Install the No Combat Music add-on?* Your choice; you can add or remove it later.
4. Start the game from the new **PSTEE-PassCoop** shortcut on your desktop.

**Updating from an earlier version:** close the game and run the new installer; there is no need to uninstall first. A second window you set
up is updated too. Everyone in a session has to update.

If it reports "access denied" (a game installed under Program Files), right-click the .cmd and choose Run as administrator. Windows or an
antivirus program may warn about these files: they are scripts that write a modified copy of the game's exe. All of them are plain text, so
you can read them before running anything.



### What it changes

* `<game>\override\UI.menu`, built on your PC from your game's own copy. A UI.menu that another mod put there is kept aside and restored on
uninstall.
* `<game>\override\NOPORTLS.BMP`, a small generated placeholder picture.
* `<game>\Torment_PSTEE-PassCoop.exe`, a patched **copy** of the game exe. Your original `Torment.exe` is not modified.
* `<game>\PSTEE-PassCoop\` (the mod's scripts), `<game>\_PSTEE-PassCoop_manifest.txt` (the list of everything added) and a desktop shortcut.
* Only if you say yes: the Debug Mode setting in your `Baldur.lua`.



## Playing

### Bring your saves over (host, once)

Multiplayer loads games from its own folder, so your single-player saves do not show up by themselves. With the game closed, run
**Copy Saves To Multiplayer.cmd**. It only adds copies; it never overwrites or deletes anything. Games you save in co-op stay in the
multiplayer folder. To continue one of them alone, run this from the mod's folder:

    powershell -ExecutionPolicy Bypass -File src\copy_saves.ps1 -Back


The joining player needs no save: the host's world is sent to them.



### Start a session

1. **Host:** click **Host**, pick a save, and wait in the lobby. Host reuses your last session name and password; use **Multiplayer** to
change them. A co-op game always starts from a save: for a fresh playthrough, start it in single player, save, and bring that save over.
2. **Friend:** click **Join**. It connects to the last address used (this PC the first time). To reach another PC the first time, use
Multiplayer, then Direct Connection, and type the host's address.
3. The lobby assigns a character and readies up on its own. **Host:** press **Start Game**. (Change Player and the gems still override this,
and Game Options can turn the automatic hand-out off.)

Both PCs need the **same frame rate** setting in the game options; the game tells you if they differ.



### In the game

* **Chat:** press **Enter** (outside dialogues), type, press **Enter** again. Enter on an empty line closes the box. You can also click the
chat bar at the top right.
* **Dialogue:** the host runs conversations. When another player's character starts one, the Nameless One walks over. The other player
clicks an answer to suggest it, and the host sees the suggestion beside that answer.
* **Players** (top left): who is connected, kick, permissions (dialogue, gold, travel, records, pause) and character hand-out. The button
pulses when someone is connected without a character.
* **Progression** belongs to the host. A joined player cannot pause unless the host allows it.



## Playing over a network

**This has not been tested**: all testing was done with two game windows on one PC. In principle, on a home network the friend connects to the
host's local address. Over the internet, a virtual LAN tool such as ZeroTier or Tailscale is the simplest route; otherwise the host has to
forward the game's multiplayer port on their router. Either way, allow the game through the Windows firewall when asked.



## Two windows on one PC

To try it alone, after installing, right-click `<game folder>\PSTEE-PassCoop\setup_second_window.ps1` and choose Run with PowerShell. It
makes a second copy of the game (about 1.7 GB) with its own settings and a **PSTEE-PassCoop (second window)** shortcut. Host in the first
window, then start the second and click Join.



## No Combat Music (add-on)

Ordinary fights no longer switch to battle music: whatever was playing carries on, during and after the fight. The finale's battle themes in
the Fortress of Regrets, and music started by story events, still play. Other notable fights that use an ordinary battle track stay quiet too.

Use **Install No Combat Music.cmd** or **Remove No Combat Music.cmd** with the game closed. It needs Planescape: Torment Passenger Co-op to be installed, edits
only the patched exe copy, and affects only your own sound, so each player can choose.



## Uninstall

Close the game and run **Uninstall PSTEE-PassCoop.cmd** (also found in `<game>\PSTEE-PassCoop\`). It removes what the installer added and
offers to delete the second-window copy if you made one. Your saves are never touched. A Debug Mode setting you accepted stays on until you
change it.



## Known limitations

* When another player moves an item on a character, your inventory screen may not redraw until you close and reopen it.
* The mod replaces the game's UI.menu, so it does not combine with other mods that change the interface.
* Floating chat text needs Debug Mode. Without it, chat still works.
* The multiplayer engine was never finished by the original game, so expect rough edges. If the game crashes, a dump file is written to
`Documents\Infinity Engine - Enhanced Edition\crash`.



## How well is it tested?

**Tried by me by myself, in two windows on one PC, with the GOG version in English:** hosting and joining, rejoining, the lobby, exploring the
first part of Sigil, changing areas, combat, chat, dialogue suggestions, inventory handling, saving with a second player joined, and the No
Combat Music add-on.



**Not tested:**

* a full playthrough;
* play over a LAN or the internet;
* more than two players;
* the Steam version, or languages other than English;
* installing into a player's real game folder. The installer is checked automatically on throwaway copies of the game, and one installed
copy was started to see that it runs.



## How it works

No game files are included. At install time the mod reads your own `UI.menu` out of the game's archives and builds the multiplayer screens
from it. The patched exe copy fixes five problems at specific addresses in version 3.2.2.0, each applied only if the original bytes are
found:

1. a crash while a joining player loads the game;
2. a crash on a joining player's side when changing areas;
3. a crash on a joining player's side when the host saves;
4. a crash on the host after a double click on an inventory slot;
5. floating chat text waiting behind a fighting character's other actions, or showing other words on another player's screen.

The add-on changes 16 more bytes in the same copy.



## Licence

MIT (see `LICENSE.txt`). Planescape: Torment Passenger Co-op is an unofficial fan project, not affiliated with or endorsed by Beamdog, Black Isle Studios,
Interplay, Wizards of the Coast or any other rights holder. Planescape: Torment and related names belong to their owners. You need your own
copy of the game.



This mod was made by prwockle with AI assistance.

https://github.com/prwockle/PSTEE-PassCoop


**Comments? Requests? Bug fixes? <a href="https://discord.com/channels/1493728394297212988/1582938137041313874/1582938137041313874">Let me know on Discord</a>.**

perrowack@pm.me

