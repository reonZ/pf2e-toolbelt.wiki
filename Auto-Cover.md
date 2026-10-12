This tool automatically adds cover to targets when an attack is rolled for the purpose of the attack only.

> [!NOTE]
> The module will automatically handle the `Aim-Aiding` armor rune functionality as well as the `Phalanx Formation` feat.

> [!NOTE]
> Creatures will provide `standard` cover if they are two size large than both the `origin` and `target` creatures.

> [!TIP]
> You can hold the `Alt` key to display live auto-cover highlights between your selections and targets

# Walls Cover

## Center to Center

Test for intersection from a single line between the center of both tokens.

## Center to Spread

Test for intersections between the center of the origin token and four spread points in the target token.
The points are placed in similar pattern as the four corners at 75% from the center.

## Center to Corners

Test for intersections between the center of the origin token and the four corners of the target token.

## Corners to Center

Test for intersections between the four corners of the origin token and the center of the target token.
If at least one of them does not intersect, no cover is added.

# Cover Override

![](./images/autoCover/override.webp)

You can override any cover on a target using the newly added `Override Cover` select in the `Check Modifiers` dialog.

# Settings

## Walls Cover 🌎 (Disabled)

Should target creatures receive `standard` cover when the path between them and their attacker is intersected by a wall.
The center of each creatures will always be tested.

## Creatures Cover 🌎 (Disabled)

Should creatures provide `lesser` cover when an attack is rolled.

## Skip Dead Creatures 🌎 ✅

Should dead creatures not provide cover.

## Skip Prone Creatures 🌎 ✅

Should prone creatures not provide cover.
