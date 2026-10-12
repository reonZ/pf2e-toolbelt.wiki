[![Patreon](./images/patreon.webp)](https://patreon.com/IdleAtre?utm_medium=unknown&utm_source=join_link&utm_campaign=creatorshare_creator&utm_content=copyLink)

This module is a collection of features for the PF2e system on Foundry VTT.

# Custom Region Behaviors

The module comes bundled with new region behaviors, there is no setting associated with them, they are just there for you to use whenever you want.

## Add Effect

This behavior adds an `effect` to an actor on `enter` and remove it on `leave`.

- `Effect UUID`: Is the source Id of a world/compendium item for the effect associated with the behavior.
- `Affects Types`: Which actors should be affected based on their type. Leave empty for all.
- `Affects Disposition`: Which actors should be affected based on their alliance/disposition. `Ally Actors` and `Enemy Actors` require an `Origin Actor`.
- `Override Level`: (Optional) Override the default level of the effect.
- `Origin Actor`: (Optional) Automatically provided for system templates but will be overridden if set here.
- `Origin Item`: (Optional) Automatically provided for system templates but will be overridden if set here.

> [!NOTE]
> If the region is a system template, the template's `origin` data will be forwarded to the effect.

> [!NOTE]
> If the `Affects Disposition` is set to `Ally Actors` or `Enemy Actors` and no `Origin Actor` can be found, then no actor will be affected.

> [!NOTE]
> The module prevents the deletion (be it manually or via code) of any such effect that aren't `expired`.

> [!TIP]
> If for some unseen reason, an effect remains when it shouldn't (actor's token no longer inside any region), the module will tell you how to manually delete it in the console. You just copy/paste the code provided in the console and press `enter`.

## Difficult Terrain

This is an extension of the system's behavior of the same name, it works the same way but adds extra options.

- `Affects Types`: Which actors should be affected based on their type. Leave empty for all.
- `Affects Disposition`: Which actors should be affected based on their alliance/disposition. `Ally Actors` and `Enemy Actors` require an `Origin Actor`.
- `Origin Actor`: (Optional) Automatically provided for system templates but will be overridden if set here.

> [!NOTE]
> If the `Affects Disposition` is set to `Ally Actors` or `Enemy Actors` and no `Origin Actor` can be found, then no actor will be affected.
