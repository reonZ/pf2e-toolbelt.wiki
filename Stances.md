Add toggles in the character sheet to change your stance with ease.

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/stances/stances.webp)

- When toggling a stance, any other stance will be removed.
- Stances are removed on encounter end.
- If a character has the `Opening Stance` or `Stance Savant` feats, they will be offered to select a stances on encounter start or automatically enable the stance if only one exist on the character.
- You can't toggle stances out of combat (to force a stance, ctrl+click instead).

![](https://raw.githubusercontent.com/reonZ/pf2e-toolbelt/master/wiki/stances/opening.webp)

# Settings

## Enabled 👤

Enables the feature for you.

# API

```javascript
/*
 * retrieve the api object for this feature
 */
game.modules.get("pf2e-toolbelt")?.api.stances
```
```javascript
/*
 * can this character currently use stances
 */
canUseStances: (actor: CharacterPF2e) => boolean
```
```javascript
/*
 * get the list of stances on this character
 * effectID is only provided if the stance effect is currently active on the character
 */
 getStances: (actor: CharacterPF2e) => {
    name: string;
    itemName: string;
    uuid: string;
    img: string;
    effectUUID: string;
    effectID: string | undefined;
    actionUUID: string;
    actionID: string;
}[]
```
```javascript
/*
 * is the "item" a proper stance feat
 */
isValidStance: (stance: ItemPF2e) => stance is FeatPF2e<ActorPF2e>
```
```javascript
/*
 * toggle the stance on this character, removing any other stance effect in the process
 * force will bypass the combat restriction of stances
 */
toggleStance: (actor: CharacterPF2e, effectUUID: string, force?: boolean) => Promise<void>
```