# Kubejs

## Recipe
```
ServerEvents.recipes(event => {
    //start with a catalyst
    event.recipes.summoning_rituals.altar("beef")
        .input(Item.of("diamond").withCount(2))

        .itemOutput(new ItemOutputBuilder(Item.of("gold_ingot").withCount(10)))
        .itemOutput(new ItemOutputBuilder(Item.of("iron_ingot").withCount(10)).spread(new BlockPos(10, 2, 10)))

        .mobOutput(new EntityOutputBuilder("zombie", 10))
        .mobOutput(new EntityOutputBuilder("villager", 10).spread(new BlockPos(10, 2, 10)))

        .blockBelow("furnace", { "lit": "true" })
        .sacrifice("pig",2)
        .weather("clear")
        .dayTime("any")
})
```

## Event

```
//fire when altar is paper to start
NativeEvents.onEvent(AltarPaperToStartEvent, event => {

})

//fire when altar is about to finish
NativeEvents.onEvent(AltarAboutToFinishEvent, event => {

})
```