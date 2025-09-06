# Kubejs

## Recipe
```
ServerEvents.recipes(event => {
    //start with a catalyst
    event.recipes.summoning_rituals.altar("beef")
        .input(Item.of("diamond").withCount(2))//require
        // the item output
        .itemOutput(new ItemOutputBuilder(Item.of("gold_ingot").withCount(10)))//optional
        .itemOutput(new ItemOutputBuilder(Item.of("iron_ingot").withCount(10)).spread(new BlockPos(10, 2, 10)))//optional
        // the mob output
        .mobOutput(new EntityOutputBuilder("zombie", 10))//optional
        .mobOutput(new EntityOutputBuilder("villager", 10).spread(new BlockPos(10, 2, 10)))//optional
        //the block require below the altar block
        .blockBelow("furnace", { "lit": "true" }) //optional
        // the sacrifice
        .sacrifice("pig",2)//optional
        // the weather requie
        .weather("clear")//optional
        // the weather requie
        .dayTime("any")//optional
})
```
<img width="788" height="958" alt="image" src="https://github.com/user-attachments/assets/bf098c45-bc3d-49de-956c-bf92ce3e05ce" />

## Event

```
//fire when altar is paper to start
NativeEvents.onEvent(AltarPaperToStartEvent, event => {

})

//fire when altar is about to finish
NativeEvents.onEvent(AltarAboutToFinishEvent, event => {
    
    // the entities paper to spawn
    event.getEntities()

    // the item entities paper to spawn
    event.getItemEntities()
})
```