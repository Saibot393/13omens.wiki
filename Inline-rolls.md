You can add inline rolls to certain text fields like the chat, journals, or enriched text fields within actors and items.

An inline check always starts with `@check` (or `@Check`) followed by certain arguments. The general structure looks like this `@check[aspect|{roll: config}](roll name)` and will be explained in more detail below.

In text a check will look like this:
<img width="107" height="23" alt="grafik" src="https://github.com/user-attachments/assets/9d833c7d-58d7-4dfb-9ef1-92a93056fba2" />

### Aspect
The first and only required argument is the aspect. You can define them using their name, so for example a **courage check** would look like this `@check[courage]`. Should their name include a white space " ", you need to replace it with a "_". Let's for example say your story has a **story aspect** names "Ghost Stormers Lore", you would need to write `@check[ghost_stormers_lore]`. 

As the **story aspects** might be language dependent, you can also use their position in the story's spect list. Remember that in programming the first item is "0", so rolling a check for the first **story aspect** would look like `@check[0]`.

Note that for **core checks** you should always use the English words (courage, evade, fight, luck, perception).

### Roll name
A roll name is optional but often makes the rolls easier to understand. You can specify it in "()" behind the check. If, for example, you want a courage check but not show the players what type of check it is, you may use `@check[courage](Mystery check)`.


