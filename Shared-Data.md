This feature lets you link an actor to another one and share data with one another. You can find a list of new options in the `Configuration` menu of an actor.

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/sharedData/config.webp)

NOTE: Only a GM can have access to those options.

# Master

This is where you can select a master for this actor.
- An actor cannot select a master if it is already the master of another actor.
- Only a "linked" actor can be selected as a master.
- a master cannot also have a master.
- a master can have multiple linked actors.
- NPCs cannot use the `Skills Proficiencies`, `Hero Points` or `Weapon Runes` options.

This option doesn't do anything in itself.

# Health Pool

Both actors will share their health and stamina with each others and any modification made to either actor will be reflected to the other.

NOTE: The values are pulled from the master.

# Turn Start/End

If this actor isn't in the combat tracker, it will use it's master's turn events, making conditions/effects ticking down and expiring when appropriate.

# Skills Proficiencies

This actor will mimic its master's skills proficiencies when they are at a higher rank that its own.

# Hero Points

Both actors will share their hero points and any modification made on either actor will be reflected to the other.

NOTE: The values are pulled from the master.

# Weapon Runes

This actor's weapons/strikes will use its master's `invested` weapon fundamental and property runes. If more than one weapon is `invested`, the "best" one will be used.

# Armor Runes

This actor will use its master's `invested` armor/bracers potency and resilient runes. If both exist on the master, the best runes for each category will be used from them.

# Settings

## Enabled 🌎 🔃

Enables this feature in your world