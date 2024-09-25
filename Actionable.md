This feature will let users link macros to actions and spells. Simply drag & drop a macro in the `Details` tab of an action/spell sheet.

![](./images/actionable/details.webp)

-   A `use` button is added to the action in the character sheet and works the same way self-applied ones do, it is compatible with the `Use Button` feature.
-   Spells will trigger the macro on `cast`, if the macro returns `false`, the spell cast will be cancelled.

## Action Macro

A `use` button is added to the action in the character sheet and works the same way self-applied ones do, it is compatible with the `Use Button` feature.

The actor and the action/feat will both be forwarded to the macro parameters as `actor` and `item` respectively.

## Spell Macro

Spells will trigger the macro on `cast`. The macro will be executed with the following arguments in its scope:

```js
{
    actor: ActorPF2e,
    item: SpellPF2e,
    options?: {
        slotId?: number;
        rank?: OneToTen;
        consume?: boolean;
        message?: boolean;
        rollMode?: RollMode;
    }
}
```

If the macro returns `false` or an object containing any of the following, the spell cast will be cancelled:

```js
{
    skipNotification?: true;
    customNotification?: string
}
```

-   `skipNotification` will cancel the spell cast without any notification
-   `customNotification` will replace the notification message

# Settings

## Enabled 🌎

Enables this feature in your world.

## Chat Message 👤 ✅

Should using an action macro send the description of the action in chat.

# API

```js
/*
 * retrieve the api object for this feature
 */
game.modules.get("pf2e-toolbelt")?.api.actionable;
```

```js
/**
 * Retrieve the macro of an action if it exist and no self-applied effect is present
 */
getActionMacro: (item: Maybe<ItemPF2e>) => Promise<Macro | null>
```
