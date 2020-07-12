When a door opens is controled by conditions. These can return a boolean value when checked or under specific circumstances a null value. This is important when dealing with custom evaluators.

Please see [Evaluator](Evaluator) for further information how the plugin determines the door state.

A door can have a condition of each condition group. Currently the plugin has 5 condition groups with 1 to 4 conditions.

## Item Conditions Group
Item conditions requires the player to have a key item.  
The key items can be consumed to open the door. The item will only be consumed, when the door opens. E.g. The item will not be consumed when the player has the item but is not in the range of the door.  
The item similarity is determined by its type and meta. Meta means e.g. name, lore, enchantments.

### Item Block
This condition will open the door when the player clicks on a block with the key item.

### Item Click
This condition will open the door when the player makes any interaction with the key in its hand. E.g. Placing or clicking in the air.  
Its highly recommend to combine this with another condition like proximity or region.

### Item Holding
This condition will open when the player holds the item in his main or off hand.  
Its highly recommend to combine this with another condition like proximity or region.

### Item Owning
This condition will open when the player has the item in his inventory.  
Its highly recommend to combine this with another condition like proximity or region.

## Location Condition Group
Location conditions require the player to be at a specific point in the world.

### Region
The region condition requires the player to be inside a specific world guard region.  
*Hint: You will need world guard for this...*

### Proximity
The proximity condition requires the player to be in a specific region around the door center.  
The range can be defined in three dimensions and can have different sizes in x,y and z axis.  
The form of the region can be elipsoid, cuboid or cylindrical.

## Permission
The permission conditions requires the player to have a specific condition.  
Its highly recommend to combine this with another condition like proximity or region.  

## Time
The time condition will open and close the door at specific times.  
You can use the `force` parameter when you want, that the door closes in the closed time again, when the door was opened.

## Weather
The weather condition will open and close the door based on the weather.  
You can use the `force` parameter when you want, that the door closes in the closed condition again, when the door was opened.  
*Hint: The door will not close when it cant rain at the location. This is determined based on the biome and the height*