You can add inline rolls to certain text fields like the chat, journals, or enriched text fields within actors and items.

An inline check always starts with `@check` (or `@Check`) followed by certain arguments. The general structure looks like this `@check[aspect|{roll: config}](roll name)` and will be explained in more detail below.

### Aspect
The first and only required argument is the aspect. You can define them using their name, so for example a **courage check** would look like this `@check[courage]`. Should their name include a white space " ", you need to replace it with a "_". Lets for example say your story has a **story aspect** names "Ghost Stormers Lore", you would need to write `@check[ghost_stormers_lore]`. 

As the **story aspects** might be language dependent, you can also use their position in the storie's spect list.

Not that for **core checks** you should always use the English words (courage, evade, fight, luck, perception).

