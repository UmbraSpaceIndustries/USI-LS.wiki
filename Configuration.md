USI-LS is highly configurable, and you can even create patches to extend life support functionality to parts from other mods.

## Settings

The below life support settings can be adjusted in Settings.cfg. If USI-LS detects more than one life support settings file, it will apply the most pessimistic version of each setting. 

	LIFE_SUPPORT_SETTINGS
	{
		SupplyTime = 324000			//How many seconds before Kerbals are affected by no supplies
		EVATime = 21600				//How many seconds before ill effects on EVA
		ECAmount = 0.01				//EC per Kerbal per second						
		SupplyAmount = 0.00075		//Supplies consumed per Kerbal per second
		WasteAmount = 0.00075		//Mulch produced per Kerbal per second
		NoSupplyEffect = 1			//Effect if a Kerbal has no supplies or EC
		NoSupplyEffectVets = 1		//Effect if a Kerbal is a vet and has no supplies or EC
		EVAEffect = 1				//Effect if a Kerbal exceeds EVA time		
		EVAEffectVets = 1			//Effect if a Kerbal is a vet and exceeds EVA time
		NoHomeEffect = 0			//Effect if a Kerbal becomes homesick
		NoHomeEffectVets = 0		//Effect if a Kerbal is a vet and becomes homesick
		HabMultiplier = 5			//Bonus to hab values (1 = default = 100% of the part's rated value)
		HomeWorldAltitude = 25000	//Altitude on Kerbin that negative effects are removed
		BaseHabTime = 1				//How long can 1 crew capacity support 1 Kerbal, expressed in Kerbal Months
		ReplacementPartAmount = 0	//How fast life support equipment and habs 'wears out'
		HabRange = 150				//How close we need to be to use other vessel's habitation modules and recyclers.
		EnableRecyclers = true		//Use resource recyclers?  Not the same as resource converteres like greenhouses!
		VetNames = Jebediah,Valentina,Bill,Bob	
	}

	//  SIDE EFFECTS:
	// 
	//  0 = No Effect (The feature is effectively turned off
	//  1 = Grouchy (they become a Tourist until rescued)
	//  2 = Mutinous (A tourist, but destroys a part of a nearby vessel...)
	//  3 = Instantly 'wander' back to the KSC - don't ask us how!
	//  4 = M.I.A. (will eventually respawn)
	//  5 = K.I.A. 

## Other Mods

You can use ModuleManager to create patches to add hab space, hab multipliers, and recyclers to parts from other mods. To see an example of how USI-LS does this for the stock parts, check the LSModule file. 

* For dedicated hab parts (no other generators, etc.): Kerbal Months should equal mass * 5; ReplacementParts = 100 * crew capacity + 100 * Kerbal Months. 
* For parts that act as hab multipliers (dedicated or bundled with other functions/converters), a multiplier equal to the tonnage works well.
* For recyclers, their percentage should be mass / crew capacity at crew capacity 5.  Increasing crew cap should result in an increase in mass. E.g. a 12-crew recycler that weighs 7.5 tons should have a recycler percentage equal to 7.5 / 12 = 62.5%. Recyclers require (per crew capacity) 0.2 EC with a cap of 75%. If water is used as an input the cap can be extended to 90%