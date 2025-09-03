## Action Macro

![](./images/actionable/action-macro.webp)

When adding a macro to an action, a `use` button is added to the action in the actor sheet if one wasn't already added by the system, otherwise it will repurpose the existing one.

The action will not automatically be sent to chat (nor does its uses be updated), this gives you all the freedom needed to customize the behavior of your macro.

The following are forwarded to the macro for you to use:

-   `actor`: the owner of the action
-   `item`: the action item
-   `use`: function to send the action to chat (and consume 1 use if needed)
-   `cancel`: function to send a notification back to the user warning them that the action was canceled

> [!NOTE]
> You cannot add a macro to a `Passive` action

> [!NOTE]
> You cannot add a macro to an crafting action (i.e. `Quick Alchemy`)

## Spell Macro

![](./images/actionable/spell-macro.webp)

When adding a macro to a spell, the module intercept spell casting from any source and instead will execute the macro, holding on everything else that would normally happen.

The following are forwarded to the macro for you to use:

-   `actor`: the owner of the spell
-   `spell`: the spell item
-   `options`: the original `CastOptions` data
-   `cast`: function to actually cast the spell, it accepts an option argument of type `CastOptions` to customize the cast
-   `cancel`: function to send a notification back to the user warning them that the spell cast was canceled

```js
interface CastOptions {
    slotId?: number;
    /** The rank at which to cast the spell */
    rank?: OneToTen;
    consume?: boolean;
    message?: boolean;
    rollMode?: RollMode;
}
```

## Equipment & Consumable Macro

![](./images/actionable/item-macro.webp)

When adding a macro to an inventory item, a `use` button icon is added to the item in the actor sheet (compatible with the `Use Consumable` setting) to execute the macro.

The following are forwarded to the macro for you to use:

-   `actor`: the owner of the item
-   `item`: the inventory item
-   `use`: function to use/consume the item (compatible with the `Use Consumable` setting)
-   `cancel`: function to send a notification back to the user warning them that the item use was canceled

> [!NOTE]
> You cannot add a macro to a `Wand` or `Scroll` consumable

## Use Consumable

![](./images/actionable/use-consumable.webp)

This feature adds a `use` button icon in the actor sheet, clicking on it will generate a custom and improved version of what the system normally generates when clicking on the `Use` button in the item description.

# Settings

## Action Macro 🌎

Adds a way to link a macro to actions/feats.

## Item Macro 🌎

Adds a way to link a macro to equipment & consumable items.

## Spell Macro 🌎

Adds a way to link a macro to spells.

## Use Consumable 👤

Will add an extra `use` button for consumables and generate a custom message when used

## Auto Self-Applied 👤

The `use` button for self-applied effect will automatically apply the effect.

# API

```js
game.toolbelt?.api.actionable = {
    /** Return null if the action has a self-applied effect or is a crafting action */
    getActionMacro: (action: AbilityItemPF2e | FeatPF2e) => Promise<Maybe<MacroPF2e>>,
    getItemMacro: (item: ItemPF2e) => Promise<Maybe<MacroPF2e>>,
}
```
