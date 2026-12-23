# HunterWatch

<img src="hunterwatch-logo.png" alt="HunterWatch logo with a bow and arrow on a green shield" width="96">

**Hunter Alerts & Tracking**

Keep the right aspect up, track your target, and check your pet, ammunition, and raid supplies. HunterWatch is a standalone add-on for World of Warcraft: Forever with English settings and notifications.

## Installation

1. Copy the `HunterWatch` folder into `_forever_/Interface/AddOns/`.
2. Restart WoW for a new installation. For an update, use `/reload`.
3. Open **Esc → Options → AddOns → HunterWatch**, or type `/hw`.

On Windows, run `.\Update-HunterWatch.ps1` in PowerShell from the checkout to copy changed or missing add-on files into WoW and verify installed files with SHA-256. Use `-WhatIf` to preview the update. If WoW is installed elsewhere, pass `-AddOnsPath` with the path to its `_forever_\Interface\AddOns` directory.

## Features

- **Aspects & Trueshot Aura** show a glowing icon when a required buff is missing. Set aspects by area or combat state, with separate battleground reminders where WoW makes detection possible. Right-click the alert to dismiss it. Outside combat, left-click to cast the displayed spell when a specific learned spell is shown.
- **Auto Tracking** matches readable creature types to your target and sets an initial tracking type on entry and after resurrection in supported dungeons and raids, including Hyjal Summit and The Barrow Deeps. Choose **Track Humanoids**, **Track Hidden**, or **Disabled** for battlegrounds and hostile players in the open world.
- **Tracking alerts** warn on the selected dual spec (Primary or Secondary) in chat during combat and on screen in dungeons and raids when no creature tracking is active.
- **Pet** shows feeding reminders and can warn about a missing or dead pet or Growl autocast on either or both dual specs. The missing-pet warning can be limited to combat. Enable the low-health icon to highlight the happiness indicator. Left-click that indicator to cast Mend Pet once learned.
- **Feign Death** warns if the same hostile PvE creature still targets you after you feign.
- **Ammunition** counts the selected ammo in your quiver or ammo pouch. By default, chat warns at 50% of bag capacity and the on-screen warning appears at 25%. Joining a party or raid can show a separate ammo warning.
- **Raid Check** reports food, water, flasks, elixirs, healing and mana potions, an optional combat potion, ammunition, durability, and an optional equipment set in chat when you join a raid or your party converts to a raid. Joining a party can also show a chat warning when water is below your minimum.
- **Raid buff alerts** warn on screen and in chat each minute from five minutes remaining until one minute remaining for Well Fed and the configured elixir or flask in raid instances.
- **Raid durability alerts** warn on screen and in chat when any equipped item is below 25% durability in a raid instance.

Type `/hw status` for current status. Use **Search** in the HunterWatch settings to find and edit options. See the [add-on guide](HunterWatch/README.txt) for defaults and commands.

## Screenshots

### Aspects

![Aspect reminder settings for open world, resting areas, dungeons, and raids](screenshots/aspect-settings.png)

![Glowing Aspect of the Hawk reminder icon](screenshots/hawk-reminder.png)

### Ammunition

![HunterWatch low ammunition warning in the WoW chat window](screenshots/ammunition-warning.png)

## Development

Run `.\Check-HunterWatch.ps1` to check Git diff whitespace, version consistency, add-on Lua 5.1 syntax, and the 200-local limit per Lua function or file. The check needs Node.js on PATH and uses the bundled [luaparse 0.3.1](tools/luaparse-0.3.1) parser offline.

Run `.\Push-HunterWatch.ps1 -Message 'Describe your changes'` in PowerShell to stage all changes, run the checks before committing, and push the current branch to its configured upstream. Use `-WhatIf` to preview the operation. The local branch needs an existing commit and a configured remote upstream.

HunterWatch was developed with assistance from OpenAI Codex.
