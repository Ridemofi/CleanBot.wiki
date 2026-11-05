# Getting Started

CleanBot is a clean, point-and-click interface for managing **Playerbots** on a World of
Warcraft 3.3.5a (Wrath of the Lich King) server. Instead of memorizing whisper commands, you
drive your bots from a tidy window, a right-click menu, and an optional floating action bar.

## What you need

- A 3.3.5a server running the **mod-playerbots** module (so you have bots to command).
- **Optional — [MultiBot Bridge](Bridge-Protocol):** a small server module that provides
  structured bot data and reduces command whispers. Some commands still use whispers with
  the bridge installed. Most features also work without it, though Spellbook and Professions
  require the bridge. You can hide command chatter in
  [Settings](Settings) → *Hide Bot Chatter*.
- **Optional — ElvUI:** if you have it installed, CleanBot automatically matches its look.

The companion *Multibot* addon is **not** required.

## Opening the window

- Type **`/cb`** or **`/cleanbot`**, or
- **Left-click** the wrench button on your minimap.

The minimap button also: **right-click** to toggle the [Action Bar](Action-Bar),
**shift + right-click** for the action bar's edit mode, and **drag** to move the button. Its
tooltip shows your live bridge status (green = present, red = absent).

## The four tabs

| Tab | What it's for |
|---|---|
| **[Manage](Managing-Bots)** | Invite/dismiss bots, spawn/despawn them, summon the group, and save bot **presets**. |
| **[Individual](Bot-Behavior)** | Focus one bot — see its [gear and bags](Gear-And-Bags) and set how it [behaves](Bot-Behavior). |
| **[Group](Bot-Behavior)** | Set behavior for **every** bot at once. |
| **[Settings](Settings)** | Appearance, behavior toggles, and the action bar. |

## Managing your own character

CleanBot can also run **your own character** as a bot. Use **SelfBot** in
[Settings](Settings) → Other → Behavior to activate or deactivate it.
With MultiBot Bridge, the checkbox reads the server's current state on connection, including
after `/reload`. Without the bridge, each click sends the server's chat toggle and the reply
updates the checkbox. CleanBot does not activate SelfBot automatically on login.

## Where to next

- [Action Bar](Action-Bar) — one-click bot commands.
- [Managing Bots](Managing-Bots) — building and running your group.
- [Bot Behavior](Bot-Behavior) — roles, rotations, movement, loot.
- [Gear & Bags](Gear-And-Bags) — equipment, inventory, vendors, trading, quests.
- [Professions](Professions) — bot profession skills, recipes, crafting, and target enchantments.
- [Spellbook](Spellbook) — inspect learned spells and order manual casting.
- [Settings](Settings) — appearance and toggles.
