This feature will let users link macros to actions. Simply drag & drop a macro in the `Details` tab of an action the same way you would for a self-applied effect.

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/actionable/details.webp)

A `use` button is added to the action in the character sheet and works the same way self-applied ones do, it is compatible with the `Use Button` feature.

NOTE: on execution, the character will be forwarded to the macro as the `actor` parameter and an active `token` of it if one exist.

NOTE: You cannot add macros to passive actions and self-applied effects will always take priority over macros.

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
game.modules.get("pf2e-toolbelt")?.api.actionable
```
```js
/**
 * Retrieve the macro of an action if it exist and no self-applied effect is present
 */
getActionMacro: (item: Maybe<ItemPF2e>) => Promise<Macro | null>
```