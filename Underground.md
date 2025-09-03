# Settings

                "alpha": {
                    "name": "Opacity",
                    "hint": "Opacity value when the token has a negative elevation."
                },
                "contrast": {
                    "name": "Contrast",
                    "hint": "Contrast value when the token has a negative elevation."
                },
                "enabled": {
                    "name": "Enabled",
                    "hint": "Will allow tokens with negative elevation to remain visible on the board."
                },
                "mode": {
                    "name": "Applied Filter",
                    "hint": "Which type of filter should be applied to tokens with an elevation below 0.",
                    "choices": {
                        "normal": "No Filter",
                        "greyscale": "Greyscale Filter",
                        "sepia": "Sepia Filter"
                    }
                },
                "tiles": {
                    "name": "Background Tiles",
                    "hint": "This will also make sure that tiles are drawn behind tokens with negative elevation. NOTE that this may conflict with other modules that also work with tiles."
                }

## Enabled 🌎 🔃

Will allow tokens with negative elevation to remain visible on the board instead of being placed behind the background image.

## Background Tiles 🌎 🔃

This will also make sure that tiles are drawn behind tokens with negative elevation.

> [!WARNING]
> This setting may conflict with other modules that also work with tiles.

## Applied Filter 👤 (Greyscale Filter)

Which type of filter should be applied to tokens with a negative elevation.

## Opacity 👤 (1)

Opacity value when the token has a negative elevation.

## Contrast 👤 (0.7)

Contrast value when the token has a negative elevation.
