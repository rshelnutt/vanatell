# Changelog

All notable changes to VanaTell are listed in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and VanaTell follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
How a release is cut:

1. Move the entries under [Unreleased] into a new "## [X.Y.Z] - YYYY-MM-DD"
   section, add its compare link at the bottom, and set
   _addon.version = 'X.Y.Z' in vanatell.lua and addon.version = 'X.Y.Z' in
   ashita/vanatell.lua. Commit.
2. Tag that commit and push both: git tag vX.Y.Z && git push origin master vX.Y.Z
3. Run tools/release.sh vX.Y.Z (gh logged in, VANATELL_CLOUDFLARE_API_TOKEN
   from ~/.zshenv, the vanatell-site checkout next to this one). It builds
   both zips as below, uploads every file and the update manifest
   (addon/latest.json, last) to R2 and reads them back, creates the GitHub
   release (this section as the notes, both zips, Latest), bumps the site's
   download cache key (?vanatell-tag=vX.Y.Z in vanatell-site/src/index.ts),
   deploys the site and checks it all from outside.
4. Commit and push the cache key change in vanatell-site.

The zips, as the tool builds them:
- Windower (git archive leaves out tools/ and ashita/, as .gitattributes says):
   git archive --format=zip --prefix=vanatell/ -o vanatell-vX.Y.Z.zip vX.Y.Z
- Ashita: the same files in a vanatell/ folder, with vanatell.lua renamed
  main.lua and ashita/vanatell.lua as vanatell.lua:
   B=$(mktemp -d) && mkdir "$B/vanatell"
   git archive vX.Y.Z | tar -x -C "$B/vanatell"
   mv "$B/vanatell/vanatell.lua" "$B/vanatell/main.lua"
   git show vX.Y.Z:ashita/vanatell.lua > "$B/vanatell/vanatell.lua"
   (cd "$B" && zip -qrX - vanatell) > vanatell-ashita-vX.Y.Z.zip
-->

## [Unreleased]

## [0.7.0] - 2026-12-12

### Added

- Character offline: when you log your character out and leave the game and the addon running, the addon tells the
  app, and the app shows that character as Character offline with the red light. It shows as online again when the
  same character logs back in. Nothing is sent to the game while the character is logged out.

## [0.6.4] - 2026-11-23

### Fixed

- The blacklist never waits for a zone-in: as it loads, the addon asks the game for the character's whole blacklist (as the game itself does when its list is not set up), and asks again until it comes, so blacklisted players' yells hide at once.

## [0.6.3] - 2026-11-23

### Fixed

- A player blacklisted in game before the game has sent the character's whole blacklist (it does at zone-in) is on that character's blacklist in the app at once, so their yells hide and raise no keyword alert.

## [0.6.2] - 2026-11-23

### Fixed

- After a reload, a linkshell message for one slot no longer puts its linkshell in the other slot too; a linkshell shown in both slots is put right as soon as the game names it.

## [0.6.1] - 2026-11-22

### Added

- Yells: the addon sends the character's in-game blacklist to the app, so yells from players on it don't show in the
  Yells tab for that character, and they never raise a keyword alert. It sends the list again whenever it changes, and
  keeps it in the character's settings, so it holds when the addon reloads at login.
- Blacklisting from the app: blacklist a yell's sender in the Yells tab, and the addon of the character you chose types
  `/blacklist add <name>` in game. With 300 names on the blacklist it types nothing, and the app is told the blacklist
  is full. Removing a name stays in game.

## [0.6.0] - 2026-11-22

### Added

- Yells: with Yells turned on in the app (Settings → Yells), every character on the account shares the yells it hears
  in game: who yelled, their zone and what they said. With Yells off, no yell leaves the game.
- A yell is shared only while the addon is connected. One heard while it is not connected is never sent later.
- `//vt status` (on Ashita, `/vt status`) says whether the character shares yells, for example
  `yells: sharing on Asura`, or `yells: off`.
