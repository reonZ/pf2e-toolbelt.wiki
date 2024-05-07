# Extra Damage Targets

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/targetHelper/targets.webp)

Whenever a damage message is created, currently targeted tokens are added to it, allowing you to apply damage directly to the token's actor without having to select them.

# Save

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/targetHelper/tooltip.webp)

If the damage message has a save, each row will be accompanied with a way to roll/reroll the save, an exhaustive tooltip giving all the details about the save can be seen when hovering over it. The details shown in the tooltip will respect the system's metagame settings.

Basic saves will color the different damage buttons to make it easier to recognize which button to use. Rows will be blurred after damage is applied (or if the saves was a critical success).

A GM can roll an inline save privately, in which case its result won't be shown to the players, a save can be private by:
- Having your global roll mode set to private/blind/self at the time of rolling the save
- Having your modifiers window roll mode set to private/blind/self
- Holding `ctrl` while clicking on the inline save

NOTE: Re-rolled saves will keep the private state of the original roll.

# Roll All Saves

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/targetHelper/rollAll.webp)

The GM can right click on a message with yet to roll saves to roll all the non-player owned saves, any already rolled save will be skipped.

# Damage-less Spells

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/targetHelper/saves.webp)

Because some spells don't have damage but still have saves, those will have the extra rows directly injected in the spell message, you will be able to roll saves from there.

# Drag & Drop Inline Save

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/targetHelper/drop.webp)

Some non-spell damage messages are supposed to make use of a save, there is no way to directly link inline saves to inline damage for such cases but the module allows you to drag & drop any inline save onto a damage message, adding the save to the message.

- One must be the author of the message (or a GM) to drag & drop a save onto it.
- A save cannot be dropped onto a message that already contains a save.

# Settings

## Enabled 🌎 🔃

Enables this feature in your world.

## Add Targets to Messages 👤 ✅

Will add extra targets to chat messages where damage can be applied and saves can be rolled.

## Small Buttons 👤 ✅

Reduce the size of damage buttons for the extra targets.