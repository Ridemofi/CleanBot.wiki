# CleanBot

**A clean interface to manage Playerbots. No more complex trees of buttons.**

CleanBot is an addon for World of Warcraft **3.3.5a (Wrath of the Lich King)** that lets you
command [mod-playerbots](https://github.com/mod-playerbots/mod-playerbots) from a simple window,
a right-click menu, and an optional floating action bar — instead of memorizing whisper commands.

## Quick start

1. Install the addon into your `Interface/AddOns/CleanBot` folder.
2. Type **`/cb`** (or **`/cleanbot`**), or left-click the wrench on your minimap.
3. *(Optional)* Install the [MultiBot Bridge](Bridge-Protocol) server module for structured
   bot data and fewer command whispers. Some commands still use whispers with it installed.
   Most features also work without it, though Spellbook and Professions require the bridge.

New here? Start with **[Getting Started](Getting-Started)**.

## User Guide

- **[Getting Started](Getting-Started)** — what CleanBot is, opening the window, the four tabs.
- **[Action Bar](Action-Bar)** — one-click bot commands you can keep on screen.
- **[Managing Bots](Managing-Bots)** — invite, summon, spawn, recruit, and save bot presets.
- **[Bot Behavior](Bot-Behavior)** — roles, rotations, movement, and loot.
- **[Gear & Bags](Gear-And-Bags)** — equipment, inventory, vendors, trading, banking, and quests.
- **[Professions](Professions)** — bot profession skill progress, recipes, filters, crafting, and target enchantments.
- **[Spellbook](Spellbook)** — inspect learned spells, search abilities, and order dual-click casting.
- **[Settings](Settings)** — appearance, behavior toggles, and the action bar.

## Reference

Developer-oriented, source-verified references:

- **[Playerbot Commands](Playerbot-Commands)** — the bot command catalog.
- **[Playerbot Strategies](Playerbot-Strategies)** — every `co`/`nc` strategy token.
- **[Bridge Protocol](Bridge-Protocol)** — the MultiBot Bridge addon-message protocol.
- **[Debug Tools](Debug-Tools)** — slash-command diagnostics.
