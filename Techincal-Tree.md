# About
The technical tree adds in recipes for more items. It also uses the crafting skill from the skill tree to create higher tiers of items and blocks.

***
# Setup Information
Before testing these test cases, make sure to create a fresh new world using the JoshariasSurvival mod.

## Recipes
### Crafting Help
1. Open Mod Help by pressing P key
2. Verify that Help window opens and shows information about the mod
3. Click the Items tab at the top
4. Verify that all craft able items are shown and have icons

![ItemHelp](https://user-images.githubusercontent.com/47373656/57496250-834cfe00-7297-11e9-81f0-82905dc5c9a4.PNG)

5. Verify that hovering over an Item shows the name
6. Click on an item
7. Verify that the recipe is shown and hovering over all parts shows tool-tip

### Crafting Recipes in Inventory
1. Open Inventory (I key)
2. Verify Recipe icons appear on the right

![NoStationRecipes](https://user-images.githubusercontent.com/47373656/57495628-b772ef80-7294-11e9-992d-3aa350d42a64.PNG)

3. Click one of the recipes
4. Verify that the recipe is shown as well as hovering over all parts shows tool-tip

![RecipeAndTooltip](https://user-images.githubusercontent.com/47373656/57495647-cf4a7380-7294-11e9-8562-4abd9623ca21.PNG)

## Simple Crafting
### Crafting tool with no “Tool” required
1. Collect a loose rock from the ground by breaking it
2. Collect a stick by breaking leaves
3. Open Inventory (I key)
4. Place rock and stick in input
5. Verify that Crude Hammer appears and Assemble button is clickable
6. Click Assemble
7. Collect Crude Hammer from Output

![CrudeHammerCraft](https://user-images.githubusercontent.com/47373656/57495768-44b64400-7295-11e9-9cc9-e681c3cce4b9.PNG)

### Crafting tool with “Tool” required
1. Obtain two Crude Hammers from crafting one or:
	Press ~ key to open console
	Type “give CrudeHammer 2”
2. Open Inventory
3. Place one Crude Hammer into Input and the other into Tools
4. Verify that the Crude Axe appears and Assemble is clickable
5. Click Assemble
6. Collect Crude Axe

![CrudeAxeCraft](https://user-images.githubusercontent.com/47373656/57495880-c3ab7c80-7295-11e9-8c8a-109d15002623.PNG)

### Campfire
1. Obtain torch by crafting or using give command
2. Wait until night or set time to night using command
3. Verify that torch gives off light
4. Obtain campfire by crafting or using give command
5. Wait until night or set time to night using command
6. Verify campfire gives off large amount of light once placed compared to torch

![Campfire](https://user-images.githubusercontent.com/47373656/57495925-fe151980-7295-11e9-8ef0-9a0a0c3431b9.PNG)

### Crafting Assembly Table
1. Break one tree block
2. Open Inventory (I key)
3. Place wood block in Input
4. Verify Assembly Table appears and Assemble button is clickable
5. Click Assemble
6. Collect Assembly Table from Output

![CraftingAssemblyStation](https://user-images.githubusercontent.com/47373656/57495962-2d2b8b00-7296-11e9-8d5f-a8803410700c.PNG)

## Complex Crafting
### Using Assembly Table
1. Place Assembly Table in hot bar
2. Right clock any solid tile to place Assembly Table
3. Click E key on Assembly Table
4. Verify more recipes show up on right side of screen

![StationRecipes](https://user-images.githubusercontent.com/47373656/57496029-8693ba00-7296-11e9-9e07-130700b47063.PNG)

### Crafting without required Crafting level
1. Acquire two Assembly Tables using give command
2. Place down one Assembly Table
3. Open Assembly Table with E key
4. Place other Assembly Table into Input
5. Verify that Tool Assembly Table does not appear and there is no Assemble button

![CraftLevelTooLow](https://user-images.githubusercontent.com/47373656/57496091-c064c080-7296-11e9-8d99-553fa4633d2a.PNG)

### Crafting with required Crafting level
1. Open Skill tree with L key
2. Click Crafting
3. Click Start Training
4. Open console with ~ key
5. Enter command “finishTrainingEventualSkill”
6. Verify that crafting is now level 1

![CraftingLevelOne](https://user-images.githubusercontent.com/47373656/57496126-fbff8a80-7296-11e9-9cc5-9eb98726df0b.PNG)

7. Acquire two Assembly Tables using give command
8. Place down one Assembly Table
9. Open Assembly Table with E key
10. Place other Assembly Table into Input
11. Verify that Tool Assembly Table appears and Assemble button is clickable
12. Click Assemble
13. Collect Tool Assembly Table

![CraftingLevelGood](https://user-images.githubusercontent.com/47373656/57496133-0752b600-7297-11e9-93de-6e63fc2b0fa5.PNG)

### Hearth and Firebox interaction
1. Obtain Hearth and Firebox using give commands
2. Place down one Hearth next to one Firebox
3. Verify that both are cold by hovering over them and checking tooltip at the top of the screen

![ColdFirebox](https://user-images.githubusercontent.com/47373656/57496185-3bc67200-7297-11e9-9d02-2935b9e51b8e.PNG)
![ColdHearth](https://user-images.githubusercontent.com/47373656/57496187-408b2600-7297-11e9-9a48-41ce597592cc.PNG)

4. Obtain Plank using give command
5. Open Firebox with E key
6. Place Plank into Fuel
7. Exit Firebox
8. Verify that both are hot by hovering over them and checking tooltip at the top of the screen

![HotFirebox](https://user-images.githubusercontent.com/47373656/57496203-4ed94200-7297-11e9-9f10-cc3266232ea5.PNG)
![HotHearth](https://user-images.githubusercontent.com/47373656/57496209-5567b980-7297-11e9-8d8b-3d7a47e82c42.PNG)
