# Perk

A perk is normally part of an [archetype](https://github.com/Saibot393/13omens/wiki/Archetype-Item) though it can exist as a standalone item.

## Header

The section for the basic perk settings.

<img width="565" height="197" alt="grafik" src="https://github.com/user-attachments/assets/c8f39c57-9a05-4a16-b414-645dbc1a3716" />

Other than the name and portrait of the perk, you can also define how many uses the perk has. You can define the uses section either as passive, per act, per story, per character (adapts to all character of the story the perk is present in), or per custom. The uses automatically reset according to their "per" setting type or can manually be reset by the Host.

## Description

A basic rule description of the perk.

<img width="565" height="334" alt="grafik" src="https://github.com/user-attachments/assets/ac30d7ab-e7c7-4450-8236-7816e228c43b" />

The description accepts enhanced text, so you for example add [inline checks](https://github.com/Saibot393/13omens/wiki/Inline-checks). It will be displayed on the [archetype](https://github.com/Saibot393/13omens/wiki/Archetype-Item) and on the [player character](https://github.com/Saibot393/13omens/wiki/PC-Actor) sheet.

## Active Effects

This (optional) section allows you to automate some of the perks effects.

<img width="565" height="334" alt="grafik" src="https://github.com/user-attachments/assets/0bb45d6e-dd52-4246-9475-f51d76ece1fd" />

Active effects can either be added by using the "+" or via drag & drop or be romved using the "x". The active effects configuration is opened by clicking the name. To see how you can define the active effects here, you can look at the [active effects](https://github.com/Saibot393/13omens/wiki/Active-effects) section.
Each active effect added here has an "active" setting, options are:
- [Default] "when uses left", the active effects gets applied if the perk has uses left (or is passive)
- "when used up", the active effects gets applied if the perk has no uses left
- "on next roll", if any of the active effects of this perks has this setting, a small dice symbol gets displayed to the left of the "Use" button. The button allows for the application of this active effect to be toggled. It gets deactivated automatically when a roll is made.