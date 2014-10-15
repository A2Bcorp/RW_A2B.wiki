Below are a couple of in-game screen shots to illustrate possible uses for the A2B system. The range of applications is of course only bounded by your imagination - these examples are merely intended to get you thinking about what YOU will do with the A2B system !

## 1) Semi-automated farms ##

In this example, A2B Conveyor Belts are used to carry freshly harvested potatoes, berries and cotton cloth to a) the kitchen area and b) the tailor bench. 

![Ex1_overview](https://github.com/noone57/RW_A2B/blob/master/Screenshots/Ex1_overview.png)

Two Loaders feed a single belt line to the South of the field area. Having multiple Loaders for a single belt line can become very useful when you have multiple haulers-colonists. If you have one 1 Loader, it will be booked by the first hauler, and the other haulers will then carry the food/cloth all the way to the far-away stockpile. Having two Loaders (or more) ensures that one will be free at all times.

The belt line goes underground and around the South side of the colony's living quarters. It then delivers cloth next to the tailor bench and food next to the kitchen (via a Selector unit set-up appropriately). Teleporter/Receiver pairs are used to maintain easy colonist passage throughout the colony, and also to 'go underground' without creating an opening in the mountain (i.e. no new possible raiders entry point!). 

![Ex1_fields](https://github.com/noone57/RW_A2B/blob/master/Screenshots/Ex1_cotton_fields.png)

![Ex1_tailor_bench](https://github.com/noone57/RW_A2B/blob/master/Screenshots/Ex1_tailor_bench.png)

### Some points about stockpile priorities ###

In this example, both loaders are set with the 'important' priority settings. The tailor bench area and the kitchen area then illustrate two possible implementation of 'long-term storage' stockpiles connected to A2B belts. 

For the tailor bench, a cloth stockpile (in pink) was created next to it - but NOT next to the Unloaders that will therefore drop items on the floor OUTSIDE of any stockpile. It is then up to your colonists to haul the cloth to the near-by cloth stockpile. Note that the cloth stockpile MUST be set to the same priority as the belt loader (i.e. 'important' in this case). Otherwise, your colonists will either pick-up cloth at the Unloader and bring it back to the Loaders or by-pass the belt system altogether !

For the kitchen area, a 1x1 stockpile area (yellow) was created right next to the Unloader. It gives the cook an direct access to food, and when all the berries are used (in the screenshot below), the belt will automatically drop and release potatoes. Because the food is stored on the belt system itself, this approach avoids the need to create large food stockpiles near the kitchen. The A2B belt system in fact acts as a 'raw food dispenser' !

The main difference between the 'kitchen stockpile' and the 'tailor bench stockpile' approaches is that for preparing a meal, the cook requires LESS food than is typically carried by the A2B belts (and stored in the 1x1 stockpile). Hence, the cook does NOT require access to the entire raw vegetables existing at any given time - most of which can then be 'stored and locked-up' and the A2B Belts. On the other hand, tailor recipes do require MORE cloth than is usually carried by the A2B belt within one unit - it is therefore important for your tailor-colonists to have access to the entire cloth material existing (hence the need for a larger stockpile which MUST be filled by hand). 



