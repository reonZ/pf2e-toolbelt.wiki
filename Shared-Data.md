This feature binds two actors together to share their data. To configurate shared options, click on the new `Share` button in the actor sheet's header.

![](./images/sharedData/share-configs.webp)

> [!IMPORTANT]
> Only a GM can have access to those options.

> [!NOTE]
> Depending on the actor type and the master type selected, different options will be available to you while those incompatible will be disabled.

## Master

Select a master with whom this actor will share data.

- A master cannot also have a master.
- A master can share data with multiple actors.

> [!IMPORTANT]
> If an unlinked actor is chosen as master, the world actor will be used.

> [!NOTE]
> This option doesn't do anything in itself.

## Armor Runes

Use the master's invested armor/bracers potency & resilient runes.

> [!NOTE]
> If both exist on the master, the best runes for each category will be used from them.

## Health Pool

Share health & stamina points with its master and any modification to those done to either actor will be reflected to the other.

> [!NOTE]
> The values are pulled from the master.

## Hero Points

Both actors will share their hero points and any modification made on either actor will be reflected to the other.

> [!NOTE]
> The values are pulled from the master.

## Languages

Add the master's languages to the bound actor.

## Skills Proficiencies & Modifiers

Use the master's skills proficiencies. Also add the master's item modifiers for skills and perception.

> [!IMPORTANT]
> To avoid some issues, the master AC bonus is set as `potency` instead of `item` for eidolon and eldamon creatures

> [!NOTE]
> Only use a master's proficiency if it is actually greater than the one on the actor.

## Spellcasting

Use the master's spellcasting proficiency and it's focus pool.

## Time Events

Whenever the master's turn starts/ends or initiative changes, the events will also be triggered for this actor. It will also use the master to calculate remaining duration for effects.

> [!NOTE]
> Bound actors will also receive the master's encounter `Roll Options`.

# Weapon Runes

Use the master's invested handwraps/weapon fundamental & property runes.

> [!NOTE]
> You need to add the `invested` trait to a weapon to use it with this option.

> [!NOTE]
> If more than one weapon is invested, some computation will be done to try to identify the "best" one.

# Settings

## Enabled 🌎 🔃

Enables this feature in your world

# API

```javascript
game.toolbelt?.api.shareData = {
    getMasterInMemory(actor: CreaturePF2e): CreaturePF2e | undefined;
    getSlavesInMemory(actor: CreaturePF2e, idOnly: false): CreaturePF2e[];
    getSlavesInMemory(actor: CreaturePF2e, idOnly?: true): Set<ActorUUID> | undefined;
}
```
