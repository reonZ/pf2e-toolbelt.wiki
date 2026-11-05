This tool add target rows to different messages to handle inline save rolls and damage applications directly to the targets.

> [!IMPORTANT]
> This tool requires a GM to be online to function. All the message updates are going through the active GM using a queue system to make sure everything is done properly even if multiple users are rolling at the same time, or if high latency and/or the use of the `Dice So Nice!` module are involved.

> [!NOTE]
> A `Set Target` button is added to the message to add all the currently targeted tokens as targets for the message, this replace any target existing in the message. Any save rolled or damage already applied will remain in the message.

> [!TIP]
> You can drop foundry items (i.e. conditions, effects, equipment) on a target row header to simulate the behavior of dropping it on the token itself.

> [!TIP]
> You can also `[Click]` on a target header to select the token and `[Double Click]` to open its sheet. Hovering over it will highlight the associated token in the scene.

## Saves

![](./images/targetHelper/save-rows.webp)

When a message contains a save check, target rows are added to it allowing the users to roll the saves by simply clicking on the button without generating an extra message in the chat.

![](./images/targetHelper/tooltip.webp)

Once rolled, a tooltip containing all the save details can be seen by hovering over the button.

> [!NOTE]
> A `Roll NPC Saves` button is added to the message for the GM, making rolling all the saves easier.

> [!NOTE]
> The information provided in the tooltip is entirely dependent of the different system metagame settings.

> [!NOTE]
> The `Pf2E Modifiers Matter` module is used to display more data and color the modifiers which matter.

> [!NOTE]
> Using the regular system save button while having some of the message's targets selected will first roll the inline save for each target that has yet to roll it instead of rolling a regular system check.

> [!TIP]
> You can reroll a save by clicking the button once more.

## Drop save onto message

![](./images/targetHelper/drops.webp)

The module allows you to drag & drop any inline save onto a damage or action message, adding the save to it.

- One must be the author of the message (or a GM) to drag & drop a save onto it.
- A save cannot be dropped onto a message that already contains a save.

## Damage Message

![](./images/targetHelper/damage-rows.webp)

Target rows are also added to damage message, allowing you to apply damage directly to the token's actor without having to select them.

If the message contains save data, the save buttons will also be shown there and if it is a `basic` save, damage buttons will be highlighted to indicate which one should be used based on the degree of success.

> [!NOTE]
> When damage is applied to an actor by using one of the target row damage buttons, the message is updated to reflect damage application, blurring the rows.

## Splash Damage

![](./images/targetHelper/splash.webp)

The module has a special handling of splash damage, adding an extra `Set Splash Target` button, those target will only have the splash damage buttons shown in their target row while regular targets will see both button types.

> [!NOTE]
> The module does some smart blurring for splash damage to help you spread the damages easily.

## Spell Message

A spell message with a save will have the target rows added to it, if the spell message also has a damage component to it, clicking on the damage button will transfer all the save data to the newly created damage message and clear the spell message completely.

> [!NOTE]
> Spell variants are fully supported and save rolls made in one variant will only exist in that variant's context.

## Action Message

When sending an action to chat, if its description contains a single inline save, the module will automatically parse the link and turn it into save data for the message (skipping the whole drag & drop requirement).

If the message description contains inline damage links, clicking any of them will transfer the save data into the newly generated damage message and clear the action message.

> [!TIP]
> You can restart the whole process of the action message by dropping the inline save onto itself if needed.

## Prompted Save Check

![](./images/targetHelper/prompted.webp)

Prompted messages are ones that only<sup>[[1]](#only-details)</sup> contain a save inline link, those messages [`before`] will be reformatted and be able to receive target rows [`after`]. Depending on the origin of those messages, more details will be shown than normal while still respecting the different metagame settings and ownership rights.

The system generates two types of those:

- when clicking on `Post prompt to chat` icon of a inline link
- when using the `Generate Check Prompt` macro

<a name="only-details"><sup>[1]</sup></a> The message can actually have more than just the inline link: a flavor text or a preceding label to the link. Those are not only taken into account but also reused to generate the new layout.

## Template Helper

![](./images/targetHelper/template.webp)

Whenever a region (with a system context) is placed on the board, a new popup window will show up and let you select which tokens to target.

> [!NOTE]
> When using the `Target` or `Cancel` buttons on the popup, the current state of the `Remove Template` option will be used while clicking on the `x` button to close the popup will not.

> [!NOTE]
> If the template originates from a message, the targets will automatically be added to it.

> [!TIP]
> You can hold the `Ctrl` key before creating the template to skip this feature.

# Settings

## Enabled 🌎 🔃

Enable the 'Target Helper' feature in your world.

## Immediate 'Dice So Nice!' 🌎

Do not wait for 3D dice animations of save check rolls to finish before updating the message.

## Add Targets to Messages 👤 ✅

Will add extra targets to chat messages where damage can be applied and saves can be rolled.

## Upgrade Checks Messages 👤 ✅

Upgrades the simple inline save messages into something that can be used by the feature. Also adds more details to it.

## Small Damage Buttons 👤 ✅

Reduce the size of damage buttons for the extra targets.

## Expend Ammo Button 👤 ✅

Add a button in area related messages to expend ammunitions/grenades.

> [!NOTE]
> Once used, the button is disabled and the feature cannot be interacted with further. So only use it after you made sure to validate your targets in the case of `Auto Fire`.

## Template Helper 👤 ✅

When placing a template on the board, a new dialog will show up allowing you to target all the tokens inside it.

# API

```js
game.toolbelt?.api.targetHelper = {
    /** get the current target uuids for the message */
    getMessageTargets(message: ChatMessagePF2e): string[],
    /** override the current target uuids of the message */
    setMessageFlagTargets(updates: Record<string, any>, targets: string[] ): Record<string, any>
}
```

## Skip Template Popup

A third party creating a region wanting to skip this feature can add the following flag to the region at creation:

```js
{
    "flags.pf2e-toolbelt.targetHelper.skip": true
}
```

# Hooks

This tool calls the following custom hooks whenever a save is rolled/rerolled.

```js
// hook: "pf2e-toolbelt.rollSave"
type RollSaveHook = {
    roll: Rolled<CheckRoll>,
    message: ChatMessagePF2e,
    rollMessage: ChatMessagePF2e,
    target: TokenDocumentPF2e,
    data: SaveRollData,
}

// hook: "pf2e-toolbelt.rerollSave"
type RerollSaveHook = {
    oldRoll: Rolled<CheckRoll>,
    newRoll: Rolled<CheckRoll>,
    keptRoll: Rolled<CheckRoll>,
    message: ChatMessagePF2e,
    target: TokenDocumentPF2e,
    data: SaveRollData,
}

type SaveRollData = {
    die: number,
    dosAdjustments?: Record<string, { label: string, amount: DegreeAdjustmentAmount }>,
    modifiers: { label: string, modifier: number }[],
    notes: RollNoteSource[],
    private: boolean,
    rerolled?: RerollType,
    roll: string,
    significantModifiers?: {
        appliedTo: "roll" | "dc",
        name: string,
        significance: "ESSENTIAL" | "HELPFUL" | "NONE" | "HARMFUL" | "DETRIMENTAL",
        value: number,
    }[],
    statistic: SaveType,
    success: DegreeOfSuccessString,
    unadjustedOutcome?: DegreeOfSuccessString | null,
    value: number,
}
```
