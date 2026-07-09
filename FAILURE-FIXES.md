# AI Clothes Swap Failure Fixes

Most bad clothes swap outputs come from broad prompts. Instead of starting over, run one narrow repair prompt.

## Face Changed

**Symptom:** The outfit looks good, but the person no longer looks like the original.

**Fix prompt**

```text
Keep the clothing edit, but restore the original face, expression, skin tone, hairline, head shape, and facial proportions. Do not change the outfit, pose, lighting, or background.
```

**Prevention**

Add this to the original prompt:

```text
Keep the same face, expression, skin tone, hair, body shape, and pose unchanged.
```

## Background Changed

**Symptom:** The new outfit appears in a different room, street, studio, or camera angle.

**Fix prompt**

```text
Keep the new outfit, but restore the original background, camera angle, lighting, shadows, and depth of field. Do not change the face, pose, or clothing.
```

**Prevention**

Add this to the original prompt:

```text
Keep the original background, lighting, shadows, camera angle, and depth of field unchanged.
```

## Clothes Look Painted On

**Symptom:** The garment color changed, but it looks like a flat overlay.

**Fix prompt**

```text
Keep the same garment design, but make it look like real fabric instead of a flat color overlay. Add natural folds, seams, thickness, shadows, texture, and edge detail while preserving the person and background.
```

**Prevention**

Use material words:

```text
Make the garment realistic with natural fabric folds, seams, thickness, shadows, and visible texture.
```

## Hands or Sleeves Broke

**Symptom:** Fingers are distorted, sleeves eat the hands, or cuffs do not align.

**Fix prompt**

```text
Keep the outfit result, but restore the original hand shape, finger position, wrist placement, cuff alignment, and sleeve boundaries. Do not change the face, pose, lighting, or background.
```

**Prevention**

Use a clean source photo where hands do not cover the garment, or add:

```text
Keep the hands, fingers, wrists, and sleeve boundaries unchanged.
```

## Garment Shape Is Wrong

**Symptom:** The color is right, but the neckline, sleeve length, hem, or silhouette is wrong.

**Fix prompt**

```text
Keep the person, pose, face, lighting, and background unchanged. Adjust only the outfit so it matches the reference garment: same neckline, sleeve length, hem length, color, material, and silhouette.
```

**Prevention**

Name the visible structure:

```text
Match the target garment's neckline, sleeve length, hem length, material, color, and overall silhouette.
```

## Outfit Looks Like a Costume

**Symptom:** The result is dramatic, shiny, overdesigned, or not wearable.

**Fix prompt**

```text
Keep the outfit concept but make it more realistic and wearable. Use normal garment proportions, everyday fabric texture, natural fit, and subtle styling. Keep the face, body, pose, lighting, and background unchanged.
```

**Prevention**

Avoid stacking too many adjectives. Use real clothing terms instead of mood words.

## Full Outfit Is Too Chaotic

**Symptom:** Shoes, pants, top, jacket, and accessories all changed unpredictably.

**Fix prompt**

```text
Keep the current result, but simplify the outfit to one clear look: [target top], [target bottom], and [target shoes]. Remove extra accessories. Keep the person, pose, lighting, and background unchanged.
```

**Prevention**

Run separate edits:

1. Top or jacket
2. Bottom
3. Shoes or accessories

## Quick Rule

If the output fails, do not rewrite the whole prompt. Identify the one thing that drifted, then repair only that thing.