- On Ashita, the character's server is read from Ashita's own account library. On an Ashita v4 without it, yells are
  not shared and `/vt status` says `yells: off`.

## [0.5.1] - 2026-11-21

### Fixed

- Linkshell lines said just after a zone are filed under their linkshell, whatever bag your pearls are in (the
  inventory, Mog Satchel, Sack or Case), instead of under Unknown linkshell on your device. The addon keeps which
  linkshell is in each slot from what the game tells it, and a zone no longer changes it. After the addon loads (at
  login, `//vt reload` or an update) it asks the game once for each slot's linkshell, out of your chat log. Lines
  said before a slot is named move to their linkshell once it is.

## [0.5.0] - 2026-11-20

### Added

- Several characters on one device: each one pairs with the same code from the app, with `//vt pair CODE` (on Ashita,
  `/vt pair CODE`) typed on each character, on one PC or several.
- One folder for each character: `data/<character>/` (on Ashita, `config/addons/vanatell/<character>/`) holds that
  character's settings, key file, queue and entropy seed, so game instances that share one addon folder each keep their
  own pairing.
- This PC's existing pairing moves to the character it was used with, and the game log says so, for example
  `VanaTell: this PC's pairing is now Kupo's.`
- One box updates and the others reload into it. While one character updates, `//vt update` on another says
  `VanaTell: another character is updating. Try again in a minute.`

### Changed

- The addon connects once a character is logged in. Before that, every command says
  `VanaTell: log in to a character first.`
- `//vt status` (on Ashita, `/vt status`) names the character, for example `character: Kupo`, after the version line.
- `//vt unpair` (on Ashita, `/vt unpair`) forgets only this character's pairing, and `//vt help` says
  `//vt unpair - forget this character's relay token`.
- Once encryption is on for any character on this PC, `//vt rollback` (on Ashita, `/vt rollback`) will not go back to
  a version without encryption on any of them.

### Fixed

- A line sent from the iPhone with Smart Punctuation on goes into the game with plain ' " and -: the keyboard's
  curly quotes and long dash (‘ ’ “ ” —) were typed as the game's double-width marks, so an apostrophe showed as `
  followed by a space.

## [0.4.1] - 2026-11-17

### Changed

- The game log says device, not phone: `//vt help` and the line after an account is deleted.

## [0.4.0] - 2026-11-17

### Added

- Encryption of every line's text: tells, party and linkshell lines are encrypted on your PC before they leave, and
  what the phone sends is opened only here. It sets itself up once the app is updated too, in a few seconds, with
  nothing to type. Who, when, the channel and the linkshell name stay readable to the relay so it can route lines.
- `//vt status` (on Ashita, `/vt status`) shows the safety code; the app shows the same code in Settings, Encryption.
- A recovery key kept with the pairing, so a lost key file is replaced without pairing again.
- Once encryption is on for your account, `//vt rollback` will not go back to a version without encryption.

## [0.3.9] - 2026-11-16

### Added

- The addon updates itself when the relay requires a newer version. It says
  `VanaTell: encryption is on for this account; updating to the newest version` and
  runs the same update as `//vt update` (on Ashita, `/vt update`), with the same checks,
  at most once every 10 minutes. Lines you say meanwhile are kept across its reload and
  sent once it reconnects. With `//vt off` it never updates by itself.

### Changed

- The connection counts as open once the relay answers: only then does the game log say
  `connected to relay` and the lines held meanwhile go out. A connection the relay never
  answers is dropped after 90 seconds and tried again.
- Lines waiting to be sent are kept across the reload of `//vt update` and `//vt rollback` (on
  Ashita, `/vt update` and `/vt rollback`) and sent once the addon reconnects. Before, that reload
  lost them. A rollback to an older version, which cannot read them back, still loses them.

## [0.3.8] - 2026-11-16

### Changed

- The game log no longer says the connection was lost when it comes back within 10 seconds. One still down after
  10 seconds is said once, then reconnected when it is back. Lines you say meanwhile are sent as before.

