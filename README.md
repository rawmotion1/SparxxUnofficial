# SparxxUnofficial: an unofficial update of SparxxUI

**This is based on [SparxxUI](https://eqinterface.com/downloads/fileinfo.php?id=4620) (version 1.4.4), which is no longer maintained.** The design, layout and artwork are SparxxUI's. This version only keeps it working with current EverQuest patches. It isn't made or supported by SparxxUI's authors, so please don't contact them about it.

The chat window, chat container, casting window, hot button windows and `window_pieces07.tga` come from the zliz UI by zliz, kaen and sic.

## Install

1. Copy the `SparxxUnofficial` folder into `EverQuest\uifiles\`, so you have `EverQuest\uifiles\SparxxUnofficial\`.
2. In game, type `/loadskin SparxxUnofficial`.

### Example layout (optional)

`UI_CharacterName_server.ini` in the skin folder is an example window layout, made for a 2560×1440 screen (windowed, UI scale 1.2). To use it:

1. Camp out the character first.
2. In the folder EverQuest runs from (where `eqgame.exe` is), back up that character's `UI_<character>_<server>.ini` file.
3. Copy the example there and rename it to your character's file name, e.g. `UI_Bob_bristlebane.ini`.

It doesn't include chat window settings, so your chat filters start from EverQuest's defaults.

## What's different from SparxxUI 1.4.4

EverQuest has added buttons and options since 1.4.4. They were missing from SparxxUI's windows, and now they're back:

- **AA:** Run Auto-Grant, and when Auto-Grant last ran
- **Advanced Loot:** the Solo Loot list (renamed from Personal Loot) and its new column
- **Bandolier:** use locked slots
- **Bank:** shared bank slots 7 and 8, Collection Depot; the Change and Find Item buttons work again
- **Bazaar search:** expansion filter, minimum and maximum stat
- **Barter search:** Reset
- **Dragon's Hoard:** item search
- **Find Item:** expansion filter, Collection Depot, Auto Unlock and a Locked column; the Stat column shows values again
- **Find Location:** the "nothing easily found" message
- **Inventory, Persona tab:** use locked slots
- **Loot settings:** ignore the personal loot warning
- **Merchant:** Sell Cash Loot, and Clear for the Send To box
- **Options:** the settings added since 1.4.4
- **Selector bar:** the new-mail indicator
- **Task window:** minimum and maximum level for shared tasks

Other changes:

- **Extended target window:** 23 slots instead of 20.
- **Map toolbar:** button art fixed.
- **Sparxx credits popup** (the Sparxx button): keeps the SparxxUI credit but no longer lists the original authors' contact details, since they don't support this version.
- **EverQuest's default window instead of SparxxUI's:** Blocked Buffs, Blocked Pet Buffs, Character Creation, Guild Management, Give, Trade and Overseer.
