A test plan for the [Alchemy](https://github.com/Terasology/Alchemy) module for Terasology.

___

##Setup Test
1. Download or update the Alchemy module and its dependencies.
2. Create a new world with only the Alchemy module and its dependencies activated.
3. Check that the world is created and loads without crashes or other such issues.

___

##Herbalism Station Test
1. Create a world as specified in the *Setup Test* above.
2. Spawn a herbalism station in the game using the command `give portableherbalismstation `.
3. Verify that it spawned with the correct texture.
4. Press right click while holding it to activate it
5. Verify that the herbalism screen is correctly displayed.

___

##Tool Crafting Tests
1. Create a world.
2. Use `give WorkstationCrafting:CrudeAxeHammer` to get a hammer.
3. Use `give WoodTable` to get tables. Place two of them side by side.
4. Right-click on top of a table while holding the hammer to obtain a crafting station.
5. Use `give WorkstationCrafting:glass` and `give WorkstationCrafting:clay` to obtain the required amounts of glass and clay respectively.
6. Press `e` while pointing at the crafting station to activate it.
7. Craft each of the items in the list below using the given recipes.
8. Verify that each of them spawns and has the correct texture.

Tool Recipes (all the tools require a 'Hammer' recipe tool):
* **Glass Bottle**: 3 Glass
* **Glass Vial**: 1 Glass
* **Tough Glass Bottle**: 4 Glass
* **Mortar and Pestle**: 3 Clay

___

##Herb Tests
1. Create a world and spawn the herbs in the list below using the given commands.
2. Verify that each of the herbs spawns and has the correct texture.

Commands for spawning herbs:
* **Anti-Poison Herbs**: `give Alchemy:AntiPoisonHerb`
* **Healing Herbs**: `give Alchemy:HealingHerb`
* **Jump-Speed Herbs**: `give Alchemy:JumpSpeedHerb`
* **Poison Herbs**: `give Alchemy:PoisonHerb`
* **Regen Herbs**: `give Alchemy:PoisonHerb`
* **Swim-Speed Herbs**: `give Alchemy:SwimSpeedHerb`
* **Walk-Speed Herbs**: `give Alchemy:WalkSpeedHerb`

___

##Brewing Tests
1. Create a world and spawn a herbalism station using `give portableherbalismstation`
2. Obtain the required herbs.
3. Use `give Potions:glassBottle` and `give Fluid:Water` to obtain glass bottles and water respectively.
2. Press right-click to activate the station while holding it.
3. Brew each of the potions in the list below according to the given recipes.
4. Verify that each of them spawns and has the correct texture.

Brewing recipes (all recipes require a glass bottle):
* **All Speed Potion**: 2 walk-speed herbs, 2 swim-speed herbs, 2 jump-speed herbs, 0.5 water
* **Cure All Potion**: 5 anti-poison herbs, 4 water
* **Cure Poison Potion**: 2 anti-poison herbs, 1 water
* **Double Jump Potion**: 1 walk-speed herb, 1 swim-speed herb, 0.5 water
* **Heal Potion**: 2 healing herbs, 0.5 water
* **Health Boost Potion**: 4 healing herbs, 1 water
* **Jump Speed Potion**: 1 walk-speed herb, 1 swim-speed herb, 0.5 water
* **Poison Potion**: 2 poison herbs, 0.5 water
* **Regen Potion**: 2 regen herbs, 0.5 water
* **Swim Speed Potion**: 2 swim-speed herbs, 0.5 water
* **Walk Speed Potion**: 2 walk-speed herbs, 0.5 water

___

##Herb Generation Test (Not working yet)
1. Create a world with the following seed: `TODO`
2. After spawning, verify that all the herbs in the *Herb Tests* section spawn near you.
3. Verify that each of the herbs can be collected and that it has the correct texture.