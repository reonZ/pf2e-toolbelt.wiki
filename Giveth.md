This feature allows players to give inventory items to other player-owned or party member actors, as well as add effects/conditions to other actors in the simplest of ways: drag & drop the item/effect onto the actor's token on the board.

> [!IMPORTANT]
> This feature requires a GM to be online to function.

> [!NOTE]
> This makes use of the [With Container Content](https://github.com/reonZ/pf2e-toolbelt/wiki/Better-Trade#with-container-content-) setting.

# Settings

## Enabled 🌎

Should your world allow your players actors to be able to give inventory items to other player-owned or party member actors.

## Include Effects/Conditions 🌎 (Allies Only)

Should players also be able to drop effects & conditions onto actors they do not own.

> [!IMPORTANT]
> 'Allies' refers to any actor the user can observe or is in a party the user can observe.

# API

```javascript
game.toolbelt?.api.giveth = {

    /**
     * return 'true' if the user can drop the effect on the actor
     * this encompass regular foundry/system and giveth specific drop rights
     */
    canDropEffectOnActor: (item: ItemPF2e, actor: ActorPF2e) => boolean;
}
```
