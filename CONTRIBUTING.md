# Writing Recipes and Meal Plans

Keep recipes easy to scan and useful at the stove. A little personality is welcome; clear quantities and instructions matter more than a joke.

## Recipe files

Put recipes in `recipes/` with short, descriptive, kebab-case filenames. Add each recipe to the [recipe index](recipes/README.md).

Use this section order, omitting Scaling when it is not useful:

```markdown
# Recipe Name

One-sentence description of the dish.

## Servings

Number of servings, or the amount of sauce, dressing, or other finished food.

## Ingredients

- 1 tablespoon ingredient
- ½ teaspoon salt
- ¼ teaspoon black pepper

## Instructions

1. **Action**: Give a clear instruction with timing and doneness cues.
2. **Next action**: Keep steps in cooking order.

## Timing

- **Prep time**: 15 minutes
- **Cook time**: 30 minutes
- **Total time**: 45 minutes

## Notes

- Source credits, substitutions, storage, and useful cooking observations.

## Scaling

- Practical guidance for a smaller or larger batch.
```

### House style

- Use `###` headings for ingredient components or cooking phases.
- Spell out kitchen units: tablespoon, teaspoon, cup, ounce, and pound. Abbreviations are fine for metric measurements and temperatures.
- Use Unicode fractions (½, ¼, ¾) and en dashes for ranges (3–4 minutes).
- Give seasonings measured starting quantities when known. Do not invent a quantity just to fill a gap; distinguish final adjustments to taste.
- Preserve meaningful salt choices. Specify Kirkland Fine Grain Sea Salt where the recipe relies on that fine salt, and kosher salt where that is the intended choice; otherwise use plain salt.
- Explain an abbreviation such as Better Than Bouillon (BTB) on first use in a recipe.
- Include resting, chilling, marinating, and batch-cooking time in timing guidance. Label estimates as estimates.
- Keep useful testing observations and untested changes explicit, but omit conversation timestamps, assistant bookkeeping, and irrelevant source-history details.
- Credit recipe authors and link to source recipes where known. Write instructions in the collection's own words.
- Preserve uncertainty: do not claim a recipe or variation has been kitchen-tested unless that is known.

## Meal plans

Put meal plans in `meals/` with kebab-case filenames and add them to the [meal index](meals/README.md).

Include a short description, servings, links to the component recipes, and a timeline relative to serving time. Add batching tips or a shopping list when helpful. Say explicitly if a component recipe is missing; a timeline is not a substitute for its quantities and cooking instructions.

Use relative links between files. Check that links still work after renaming a recipe.
