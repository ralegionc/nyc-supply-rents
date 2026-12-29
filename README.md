# Do new buildings change the rent next door?

People argue about this a lot. Some say that building new homes brings rents down, because there's more to choose from. Others say that shiny new towers push rents *up*, because they make an area trendy.

New York City is a good place to check. Between 2012 and 2025, it added **376,587 homes** in 29,940 building projects. I compared neighbourhoods that got a lot of new homes with ones that got very few.

**I found no change in either direction.** If there is an effect at neighbourhood level, it's smaller than about 2 to 3% over three years.

![Rents before and after a building boom, compared with neighbourhoods without one](outputs/figures/event_study.png)

## The data

All of it is public:

- **New homes:** the city's list of finished building projects, with date and address.
- **Existing homes:** the city's register of 856,463 plots of land.
- **Rents:** a monthly rent index for each ZIP code from the property website Zillow.

A **ZIP code** is a US postcode. It's my unit for a neighbourhood. I count it as having a **boom** when the homes finished within one year add up to at least 2% of what was already there.

## How to make a fair comparison

Say rents in a neighbourhood rise 5% after new towers open. Did the towers do that? You can't know, because rents might have risen everywhere.

So you need to know what would have happened *without* the towers. You can't see that directly, but you can estimate it from similar neighbourhoods that had no boom:

```
effect = (change in rent where they built) - (change in rent where they didn't)
```

This is called **difference-in-differences**. If rents rose 5% in both, the effect is 0.

There's one complication. The booms happened at different times. A common shortcut mixes them all together and can end up comparing a neighbourhood with another that had its boom earlier, which gives wrong answers. I used a newer method, by Callaway and Sant'Anna. It compares each group only with neighbourhoods that *never* had a boom, and then takes the average.

I wrote the method out in code instead of using a package, so you can see exactly what's compared with what.

### Can you trust the comparison?

It only works if the two kinds of neighbourhood were moving together *before* the boom. I checked, and they were: nothing in the two years before looks different by more than chance. You can see it on the left side of the chart.

I also tested the method on made-up data where I had hidden a 5% drop. It found the 5%.

## What I found

I ended up with 45 neighbourhoods with a boom and 26 without. In the three years after a boom, rents moved by **-0.09%** compared with the others. That's nothing.

But "I found nothing" could also mean "I didn't look hard enough". So I worked out the smallest effect I'd be likely to spot. It's about 2% after one year and 2.7% after three. That gives the result some meaning: big claims in *either* direction don't fit this data.

Other studies did find that rents drop by 5 to 7% **within 500 metres** of a new building. That can be true as well. A small area around one building disappears in the average of a whole ZIP code.

## Two traps in the data

**The fake "quiet" neighbourhood.** Part of Hunters Point, in Queens, had huge booms between 2012 and 2014, with new homes worth 17% to 24% of what was already there. But the rent data starts in 2015. If you begin there too, Hunters Point looks as if nothing was ever built, and you'd use it as an example of a place without a boom. It's the exact opposite. I found 25 ZIP codes like that by looking at the years *before* my data starts, and took them out.

**The missing neighbourhoods.** Zillow only publishes rents for places with enough listings, and those tend to be expensive. Of the 173 ZIP codes where I could measure building, 48 have less than a year of rent data. Many are in poorer parts of the Bronx and Queens.

![Which neighbourhoods have rent data and which don't](outputs/figures/zori_coverage_selection.png)

So my answer is really about building *in areas that are already expensive*. I can't say anything about the rest. Any study that uses this rent data has the same problem.

## Try it yourself

```bash
git clone https://github.com/ralegionc/nyc-supply-rents
cd nyc-supply-rents
pip install -r requirements.txt
python -m pytest tests
```

The tests check the method on made-up data. To redo the whole study, run the scripts in `scripts/` in order, from 01 to 06. The first three download the data, and you don't need an account.

## What it can't tell you

- **It can't see small areas.** One street might change a lot without moving the average of the whole ZIP code.
- **New flats are in the rent index too.** They're usually expensive, which could hide a small drop in the older ones.
- **Builders choose where to build.** They like areas where rents are about to rise. Comparing neighbourhoods helps, but it doesn't fully solve that.

## Finding your way around the code

| File | What it does |
|---|---|
| `scripts/01` to `03` | Download the data |
| `scripts/04_build_panel.py` | Makes one big table: neighbourhood by quarter |
| `src/nycsupply/did.py` | The comparison method |
| `scripts/05_estimate.py` | Runs it |
| `tests/test_did.py` | Checks it on made-up data |

Start with `did.py`. It has the formula from above, written out step by step.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) has the full method, the checks with other settings, and how the numbers were worked out.
