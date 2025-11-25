This feature allows players to add effect/condition items to other player-owned or party member actors in the simplest of ways: drag & drop the item link onto the actor's token on the board.

> [!IMPORTANT]
> This feature requires a GM to be online to function.

> [!NOTE]
> If the effect contains any `Choiceset` rule, the module will simulate their selection directly on the client before sending everything to the GM.

# Settings

## Effects/Conditions 🌎 (Allies Only)

Should players be able to drop effects & conditions onto actors they do not own.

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
