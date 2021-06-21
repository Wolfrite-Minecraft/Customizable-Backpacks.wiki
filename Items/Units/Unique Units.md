# Unique Units

## Filter Unit

Adds Filtering capability to other installed modules.
Adds 1 Complexity to the Control Category.
Adds an additional 0.5 Complexity to Control Category, after the first other module that has filtering capabilities.

- i.e 3 Modules that can be filtered in some way results in a complexity of 2.
  - First Filterable module is free, rest cost 0.5 Control Complexity.

## Advanced Filter Unit

Requires the Filter Unit.
Adds 2 complexity to the Control Category.
Enables more advanced settings for certain Units.

## Dank Unit

Requires a unit from the Storage Capacity Line.
Adds 1 Complexity to the Storage Category.

Allows each slot in the Backpack to store many more items, scaling with tier of Storage Capacity.
Items in each slot can also be lock, to prevent it from being fully emptied.

- Basic: 16x normal stack size.
- Advanced: 128x normal stack size.
- Elite: 1024x normal stack size.
- Ultimate: 8192x normal stack size.

## Unstack-able Unit

Requires the Dank Unit.
Adds 1 Complexity to the Storage Category.
Requires 8 FE/t.

Prevents storage of all stack-able items.
Stores 8x items per slot, on top of multiplier for Dank Storage.

## Recursive Unit

Requires a unit from the Storage Capacity Line.
Adds 6 Complexity to the Storage Category.
Allows storage of Customizable Backpacks inside.
Disallows storage of non-Customizable Backpacks inside.
Removes 24 Item slots.

Maximum Complexity for contained Customizable Backpacks is 75% of the tiers normal complexity, rounding down.
Contained Customizable Backpacks provide their functionality to parent backpack.

Open Contained Customizable Backpacks by clicking mouse button 3, customizable via options.

## Cubed Energy Unit

Adds 1 Complexity to the Storage Category.
Adds 1 Complexity to the Energy Category.

Allows Energy Cubes to be stored inside the Backpack.
Charges internal battery from Energy Cubes stored within.

## Integrated Gas Tank

Adds 2 Complexity to the Storage Category.
Adds 4 Complexity to the Gas Category.

Allows Gas Tanks to be stored inside the Backpack.
Allows stored gas tanks to be interacted with from other Units.

## Integrated Fluid Tank

Adds 2 Complexity to the Storage Category.
Adds 4 Complexity to the Fluid Category.

Allows Fluid Tanks to be stored inside the Backpack.
Allows stored fluid tanks to be interacted with from other Units.

## Inventory Cleaner Unit

Requires a unit from the Storage Capacity Line.
Adds 1 Complexity to the Collection Category.

Item are added the Backpack on pickup, instead of the players inventory.
Can be Filtered with the Filter Unit, using whitelist/blacklist, in combination with ItemStack and Tag.

## Extraction Unit

Adds 1 Complexity to the Collection Category.
Adds another 1 Complexity if a Fluid Storage or Gas Storage is applied, for a total Complexity of 3, if both A Fluid and A Gas Storage is applied.

Enables the "Extraction" Mode.
While in Extraction mode, Shift + Right Click Valid containers (Tanks, Chests, etc.) to extract items into the Backpack

Can be Filtered with the Filter Unit, using whitelist/blacklist, in combination with ItemStack and Tag.

## Insertion Unit

Adds 1 Complexity to Supplier Category.
Adds another 1 Complexity if a Fluid Storage or Gas Storage is applied, for a total Complexity of 3, if both A Fluid and A Gas Storage is applied.

Enables the "Insertion" Mode.
While in Insertion mode, Shift + Right Click Valid containers (Tanks, Chests, etc.) to insert items from the Backpack in the container.

Can be Filtered with the Filter Unit, using whitelist/blacklist, in combination with ItemStack and Tag.

## Construction Unit

Adds 1 Complexity to Supplier Category.
Adds another 1 Complexity if a Fluid Storage is applied, for a total Complexity of 2.

Enables "Fluid Construction" mode, Right Click to place selected fluid.
Enables "Construction" mode, Right Click to place selected block.

Select Fluid/Block by holding Ctrl and scrolling with mouse wheel while holding Backpack.
Selection of Fluid/Block can be Filtered with the Filter Unit, using whitelist/blacklist, in combination with ItemStack and Tag.

## Engineer Unit

Requires the Construction Unit.
Adds 1 Complexity to Supplier Category.

Enables "Engineering Construction" mode,

- Right Click a Cable, Pipe, Tube, Transporter or Conductor, to place another of the same type from the backpack.
- Right Click any non Cable, Pipe, Tube, Transporter or Conductor, to place selected type from the backpack.
  - Uses highest possible tier of the selected type.

Select Type by holding Ctrl and scrolling with mouse wheel while holding Backpack.
