There are several steps that are needed to create the new villager profession in minecraft, this will go through them and i hope will provide the insight needed.

* Create a new Villager Profession class, by extending from VillagerProfession class
* Create a new Block to use as the PointOfInterestType
* Create a new Item to represent the Block. 
* Create a new PointOfInterestType to be used by the new VillagerProfession class, using the new Block you created.
* Create the various goals for the Profession by extending the Goal class.
* Register the PointOfInterestType, Goal, and Profession.