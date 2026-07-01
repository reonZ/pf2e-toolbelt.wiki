## Merge Damage

This feature allows you to merge a damage message with another one that precedes it. It will merge damages of the same type into a single instance for the purpose of `Immunities/Weaknesses/Resistances`.

![](./images/betterChat/merged.webp)

- The module will look for a matching message among the 5 preceding the current one.
- The other message must have the same origin actor
- The other message must have the same target(s) (including targets from the [Target Helper](https://github.com/reonZ/pf2e-toolbelt/wiki/Target-Helper) tool)

> [!IMPORTANT]
> This feature will mess up with `Immunity to Critical Hits` automation as it is not possible to have a damage be both critical and non-critical. The take on the matter is to simply never flag merged damage as `critical` and it is on the user applying the damage to manually do the subtraction.

> [!NOTE]
> You can merge more than two messages together.

> [!NOTE]
> Merged messages can be split back into their original messages.

## Inject Damage

![](./images/betterChat/inject.webp)

You can also inject damage instead directly into a previous message without merging both messages together. This leaves the older message intact and only merge the damage instances into it.

- The module will look for a matching message among the 5 preceding the current one.
- a message can be injected by more than one message
- a message with injected damage can still merge to or be merged with another message
- a message with injected/merged damage cannot inject itself into another message

# Settings

## Merge Button 👤

Adds a button to damage messages allowing them to be merged with other damage messages.

## Inject Button 👤

Adds a button to damage messages allowing them to be injected to a previous damage message.

## Damage Indicator 👤

Adds a colored display on damage messages showing how well you rolled compared to the min/max values.

# API

```javascript
game.toolbelt?.api.betterChat = {
    injectDamageMessage(
        previousMessage: ChatMessagePF2e,
        currentMessage: ChatMessagePF2e,
        options?: Omit<MergeOptions, "targetMerge">,
    ): Promise<{ rolls: RollJSON[] } | undefined>,
    mergeDamageMessages(
        previousMessage: ChatMessagePF2e,
        currentMessage: ChatMessagePF2e,
        options?: MergeOptions,
    ): Promise<ChatMessagePF2e | undefined>,
}

type MergeType = "full" | "half" | "double"

type MergeOptions = {
    originMerge?: MergeType;
    targetMerge?: MergeType;
    updateMessages?: boolean;
};
```
