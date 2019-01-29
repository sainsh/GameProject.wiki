InventoryView is an InGmeWindow which shows the items the player has

when calling the constructor the size and properties of an InGameWindow are set. then it creates 30 item slots in a hashMap and then adds a listener to the hashMap. If an item is added the listener calls the addItem method. if an item is removed, the listener removed the item and sets the slot as free

getNextFreeSlot return the first free slot in the hashMap

addItem finds the texture of the item and adds it to the inGameWindow. it also adds a mouseClicked event for the item, which equips the item to the player.