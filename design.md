# Subtle Skeuomorphic UI

> **Reference video:** [`docs/design-reference.mp4`](docs/design-reference.mp4) — the source UI demo this design language was derived from. Watch it to see the intended look and motion before applying these rules.

Use restrained gradients, highlights, shadows, and texture to suggest physical depth. Each effect should be barely noticeable on its own; removing it should make the interface feel flat.

## Surface
- Apply a subtle vertical gradient, slightly lighter at the top and darker at the bottom.
- Keep lighting direction consistent across panels and controls.

## Recessed Separators
- Use two tightly adjacent, thin lines: a dark 1px shadow followed by a light 1px highlight.
- Adjust thickness (for example, 0.5px–2px) to component size and display density; avoid making the lines look separate.

## Icons
- Use subtle top-dark, bottom-light shading to suggest a recessed surface.
- Keep the effect restrained, especially on small icons.

## Typography
- Engraved text: faint upper inner shadow and a subtle light shadow below.
- Raised text: reverse the lighting, with a highlight above and shadow below.
- Keep offsets and contrast minimal.

## Texture (Optional)
- Use an almost imperceptible horizontal texture.
- Keep it continuous across separators, as if the surface were textured before being divided into panels.

## Restraint
- Start around 1px and tune effects to component size, pixel density, and intended depth.
- Prefer low contrast and subtle opacity over obvious gradients or heavy shadows.
- Preserve a consistent lighting direction and material appearance.

## Optional Color Pairing References

A few bold color pairings for optional UI palette inspiration.

- **Aurora Purple (极光紫) + Fluorescent Green (荧光绿)**
  - Aurora Purple: CMYK (53, 52, 0, 0) · RGB (159, 130, 253) · `#9F82FD`
  - Fluorescent Green: CMYK (35, 0, 89, 0) · RGB (188, 254, 26) · `#BCFE1A`
- **Pomegranate Red (石榴红) + Misty Peach (雾粉桃)**
  - Pomegranate Red: CMYK (10, 92, 63, 0) · RGB (231, 45, 72) · `#E72D48`
  - Misty Peach: CMYK (7, 17, 9, 0) · RGB (241, 221, 223) · `#F1DDDF`
- **Aurora Purple (极光紫) + Pomelo Yellow (蜜柚黄)**
  - Aurora Purple: CMYK (53, 52, 0, 0) · RGB (159, 130, 253) · `#9F82FD`
  - Pomelo Yellow: CMYK (9, 7, 87, 0) · RGB (251, 234, 3) · `#FBEA03`
- **Deep Sea Blue (深海蓝) + Soft Cream (柔奶白)**
  - Deep Sea Blue: CMYK (100, 93, 20, 0) · RGB (18, 46, 138) · `#122E8A`
  - Soft Cream: CMYK (5, 7, 9, 0) · RGB (245, 239, 234) · `#F5EFEA`
- **Charcoal Black (炭黑色) + Sweet-Cool Pink (甜酷粉)**
  - Charcoal Black: CMYK (85, 81, 76, 64) · RGB (26, 26, 29) · `#1A1A1D`
  - Sweet-Cool Pink: CMYK (12, 88, 26, 0) · RGB (230, 57, 124) · `#E6397C`

**Color reference source:** B站「佛系小詹设计日常」. The supplied Pomelo Yellow RGB value was listed as (254, 234, 3), which does not match the supplied HEX `#FBEA03`; this document keeps the HEX value and uses its matching RGB value, (251, 234, 3). CMYK values are retained as supplied.

**Guiding rule:** Light and depth should be perceptible without competing for attention. Color should support the product's visual hierarchy, not dictate it.
