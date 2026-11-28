# Active effects

Active effects can be added to [perks](https://github.com/Saibot393/13omens/wiki/Perk). The active effects will only be applied to the player character if the perk has been picked (check mark to the top right) and has uses left (or is passive).

The following is a list of keys that can be changed relatively safely. There are more keys that should only be changed if you know what you do (e.g. if you know how to find them) and other keys (e.g. `_activeact`) that will not influence the actors behaviour but might come in handy to calculate other values (i.e. setting the value to `@_activeact`), they should be treated as read only.

## Basic keys
Several pc attribute keys can be set or changed using active effects:
* `system.maxwounds`: Modify the maximum _number_ of wounds a pc can have before dying
* `system.selectablegearcount`: Modify the _number_ of selectable gear, a character can select
* `system.postselectgearcount`: Gives players the option to select gear even after the game begins (after the prologue)
  * `.perstory`: _Number_ of times a pc can do this per story
  * `.peract`: _Number_ of times a pc can do this per act
* `system.cheatdeathamount`:
  * `.perstory`: _Number_ of times a pc can cheat death per story
  * `.peract`: _Number_ of times a pc can cheat death per act

## Aspect keys
It is also possible to influence the roll behaviour of certain aspect checks via active effects.
Depending on the exact path you use, you can either affect all aspects (`system.aspectrollmodifiers.general.`), all core aspects (`system.aspectrollmodifiers.core.general.`), all story aspects (`system.aspectrollmodifiers.story.general.`) or a specific aspect.

To affect a specific aspect `aspectName` of a certain `group` (`core` or `story`) you can use the path `system.aspectrollmodifiers.group.aspectName.`, where the `aspectName` simply matches the **core aspect**'s name in lower case (e.g `courage`) or the **story aspect**'s position number starting at 0 (e.g. `0`).

The system will combine all matching key paths for an aspect. Courage for example is affected by the `general`, the 'core.general' and the `core.courage` paths.

The chosen key path can then be finished by several different keys:
* `addflaws`: An _array of strings_ that are interpreted as flaw names for the check
* `addedges`: An _array of strings_ that are interpreted as edge names for the check
* `ignoredflaws`: The _number_ of flaws that will be ignored for the check
* `ignorededges`: The _number_ of edges that will be ignored for the check
* `nostrain`: A _boolean_ to ignore strain on this check
* `woundthreshold`: The maximum _number_ an omen die can roll to afflict a wound
* `strainthreshold`: The maximum  _number_ an omen die can roll to afflict a strain
* `rollbehaviour.`:
  * `redrawomendice`: The _number_ of time omen dice can be redrawn (and rerolled)
  * `rerolls`: The *number* of times the drawn dice can be rerolled
  * `flawhnl`: A _boolean_ to set that if this check is rolled with flaws, the lowest and the highest dice are used for the result, instead of the lowest two
  * `edgehnl`: A _boolean_ to set that if this check is rolled with edges, the lowest and the highest dice are used for the result, instead of the highest two
  * `flawignorethreshold`: All flaws are ignored if a _number_ of wounds less than or equal to this value are unfilled by omen dice