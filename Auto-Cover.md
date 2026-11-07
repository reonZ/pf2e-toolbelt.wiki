This tool handles cover for attack checks, area-effect `Reflex` based save checks as well as `Hide`, `Sneak` and `Avoid Notice` stealth skill action checks. Though there is no way to automate calculation for the `Reflex` skill checks so this requires manual override in the modifiers window.

Nothing done by this tool is persistent, everything is calculated on the fly and updated when the check roll is resolved.

Covers are calculated in a 3D space and make use of a custom implementation instead of foundry's 2D computation.

> [!NOTE]
> The module will automatically handle the `Aim-Aiding` armor rune functionality as well as the `Phalanx Formation` feat.

> [!NOTE]
> Creatures will provide `standard` cover if they are two size large than both the `origin` and `target` creatures.

> [!TIP]
> You can hold the `Alt` key to display live auto-cover highlights between your selections and targets.

> [!TIP]
> You can set wall options on a per-wall basis directly in a wall config menu.

# Walls Cover

Walls directly pull the level's (they exist in) ranges to set their bottom and top positions on the z-axis. An wall edge is converted into a 3D plane against which rays are tested for intersection.

Note that while the module only tests walls that need to be tested, using spread points exponentially increases the number of tests for each wall plane:

- a single test per wall edge when using center for both the origin and target.
- Up to 8 tests per wall edge when using spread for either one of them.
- Up to 64 tests per wall edge when using spread for both.

> [!NOTE]
> When using spread points, the module looks for a single ray that does **not** intersect, in which case it completely eliminates the wall from being an obstacle.

# Creatures Cover

Tokens make use of their elevation and depth to set their bottom and top positions on the z-axis. The later being calculated simply by considering the token a cube unless they are vehicles, in which case they will use the system's value.

Each token edge is converted into a 3D face against which a single ray is tested for intersection. If using the `Intersect 2 opposite sides` setting, then faces will be tested in pairs.

# Cover Override

![](./images/autoCover/override.webp)

You can override any cover using the newly added `Override Cover` select in the `Check Modifiers` dialog.

- When rolling an attack check, the cover effect is tested/added to the target to modify its AC.
- When rolling a save/skill check, the cover effect is added to the roller and the modifier is added/updated.

# Settings

## Cover Mode 🌎 (Disabled)

This is the setting to enable the feature. When set to manual, the module will not calculate any cover for you but you can still set it in the modifiers popup window.

## [Wall] Origin Spread 🌎 (0)

Spread the center of the token into 8 points moving towards the corners. Only use the center at '0' and reach the corners at '0.5'.

## [Wall] Target Spread 🌎 (0)

Spread the center of the token into 8 points moving towards the corners. Only use the center at '0' and reach the corners at '0.5'.

## [Wall] Default Mode 🌎 (Cover if Movement)

The default mode for walls. When 'Cover if Movement' is selected, the wall will provide cover if it also restricts movement.

## [Wall] Default Level 🌎 (standard)

The default level of cover a wall provides.

## [Creature] Intersection Mode 🌎 (Intersect any side)

Which sides are used when testing if a token is an obstacle.

## [Creature] Intersection Scale 🌎 (1)

Scale ratio for tokens tested as obstacles. Lower than '1' value will shrink the tokens' hitbox.

## [Creature] Skip Dead 🌎 ✅

Should dead creatures not provide cover.

## [Creature] Skip Prone 🌎 ✅

Should prone creatures not provide cover.

# API

```javascript
game.toolbelt?.api.autoCover =  {
   calculateCover: (
       origin: TokenDocumentPF2e,
       target: TokenDocumentPF2e,
       options?: { context?: CheckCheckContext; debug?: boolean; }
   ) => ToolCover,
   calculateCreatureCover: (
       origin: TokenDocumentPF2e,
       target: TokenDocumentPF2e,
       context?: CheckCheckContext,
       debug?: boolean
   ) => ToolCover,
   calculateWallCover: (
       origin: TokenDocumentPF2e,
       target: TokenDocumentPF2e,
       debug?: boolean
   ) => ToolCover,
   getWallLevel: (wall: WallDocument) => WallLevel,
   getWallMode: (wall: WallDocument) => WallMode,
   testCreaturesCover: (
       origin: TokenDocumentPF2e,
       target: TokenDocumentPF2e,
       options?: TestCreaturesCoverOptions
   ) => { collisions: CreatureCollisions; level: CreatureLevel; } | undefined,
   testWallsCollisions: (
       origin: TokenDocumentPF2e,
       target: TokenDocumentPF2e,
       options?: TestWallCollisionOptions
   ) => WallCollision | undefined,
}

type TestWallCollisionOptions = {
    debug?: boolean;
    originSpread?: number;
    targetSpread?: number;
};

type TestCreaturesCoverOptions = {
    context?: CheckCheckContext;
    debug?: boolean;
    mode?: CreatureMode;
    sideScale?: number;
    skipDead?: boolean;
    skipProne?: boolean;
};

type BaseCollision = {
    intersects: Vector[];
    range: [number, number];
    rays: [Vector, Vector][];
    triangle: [Vector, Vector, Vector];
}

type CreatureCollisions = BaseCollision[] & {
    token: TokenDocumentPF2e;
}

type WallCollision = BaseCollision & {
    level: WallLevel;
}

type WallLevel = "lesser" | "standard" | "greater"

type WallMode = "none" | "move" | "normal"

/** full details {@link https://github.com/reonZ/pf2e-toolbelt/blob/master/src/tools/auto-cover/cover.ts} */
class ToolCover {
    get bonus():  0 | 1 | 2 | 4
    get level():  "none" | "lesser" | "standard" | "greater" | "greater-prone"
    get type():  "wall" | "creature" | "effect" | "overriden"
}

/** full details {@link https://github.com/reonZ/pf2e-toolbelt/blob/master/src/tools/_shared/canvas/vector.ts} */
class Vector {
    get x(): number
    get y(): number
    get z(): number
}
```
