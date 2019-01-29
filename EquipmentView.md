EquipmentView is an InGameWindow which shows what items are equipped where.

When calling the constructor the size and properties of an InGameWindow are set. then it sets 3 EquipPlace to a hashMap, a right, a left and a body. then in those 3 places it sets the weapon, shield and armor variables from PlayerComponent and then adds the InGameWindow to the main window.

setItem gets the texture of the equipped items and puts them into the right place according to the EquipPlace