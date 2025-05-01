When a Simple Store Lite is run with an empty Custom Data field, it will write a default configuration of all the relevant items in the game. The names used are internal and can differ from what the player sees e.g. Thrust is Thruster Component. The prices are calculated using the same method as the game and are the minimum the game will accept for buy offers. Sell orders can be set at any value except 0. If a price adjusting mod is used, then these prices will be used instead.

```Note: There is an in-game hardcoded limit of 30 items in the store. If you sell 15 you can only buy 15.```

```Note: If item names contain [ or ] they will be replaced by { and } in the config as [ and ] are reserved characters in INI configurations. This is only in Simple Store and does not change the in-game names.```

### RefreshPeriodMins
RefreshPeriodMins is the period in minutes that the store contents are refreshed. The default and minimum period is 10 minutes.

### Item Buy/Sell settings
Items are divided into sections based on their type e.g. [Ore] [Ingot] etc.
Each item's buy and sell prices and amounts can be set independently, so it is possible to sell an item and not buy the same item.
The format is;

**BuyAmount:BuyPrice,SellAmount:SellPrice**

If the amount is greater than 0 then the item will appear in the store; it is not possible to have a price of 0 as the game will not accept it. 

If there is an error in the item lines format, the store block will turn off, and the lines will be marked with the suffix "<Error" Correcting the formatting and starting the block will clear the markers.

Example:  
[Ore]  
Stone=10000:10,100000:5  
The store will create a buy offer for 10000 stone ore at 10 SC each and a sell order for 100000 stone ore at 5 SC each
Buy amounts are limited to the quantity in the store's inventory. If you have 500 Stone in the inventory, only 500 will be offered instead of 10000.

**Item Auto-Resell**
It is possible to resell items sold to the store using the "A" option in the buy amount. 

Examples:  
[Ore]  
Stone=A:10,1000:5  
The store will create a sell order for 1000 stone ore at 5 SC each, and there is no stone in the inventory. No buy offer will be created. A player sells 500 stone to the store, and at the next refresh, the store will create a buy offer for 500 stone ore. A player buys 400 stone ore, and at the next refresh, a buy offer for 100 stone ore will be created.
