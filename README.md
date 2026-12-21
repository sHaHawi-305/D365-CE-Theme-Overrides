# Dynamics 365 CE theme overrides

Three XML palettes for model-driven apps. The two burgundy variants share a primary color and differ in the lighter shades and hover state.

| Theme | Primary | Base palette | Header | Header hover | Selected |
| --- | --- | --- | --- | --- | --- |
| [Forest Green and Antique Gold](forest-green-and-antique-gold.xml) | `#007A3D` | `#c4ae71` | `#6B5A2E` | `#5A4A22` | `#1B3A2D` |
| [Burgundy and Champagne](burgundy-and-champagne.xml) | `#4A2028` | `#C2A15D` | `#4A2028` | `#5A2933` | `#C2A15D` |
| [Burgundy and Ivory](burgundy-and-ivory.xml) | `#4A2028` | `#C2A15D` | `#4A2028` | `#5C2A34` | `#C2A15D` |

## Apply a palette

1. Choose one XML file. Each file contains a single `CustomTheme` root.
2. For Forest Green and Antique Gold, set `logoWebResource` to your own logo resource in a private copy. To omit the logo, remove both `logoWebResource` and `logoTooltip`.
3. Add the XML as a web resource in a development solution. Select it for the app’s theme override and publish the changes.
4. Verify header contrast and hover, pressed and selected states in your app before deployment.
