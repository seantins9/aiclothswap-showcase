# AI Clothes Swap Benchmark Rubric

Use this rubric when comparing AI clothes changer results across prompts, model settings, or tools. Score each item from 1 to 5.

## Scorecard

| Category | 1 point | 3 points | 5 points |
|---|---|---|---|
| Identity preservation | Face or body clearly changed | Person is similar but not stable | Same face, expression, body shape, and pose |
| Garment accuracy | Wrong item, color, or silhouette | Partially matches the requested outfit | Matches garment type, color, material, and structure |
| Fit and drape | Clothing looks pasted on or warped | Fit is acceptable with visible artifacts | Natural fit, fabric folds, seams, and body alignment |
| Background stability | Background or camera changed | Minor background drift | Background, lighting, and camera angle stay stable |
| Hands and edges | Broken hands, sleeves, or garment edges | Small edge issues | Hands, sleeves, collars, hems, and overlaps look clean |
| Lighting and shadows | Outfit ignores scene lighting | Some shadows match | Clothing lighting and shadows match the original photo |
| Usefulness | Not usable without major rerun | Good enough for draft comparison | Usable for planning, ecommerce preview, or content testing |

## Suggested Interpretation

- **31-35:** Strong result. Keep the prompt and use it as a benchmark example.
- **24-30:** Usable draft. Improve with one targeted repair prompt.
- **17-23:** Mixed result. Keep the idea but simplify the prompt.
- **Under 17:** Restart with a cleaner source image or a narrower edit.

## Test Prompt Template

```text
Replace [current garment] with [target garment]. Keep the same face, expression, body shape, pose, hands, lighting, camera angle, and background. Make the result realistic with natural fabric folds, seams, shadows, and fit.
```

## Benchmark Notes

- Test one clothing change at a time when comparing tools.
- Use the same source photo, target garment, and prompt across runs.
- Save failed outputs too; they are useful for prompt repair.
- Do not score a tool only by the prettiest output. Score the average across several common use cases.