## [0.3.7] - 2026-11-15

### Fixed

- A line you type in game no longer shows twice in the app now and then.

## [0.3.6] - 2026-11-15

### Fixed

- Auto-translate phrases reach the app marked, so it shows them with their green and red brackets.

## [0.3.5] - 2026-11-15

### Fixed

- Accented letters (¿ ¡ á é í ó ú ñ ü ç and the rest of Latin-1) show correctly in the app, and typed on the
  phone they reach the game, instead of becoming ?.

## [0.3.4] - 2026-11-15

### Changed

- The addon connects to VanaTell's server at relay.vanatell.com.

## [0.3.3] - 2026-11-14

### Changed

- The addon always connects to the VanaTell relay; there is nothing to set.
  `//vt status` no longer prints a relay line.

## [0.3.2] - 2026-11-14

### Fixed

- Linkshell 1 and 2 are never guessed. Which slot a shell is in now comes
  only from the game: its equip message when you zone or equip a shell, or,
  when the addon loads mid-session, the game's reply to `/lsmes` and then
  `/ls2mes`, which the addon types for you and keeps out of your chat log.
  Linkshell lines wait up to 1.5 seconds for that reply so they are filed
  under the right shell. With one shell equipped, its first line says its
  slot. If the game never says (no linkshell message set on either shell),
  lines arrive under "Unknown linkshell" and move to the right one once you
  zone or equip a shell; they are never filed under the wrong one.
- A reply from the phone to a linkshell is typed in the slot the game says
  that linkshell is in, and never in a guessed one: if the game has not said,
  the addon asks it first, and the reply fails rather than reach the wrong
  linkshell.
- `//vt update` says which version it found as soon as it finds it:
  `VanaTell: update 0.3.3 found, applying...`, before it checks your files.

### Changed

- `//vt status` lists shells whose slots the game has not said as
  `linkshells: Regalia, MyPearl (slots not known yet)`.

## [0.3.1] - 2026-11-13

### Fixed

- Linkshell 1 and 2 no longer swap after a reload or an update. The game names
  each slot's shell when you zone or equip one; the addon now saves that per
  character and starts from it when it loads mid-session, instead of trusting
  the game's linkshell name, which can name your slot 2 shell after you
  re-equip it. Lines from each linkshell go to the right conversation again.

## [0.3.0] - 2026-11-14

### Added

- Updates from inside the game. On load the addon asks vanatell.com once
  whether a newer version is out and, if so, says so: `VanaTell 0.3.1 is
  available: type //vt update`. `//vt update` (`/vt update` on Ashita)
  downloads the changed files, checks each one's size and SHA-256, backs up
  the files it replaces into `backup/`, installs them and reloads; any
  failure leaves your files as they were. `//vt rollback` goes back to the
  version before. Settings and pairing are never touched.

## [0.2.3] - 2026-11-13

### Fixed

- A linkshell equipped from your Mog Satchel, Sack or Case now shows on the
  phone. The addon only looked in your inventory (and the wardrobes, which never
  hold linkshells), so a shell worn from the satchel was never found: the phone
  showed no linkshell in that slot and its lines arrived as an unknown
  linkshell you could not reply to.

## [0.2.2] - 2026-11-13

### Fixed

