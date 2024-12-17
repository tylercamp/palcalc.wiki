Pal Calc offers many options for controlling the breeding-solver process. Certain settings may offer better results but take significantly longer to run.

# Game Settings

Settings specific to your save file are on the left side of the window, below the "Save File" section at the top left. These are saved whenever they are changed and are not shared between save files.

The `Breeding Time` setting is just used for converting "attempts" into a time estimate. If a pal requires ~6 attempts, at 5 minutes per attempt, it would take ~30 minutes. Since pals are inactive at night, Pal Calc will internally double this value and estimate at ~60 minutes.

The `Multiple Breeding Farms` setting affects how Pal Calc incorporates parents' breeding time when estimating the total time for the child pal. Multiple breeding farms in-game would allow the parents to be bred simultaneously. If one parent takes two hours to breed and the other parent takes three hours, the combined estimate for the parents will either be three hours (if enabled) or five hours (if disabled). This combined estimate is added to the child's estimate to get the total time needed to produce the child pal.

Neither of these settings affect how long the solving process takes.

# Solver Settings

The general settings for the solver are at the top of the window. These are not specific to any save file or target pal and are saved whenever they are changed.

These values are a good start:
|                               |    |                                                                                                                                                                                                                                                                                                                                                         |
|-------------------------------|----|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Max Breeding Steps            | 30 | Results will be ignored if they involve too many breeding steps. You can lower this setting if processing takes too long. If you're trying to get a very specific pal with certain properties, you might want to increase this, but most results will require fewer than 20 steps. It's usually safe to leave this at its max value (99).               |
| Max Wild Pals                 | 4  | Wild pals are considered for pals you don't own. It's best to set this to at least 1 so that guaranteed passives, such as `Legend`, can be handled even if you don't have any pals with that passive.                                                                                                                 |
| Max Input Irrelevant Passives | 4  | Owned pals may be ignored for breeding if they have too many irrelevant passives (not listed in the Target Pal - Passive Skills section). The solver will always prefer pals with fewer irrelevant passives.                                                                                                                                                                                                    |
| Max Bred Irrelevant Passives  | 1  | Children with undesired passives, up to this limit, will be considered. You can lower this setting if processing takes too long. Higher values give better results but take *significantly* longer to process. `0` is fast but usually not optimal. `1` is often good enough. `2` occasionally gives better results. `3` typically doesn't provide any benefits. |
| Max Solver Steps              | 10 | The results of each step are fed back into the solver, as many times as allowed by this setting. The solver will automatically stop once it finishes producing results, typically in under 8 steps, but you can use this setting to force the solver to stop early.                                                                                     |
| Max CPUs                      | 0  | The solver will use as many CPU cores as it's allowed. Setting this to `0` will use all cores.                                                                                                                                                                                                                                                         |

# Target Pal Settings

These settings determine the properties that the solver will look for and track while processing.

Each 

## Pal

The type of pal being searched for. Note that some pals can only be bred from specific pals, e.g. Jetragon requires two Jetragon parents and Chikipi requires two Chikipi parents.

## Gender

This setting only affects whether certain owned pals are included in the list of results, and forces any breeding results to be a specific gender, which affects the final time estimate. This is usually left as "Any Gender".

## Passive Skills

Passives assigned in the Required tab will be tracked and included for all children. Any pals listed in the final results will always have all of the Required passives.

Passives in the Optional tab will be tracked and may be present on pals in the final list of results.

Each passive is tracked by Pal Calc at each step and leads to more children to consider. Children of parents with Required passives will always be calculated while assuming all are inherited. Children with Optional passives will be considered with _and without_ those optional passives. Either of these options will increase processing time, but Optional passives have a bigger impact on performance.

> **Tip** - Pal Calc will automatically apply bonuses from passives like Philanthropist (which halves breeding time) but will not always pass these to children. Adding Philanthropist to your Optional passives, even if the Required Passives list is full, will allow Pal Calc to pass it down to children and track it throughout the breeding process. This will require more processing but usually leads to better results.

## IVs

TODO

# Source Pal Settings

TODO