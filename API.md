# API

The api is namespaced under `game.system.api`. The following is an overview over the sub namespaces and their intendes purposes. More details will be added with time or if specifically requested (e.g. via a github issue).

## o13News

This is mainly used for bug testing a render testing for the news system. Most users will probably never need this.

## o13Roll

While rolls can also be programmatically triggered from a pc actor (`actor.rollAspect`) this class can be used to have slightly more control over which parameters a set for the roll.

## o13rollConfig

This can be used to open a ui roll config. All actions that can be used from the ui are start with a DA (dialogue action).

## queries

A collection of convenient ui elements to query values via used input, such as check lists (`o13checkQuery`), simple confirm dialogues (`o13confirmQuery`), and quantities (`o13quantityQuery`).

## setScreenBorder

A function to set the design of the screen vignette that is used to indicate the health state of a player.

## showBanner

A function to show a banner to all players. This is for example used when the act is changed.

## utils

A collection of usefull functions that can be used to easily interact with a value types, sort through them or convert them. Compatibility function such as for Dice So Nice can also be found under `COMPATIBILITY`.
