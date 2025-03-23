![breeding-results-1](https://github.com/user-attachments/assets/1f0e5166-bece-4290-99a8-f2d8256d6337)

When the breeding process completes, the graph viewer in the middle of the screen should display a tree like this screenshot. These breeding trees are read left to right, with arrows indicating the inputs needed to produce a child at each step.

## Pal Gender

Pals which require a specific gender are shown with an appropriate icon. Two pals bred together must have opposite genders. For bred pals, the graph will either show the "Wildcard" or "Opposite Wildcard" options:

![wildcards-example](https://github.com/user-attachments/assets/f047a113-820f-4dc7-a500-8cd68281e6ba)

(Wildcard icon on the top, Opposite Wildcard icon on the bottom.)

Pals with Wildcard gender can be bred with any gender. Pals with Opposite Wildcard gender should have the opposite gender of the other parent.

In the above example, getting a Helzephyr with one random passive takes 11 attempts, but getting a Relaxaurus (the other parent) with Swift and a random passive would take ~4 attempts. Since both parents have Wildcard gender and the Relaxaurus takes less effort, it was set to Opposite Gender and its estimate was updated to reflect its gender probabilities (50/50).

If you happened to get a Relaxaurus before the Helzephyr (which is likely), and you haven't gotten the Helzephyr yet, you should keep breeding Relaxaurus until you get a different gender as well. That way you will be prepared regardless of which gender the Helzephyr has.

(This advice applies if Multiple Breeding Farms are used. If you're just breeding one at a time, you should breed the "Wildcard Gender" pal first, and breed the "Opposite Gender" pal after.)

## Effort Estimates

![397110908-1f0e5166-bece-4290-99a8-f2d8256d6337](https://github.com/user-attachments/assets/20b658dd-c611-4a65-bbd1-134c19e6c079)

Bred pals and wild pals will have the text `X attempts - ...` below their name. This is an estimate of how long it will take to get the described pal. The `X attempts` is Pal Calc's direct estimate of how many times you'll need to attempt to get the pal - either by breeding or capturing wild pals.

The `03:20:00` in the screenshot is a time estimate (3 hours, 20 minutes) based on the number of attempts and the "Breeding Time (Seconds)" setting on the left of the window (not shown here). The number of attempts (20) is multiplied by how long breeding takes (default of 300 seconds, or 5 minutes.) Since pals are inactive at night, Pal Calc internally doubles this value. (Pals are inactive for half of each day, cutting productivity in half, or roughly doubling the average time per egg for each day.) 20 attempts with an average of 10 minutes per egg is 200 minutes, or 3 hours and 20 minutes.

The `(05:10:00)` in the screenshot is the time estimate of this pal and all of the parent pals leading to it. If "Multiple Breeding Farms" is disabled on the left of the window (not shown here), the parents' breeding estimates are added together. If enabled, the largest breeding estimate is used. This setting is enabled for this screenshot - the Astegon (`01:50:00`) takes longer than the Jormuntide (`01:00:00`), so its time estimate is added to Beakon's estimate of `03:20:00` to give a total time estimate of `05:10:00` (5 hours, 10 minutes).

For bred pals, the effort estimate is based on [reverse-engineered probabilities and inheritance processes](https://github.com/tylercamp/palcalc/blob/main/PalCalc.Solver/README-BREED-ESTIMATE.md) used by Palworld. Each desired parent passive and IV value affects the estimate. _**Palworld inheritance is random, so Pal Calc cannot make any guarantees,**_ but these times are at least useful as an estimate and for comparing different breeding approaches.

For wild pals, the effort estimate is based on an internal calculation for how long it'll take to capture a given wild pal with the required gender. Pal Calc uses a rough, generic calculation depending on the specific pal, where rare pals take longer and common pals are faster. There's an [open issue](https://github.com/tylercamp/palcalc/issues/10) for improving this estimate.

## Pal Locations

Pals on the left of the graph will either be owned or wild pals. Owned pals will include a description of their location, and will have an icon indicating a preview is available. Hovering your mouse over this region creates a popup showing where the pal can be found.

![loc-previews](https://github.com/user-attachments/assets/7ce4deb8-ceb3-4501-b999-2734b7e60ef3)

_The icon on the map shows the approximate location of a base. The map coordinates are usually accurate._

If you have two of the same pal with opposite genders, Pal Calc may "merge" them into a single entry:

![composite-1](https://github.com/user-attachments/assets/5df56e45-bf77-4656-bb91-7de6c0671dab)

## Passive Skills

Passive skills of owned pals will be shown at the bottom of its entry in the tree. Composite pals - which combine a male and female of the same pal - may include a `(Random)` entry if the pals have the same number of passives, but the specific passives differ.

In general, `(Random)` is a placeholder for any irrelevant / undesired passive skill. If a bred pal has two `(Random)` slots, that represents a pal with two (or less) irrelevant passives.

![wildcard-2](https://github.com/user-attachments/assets/27941e0c-7e93-4f00-8735-9ea052fcf4b0)

This entry represents a Relaxaurus with Swift and some other irrelevant passive. (Swift is either in the Required or Optional list of passive skills.) Pal Calc determined that it's faster to take the Relaxaurus with a random skill rather than wait for one with just the "Swift" passive, even though it will affect inheritance chances when breeding with another pal. 

You would breed Relaxaurus until you got one with just Swift on its own, or one with Swift and an irrelevant passive. If there were two `(Random)` entries, you could continue with a child which had _at most_ two irrelevant passives.

## IVs

IVs for a pal are shown above the list of passive skills. An IV will be faded / darkened if it's not used as part of the inheritance calculation. (The IV is below the minimum set in solver settings.) Owned pals with desired IVs will be shown with light text.

![IV-inherited](https://github.com/user-attachments/assets/577f26cf-8193-4f63-958b-174a442bd2bd)

(Minimum HP IV is set to `80`.)

The Suzaku Aqua above has an HP IV which is highlighted, meaning that Pal Calc wants its child to inherit this IV. The child pal, Beakon, also has its HP IV highlighted, meaning you should breed more Beakon pals until you get one with an HP IV of 90.

![IV-inherited-range](https://github.com/user-attachments/assets/0b888539-ec6a-40e7-9371-3ae403cac3c9)

The Grizzbolt and Menasting above both have an HP IV which meet the minimum of `80` that was set. The child Beakon has an HP IV range of 87-98, meaning you should breed until you get a Beakon with an HP IV in that range.