- Linkshells after login and zoning: for a while after you log in or zone,
  the game can show a linkshell in the wrong slot (slot 2's shell as slot 1).
  The addon now waits until what it reads has stayed the same for 10 seconds
  before it tells the phone, and keeps checking for two minutes, so the phone
  never shows a wrong slot and settles on the right one without re-equipping.
- Ashita: the linkshell in slot 1 is found as soon as the addon loads,
  as on Windower, instead of only after a zone or a re-equip.

### Added

- The addon says which version loaded: `VanaTell 0.2.2 loaded` in the
  Windower console, and in Ashita's log file on Ashita.

## [0.2.1] - 2026-11-13

### Fixed

- Linkshells: a linkshell the game does not mark the usual way is now found.
  Some equipped linkshells read as "no linkshell equipped", so their chat
  landed under "Unknown linkshell" on the phone and could not be answered.
  On Windower slot 1 now shows as soon as the addon loads; slot 2 (and, on Ashita, either slot) shows after you zone
  or equip the linkshell again.

## [0.2.0] - 2026-11-13

### Added

- VanaTell for Ashita v4: the same tells, party and linkshell chat, pairing
  and commands for Ashita players, with each command typed with one slash
  (`/vt pair CODE`). Unzip `vanatell-ashita-v0.2.0.zip` into `Ashita/addons/`
  and type `/addon load vanatell`.

## [0.1.2] - 2026-11-12

### Fixed

- Japanese chat: lines from Japanese players show on the phone instead of
  "???", and Japanese typed on the phone reaches the game.

## [0.1.1] - 2026-11-12

### Added

- Party chat on your phone: every party line you receive or send is relayed
  to the VanaTell app, and a party line sent from the app is typed in game
  with `/p`. `//vt help` lists party among the relayed channels.

### Changed

- In-game messages are prefixed `VanaTell:`.
- The relay address is never printed.
- The trust-root bundle is trimmed to the roots the relay can chain to and
  renamed `relay-roots.txt`, so phones and PCs no longer offer to install it.
- Auto-translate phrases are expanded to their text before relaying.

## [0.1.0] - 2026-11-12

### Added

- Tells and linkshell chat on your phone: every tell you receive or send, and
  every LS1 and LS2 line, is relayed to the VanaTell Android app.
- Replies from the phone: a tell, an LS1 line or an LS2 line sent from the app
  is typed in game for you.
- Pairing by code: `//vt pair CODE` with the code the app shows.
- A built-in relay address, so there is nothing to configure.
- Linkshell detection: the name of the linkshell equipped in slot 1 and in
  slot 2, and whether each slot has one equipped, sent to the app and shown on
  the `linkshells:` line of `//vt status`.
- Case-insensitive pair codes: upper or lower case both work, and dashes or
  spaces copied from the phone are ignored.

[Unreleased]: https://github.com/rshelnutt/vanatell/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/rshelnutt/vanatell/compare/v0.6.4...v0.7.0
[0.6.4]: https://github.com/rshelnutt/vanatell/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/rshelnutt/vanatell/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/rshelnutt/vanatell/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/rshelnutt/vanatell/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/rshelnutt/vanatell/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/rshelnutt/vanatell/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/rshelnutt/vanatell/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/rshelnutt/vanatell/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/rshelnutt/vanatell/compare/v0.3.9...v0.4.0
[0.3.9]: https://github.com/rshelnutt/vanatell/compare/v0.3.8...v0.3.9
[0.3.8]: https://github.com/rshelnutt/vanatell/compare/v0.3.7...v0.3.8
[0.3.7]: https://github.com/rshelnutt/vanatell/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/rshelnutt/vanatell/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/rshelnutt/vanatell/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/rshelnutt/vanatell/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/rshelnutt/vanatell/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/rshelnutt/vanatell/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/rshelnutt/vanatell/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/rshelnutt/vanatell/releases/tag/v0.3.0
[0.2.3]: https://github.com/rshelnutt/vanatell/releases/tag/v0.2.3
[0.2.2]: https://github.com/rshelnutt/vanatell/releases/tag/v0.2.2
[0.2.1]: https://github.com/rshelnutt/vanatell/releases/tag/v0.2.1
[0.2.0]: https://github.com/rshelnutt/vanatell/releases/tag/v0.2.0
[0.1.2]: https://github.com/rshelnutt/vanatell/releases/tag/v0.1.2
[0.1.1]: https://github.com/rshelnutt/vanatell/releases/tag/v0.1.1
[0.1.0]: https://github.com/rshelnutt/vanatell/releases/tag/v0.1.0
