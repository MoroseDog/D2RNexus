# Changelog

[繁體中文](CHANGELOG.md) · [简体中文](CHANGELOG.zh-CN.md) · **English** · [한국어](CHANGELOG.ko.md)

The newest version is at the top. Download from [Releases](https://github.com/MoroseDog/D2RNexus/releases).

## v0.8.3 (2026-12-30)

**Added**

- **Restart a game that has stopped responding.** Right-click an account in the mini window and choose "Restart this game"; it asks once, then closes the game and opens it again. In the main window, "Launch selected" and the "Launch" button on a row now do the same for a game that has frozen, and still skip the ones that are fine. To avoid closing the wrong game, it has to go without responding for more than ten seconds in a row, and a game opened less than a minute ago is left alone.

**Fixed**

- **On some computers multi-launch could not be unlocked, and the second game would only open after closing the marker by hand with System Informer.** On those computers Microsoft's tool finds the marker but cannot close it. When that happens, Nexus now closes it itself: it checks the name once more first, and closes only that one. Microsoft's tool is still what is used normally. If you have had this problem and it is still there after updating, please let me know.

**Other**

- "Close this game" in the mini window's right-click menu is grayed out when the game isn't open.

## v0.8.2 (2026-11-24)

**Fixed**

- **On a Snapdragon (ARM) computer, clearing the multi-instance limit put up a machine-type-mismatch box every time.** 0.8.1 keeps a build of the tool for each processor type and tries the other one when the first will not run; on those computers the one it tried first was the one that cannot run, and Windows put up that box for you to dismiss at that moment. Multiboxing itself worked — the box was the only thing wrong. Nexus now picks the right build straight away, so there is nothing to fall back from and no box.

**Other**

- The tool does not have to be downloaded again. 0.8.1 counted itself ready only with a build for both processor types, so it asked once more after updating; only the build actually used is needed now.

## v0.8.1 (2026-11-23)

**Fixed**

- **The multi-instance limit could not be cleared on a Snapdragon (ARM) computer.** Microsoft's tool comes in one build per processor type, and Nexus always used the same one. Both are now kept ready, and if the first one will not run, Nexus tries the other.
- **When clearing the limit failed, the line explaining why was a row of question marks.** The tool prints Windows' own error message, and Nexus was not reading it in the system's text encoding, so Chinese and Korean messages turned into question marks — the one line that said what went wrong. It is readable now.
- **Nexus reported "multi-instance limit cleared" when the tool had found nothing at all.** The second game still would not start. Nexus now checks again with the other build, and only treats the limit as cleared when neither finds anything.

**Other**

- The first time you launch a second game after updating, Nexus asks once more whether to download the tool from Microsoft, because it now keeps a build for each processor type. Answer Yes and it will not ask again.

## v0.8.0 (2026-10-25)

**Added**

- **Back up and restore your settings.** "Help → Back up settings…" saves your accounts, groups and every setting into one file; on a new computer, install Nexus and choose "Help → Restore settings…" and they all come back, with no hunting for the settings folder and copying it by hand. **The backup holds no passwords or login tokens** — Windows ties those to the user on the computer that saved them and they cannot be opened anywhere else, so you enter them again after restoring. It does hold your full login email addresses, so think twice before putting it in cloud storage or passing it on.

**Fixed**

- **Nexus would not open after settings were copied to a new computer.** The password file cannot be opened on another machine, and that was treated as a damaged file, which closed the program. Your accounts, groups and settings now load as usual with only the passwords and tokens dropped, and Nexus tells you to enter them again.

- **The message for unreadable settings guessed at the wrong cause.** It always said the files might be damaged or unreadable, when the usual reason is that only one file out of the folder was copied across. It now says plainly that the files are not all from the same save, and to copy the whole folder.

## v0.7.1 (2026-10-10)

**Fixed**

- **A single empty value in the settings file stopped Nexus from opening.** v0.6.0 put a guard in for this, but the guard never actually ran, and only two fields were safe because they were protected another way; any other field still kept the program from starting. It is properly fixed now, and an empty value is read as blank wherever it appears.
- **Nexus held on to the game settings file for a moment after the game had closed.** That hold is there to cover the seconds in which a game reads the file when it opens, but keeping it after the game has gone could put back something you were changing in one of the other games. It now lets go as soon as the game closes.

**Other**

- "Take the current game settings" is now "Take the current game options", so it no longer reads the same as "Read current game settings" above it.
- With "Keep game options the same across accounts" off, the "Game options…" and "Take the current game options" buttons are greyed out — pressing them did nothing in that state anyway.

## v0.7.0 (2026-10-10)

**Fixed**

- **An account could come up with another account's graphics.** The game reads its settings file within about two seconds of opening, and an account signing in writes its own copy back over that same file; when the two land together, the account that just opened reads someone else's settings. Nexus now watches the file from before the game opens and puts the values back the moment anything changes them, until the game has read them. Four runs of three accounts in a row were all correct, and in two of them the recording shows those two events happening in the same second without a problem.

**Added**

- **Keep game options the same across accounts** (off by default): there is only one game options file and every game shares it, and each game writes back the copy it read when it opened — so something you changed in one account (the number on the life orb, say) is wiped out by another. With this on, Nexus remembers your game options and gives every account the same ones, so overwriting each other no longer matters. After changing options in the game, run one game on its own and close it and they are remembered, or use "Take the current game settings" under "Global settings → Game settings".
- **Game options can be changed from Nexus**: "Global settings → Game settings → Game options…" has fifteen of them — item names, picking up gold, the numbers on the life and mana orbs, the clock and so on — without going into the game, and they apply to every account.
- **Sharpening and dynamic resolution joined the graphics groups**, which now hold fifteen settings instead of thirteen.

**Notes**

- A copy of the game settings file from just before the last launch is now kept as well, because Nexus writes more of that file once game options are kept the same.

## v0.6.0 (2026-10-06)

**Added**

- **Graphics and sound setting groups**: graphics and sound can be saved as named groups, and each account picks its own — high quality on your main account, low on the mules, instead of changing it by hand every time you log in. The graphics group covers resolution scale, NVIDIA DLSS and vertical sync, plus ten quality settings such as texture quality, shadow quality and anti-aliasing; the sound group covers master, music and voice, plus six channels: interface, items, monsters, skills, ambient and combat.
- **Nothing changes by default**: the first group in both lists is "Current settings", which shows what the game has right now; an account on it has nothing written at launch, exactly as before. To give accounts different quality, go to "Global settings → Game settings", click "Manage setting groups…", and make a copy of Low, Medium, High or Very high (Sound has the game's own defaults) to edit.
- **Every setting says what it does on hover**, in terms of whether it costs performance and what is worth lowering first on a mule.

**Notes**

- The FAQ moved out of the README onto a page of its own; the README keeps only the few questions people actually ask. A row of collapsed blocks was not something anyone reads.

## v0.5.2 (2026-10-05)

**Fixed**

- **The window size and frame cap had no effect on accounts that use a MOD.** Some mods keep the game's settings in their own folder under `Saved Games\Diablo II Resurrected\mods\<mod name>\` instead of the shared file. Nexus always wrote the shared one, so those accounts quietly ignored whatever you set, with nothing on screen to say so. It now checks whether the mod has its own settings file and writes that one. Accounts without a mod, or whose mod shares the settings, behave exactly as before.
- Note: before such a mod has been run once it has no settings file of its own yet, so that first launch still writes the shared one. From the second launch on it works.

## v0.5.1 (2026-10-03)

**Improved**

- **Every row in the account list now shows the state of the automatic key press.** An account the program presses for is marked "Title screen: auto" in red; one it leaves alone is "Title screen: manual" in green. v0.5.0 made the feature settable per account, but nothing on screen said which accounts had it on — you had to open each one to find out. Now a glance is enough. With no account using it the mark does not appear, so it costs no space.

## v0.5.0 (2026-10-02)

**Added**

- **Pressing past the title screen for you (off by default, your agreement needed).** A game signed in with a token stops at "Press any key to continue" until someone presses a key, which with many accounts means clicking through them one by one. With this on, Nexus sends a single space bar for you, so the sign-in finishes sooner and the next account starts sooner. That is the program operating the game for you, so you are first shown what it does and the agree button only becomes available after a five-second countdown; the time you agreed and the text you agreed to stay on your own computer. With it off, no key is ever sent. The key goes only to the game window Nexus opened itself, and stops when the sign-in finishes or the window closes. Accounts that sign in with a password are covered too.
- **Each account can decide for itself.** By default an account follows the global setting, but you can turn it on for a few accounts only, or keep your main account and mules out of it completely, so that if anything does go wrong the accounts that never used it are not involved. Turning it on for one account shows the same agreement first. When only some accounts use it, the token accounts without the key press start last, so the others do not sit behind one that is waiting for you.
- **A token account's game window is brought to the front when it appears** (on by default). If you would rather not turn the key press on, at least you no longer have to go looking for that window, and the next account can start as soon as you have pressed the key. This option only switches windows; it sends nothing to the game.

**Notes**

- "Not a cheat" and the security notes were rewritten together: the key press is the one thing Nexus ever sends to the game, and it is now spelled out that it is off by default, needs your agreement, goes only to the window Nexus opened, and stops once the sign-in is done.

## v0.4.6 (2026-09-30)

**Added**

- **The mini window moves open games to the top of its list**, so with many accounts you no longer scroll to find the ones already running. Running accounts come before the rest, and within each group the order of the account list is kept. Turn off "Open games at the top" in the panel's right-click menu if you prefer the plain order; the choice is remembered.
- **Open the settings folder** has been added to the "Help" menu. To keep a backup of your setup, copy that whole folder.

**Improved**

- New FAQ entry: will updating lose my settings? Updating only replaces the exe, and accounts and settings live in a separate folder, so nothing is lost. On another computer or under another Windows user, passwords and login tokens do have to be entered again.

## v0.4.5 (2026-09-29)

**Added**

- **The mini window can be resized** by dragging its edges, like any other window; make it short when you have many accounts and the list scrolls. The size is remembered, and right-clicking the panel puts it back to fitting its contents.
- **Graphics card memory**: the bottom line of the mini window says how much of the whole card is in use, for example 6.2 / 8.0 GB, and shows a percentage while the window is collapsed. The account list has the same figure at the end of the "Activity log" line. It changes colour once nine tenths is gone. The game leans on the card heavily since the expansion, so it is worth a look before starting one more.
- **Each account's CPU and memory** now appear on its row in the account list while its game is running, instead of only in the mini window.

**Improved**

- These numbers are only refreshed while something on screen is showing them: the mini window, or the account list with at least one game running. With nothing running, nothing is measured, so leaving Nexus open all day costs nothing.

## v0.4.4 (2026-09-25)

**Added**

- **You can choose which accounts the mini window shows.** With many accounts the list gets too long, so right-click a row and choose "Hide from this list", or untick "Show in the mini window" in the account settings. Under the list it says how many are not shown and how many of those are running; the arrow opens them so you can put them back one at a time, or all at once. A hidden account still launches as usual and keeps its shortcut, and the two numbers on the collapsed bar still count every account.

**Improved**

- **The delay between accounts now starts at 5 seconds.** It used to be 0, which started the next game the moment the previous window appeared; with several accounts all of them load at once and end up not starting at all. Settings that already exist keep their own value, and with more than four accounts ticked at a delay of 0 the activity log says so once.
- **Waiting for the previous token account is no longer silence**: the activity log has a line when the wait starts and another when it ends with the number of seconds, the account row now says "Waiting for the previous account", and hovering it shows the whole sentence.
- The readme gained a diagram of the order token accounts start in, and three new FAQ entries: an account with token login stops at "Press any key to continue", Asia works but Europe and the Americas cannot reach the server, and several games at once stutter or will not start.

## v0.4.3 (2026-09-23)

**Fixed**

- **The frame cap did not actually apply**: Nexus used to write your number into the game's "target frame rate" (which belongs to dynamic resolution scaling) and set the game's own frame cap to 1. It now writes the frame cap itself. The game limits frames at whichever of the two is higher, so a target above the cap is brought down to the same number, and one that is already lower is left alone. Thanks to shiun00 for reporting it.
- Updating does not restore a target frame rate that an older version changed. If you use dynamic resolution scaling, check that value in the game's display settings.
- When you press a key combination the hotkey box cannot use, it now says that the combination must include Ctrl, Alt or Win, and tells you when another account already has that combination. It used to do nothing at all, which looked broken.

**Improved**

- New FAQ entries: an account with token login can only play offline, and the frame cap is set but the frame rate is different.

## v0.4.2 (2026-09-22)

**Added**

- **Multilingual interface**: 繁體中文, 简体中文, English, 한국어. By default it follows your Windows language, and you can also switch from the "Language" menu at the top, the globe icon at the bottom left, or Global settings. When you switch, Nexus asks whether to restart right away; games that are already open aren't affected.

**Improved**

- The exe now includes file information such as publisher, product name, description, and copyright.

## v0.4.1 (2026-09-22)

**Improved**

- **Finds the game automatically**: if the game path is wrong when Nexus opens, it finds where Diablo II is installed from Windows' list of installed programs and fills it in for you. Global settings also has a new "Find automatically" button.
- **See why a launch failed**: the account row keeps a red "Launch failed ⓘ"; hover over it to see the reason. It only goes away the next time you launch that account.
- When the game can't be found, the message now says which file it was looking for and which button to click, instead of just saying "path".
- When the activity log gets a new message, it scrolls to the top automatically.

**Fixed**

- Removed the example game path that used to be pre-filled, so launches no longer keep failing if you didn't change it.
- Removed the misleading "Launch features enabled" message shown at startup.

## v0.4.0 (2026-09-21)

**Added**

- **Mini window**: a small list that stays on screen, always on top, without taking up space on the taskbar or showing up in Alt+Tab. One row per account: a green dot means the game is open, click to switch to it; a gray dot means it isn't, click to launch it. When an account drops, you can reopen it without switching back to the main window.
- The mini window shows each account's CPU and memory usage, and CPU turns red above 50%. When a game isn't responding, its dot turns orange, and you can right-click to close that game directly. It can also collapse into a small bar that only shows how many games are running and how many aren't launched.
- **Each account can have its own hotkey**; press it to bring that account's game to the front. The combination must include Ctrl, Alt, or Win, so it doesn't take away the game's own keys. Whether to also launch the game if it isn't open can be set per account.

**Improved**

- If you click another account's Launch button or press a hotkey while a launch is in progress, that account is now added to the queue and opened next, instead of being ignored.
- The activity log now shows which accounts each batch is going to launch.

## v0.3.0 (2026-09-20)

**Added**

- **Display and performance settings per account**: window size, frame cap, and CPU priority. Each can use the global value, or each account can have its own. Lock background accounts to a low frame rate and set their CPU priority low so your main account runs a bit smoother. You can also enter your own numbers for window size and frame cap.
- The first time you open Nexus, it reads your current game settings as the defaults, so the first launch doesn't change anything. After that, it only reads them again when you click "Read current game settings".
- **Tray icon**: when you click the close button, you can choose to exit the program or minimize to the system tray (bottom right of the taskbar), and the choice can be remembered. While minimized, the program keeps running; click the icon to bring it back.
- **Update check**: at startup, Nexus checks whether there's a new version and lets you know. It only reads the version number and never downloads or installs anything automatically. It can be turned off in Global settings.
- Opening Nexus again now brings the window that's already running to the front, instead of showing a warning.

**Improved**

- Removing an account or deleting a group now shows a confirmation window first, and the confirm button counts down three seconds before you can click it, to prevent mistakes.
- Tidied up the account settings layout: dropdowns now sit right after their titles, and the descriptions are shorter.

## v0.2.2 (2026-09-20)

**Added**

- The login window has two new buttons: "Sign in another way" and "Done signing in". Accounts that sign in with Apple, Google, and the like, and have no Battle.net password, can now get a token in Nexus too. For the steps, see [Signing in with Apple, Google, etc. (Chinese)](docs/apple-login.md). Nobody has actually tested this flow yet, so if you try it, please let us know how it went.

## v0.2.1 (2026-09-20)

**Improved**

- "Launch selected" now skips accounts that are already open and writes a line about it in the activity log, instead of treating them as errors. If a few games disconnect while you're running several, just click "Launch selected" again and only the ones that aren't open will be launched.
- The MOD name field now accepts text copied from other tools, such as "-mod LiYuiMod -txt". When you leave the field, it's tidied up into the folder name automatically, "Enable MOD" is turned on, and "Recompile TXT tables" is checked when needed.
- When a MOD can't be found, the message shows the full path, so you can check whether the MOD is inside the `mods` folder in the game folder.
- When "Extra launch options" contains options like `-mod` or `-txt`, the message now uses plain wording that anyone can understand.
- Added a description below the MOD name field.

**Fixed**

- Accounts that sign in to Battle.net with Apple or another external method used to get blocked in the login window; now they can finish signing in within the same window. This hasn't been tested on a real setup, so if you run into it, please let us know.

**Added**

- [Security notes](SECURITY.en.md): what permissions are needed, where data is stored, where it connects, and why antivirus software or Windows shows warnings.
- Releases now include `SHA256SUMS.txt`, so you can check the file you downloaded.

## v0.2.0 (2026-09-14)

The first public beta.

- Launch several accounts in order with one click, with the multi-launch limit unlocked automatically.
- Supports accounts with an OTP phone authenticator: sign in to Battle.net inside the program, approve on your phone, and the token is saved.
- Groups, custom launch order, and checking or unchecking the whole list at once.
- Each account can have its own login region, windowed mode and window size, mute, MOD, and extra launch options, or use the global settings.
- Game window titles change to the account name, and login accounts on screen are masked automatically.
- Passwords and tokens are saved on your own PC with Windows' built-in encryption.
