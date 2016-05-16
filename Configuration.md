# Configuration (0.4.0)

There are two configuration files which control USI's settings, one for USI-LS and one for [USI Kolonization System] (https://github.com/BobPalmer/MKS/wiki). If you have both a Life Support Mod and the full MKS installed you will have two configuration files.

## Config File Locations
* \GameData\UmbraSpaceIndustries\LifeSupport\Settings.cfg
* \GameData\UmbraSpaceIndustries\Kolonization\Settings.cfg

## Example Life Support Config File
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
        NoHomeEffect = 1			//Effect if a Kerbal becomes homesick
        NoHomeEffectVets = 1		//Effect if a Kerbal is a vet and becomes homesick
        HabMultiplier = 1			//Bonus to hab values (1 = default = 100% of the part's rated value)
        HomeWorldAltitude = 25000	//Altitude on Kerbin that negative effects are removed
        BaseHabTime = 1				//How long can 1 crew capacity support 1 Kerbal, expressed in Kerbal Months
        ReplacementPartAmount = 0.000001//How fast life support equipment and habs 'wears out'
        HabRange = 150				//How close we need to be to use other vessel's habitation modules and recyclers.
        EnableRecyclers = true		//Use resource recyclers?  Not the same as resource converters like greenhouses!
        VetNames = Jebediah,Valentina,Bill,Bob	
    }

    //  SIDE EFFECTS:
    // 
    //  0 = No Effect (The feature is effectively turned off)
    //  1 = Grouchy (they become a Tourist until rescued)
    //  2 = Mutinous (A tourist, but destroys a part of a nearby vessel...)
    //  3 = Wanderer (Instantly 'wander' back to the KSC - don't ask us how!)
    //  4 = M.I.A. (will eventually respawn)
    //  5 = K.I.A. 

Under these default settings, a Kerbal consumes 16.2 'Supplies' per Kerbin-day, producing the same as Mulch.  He can last 15 days without supplies.  He can only EVA for 1 Kerbin-day.  Vets or regular Kerbals will turn into Tourists if not taken care of, at least until below 25 km altitude on Kerbin.  Habs and Life Support equipment need new 'ReplacementParts' at 1 every ~46 days.

## Common Configuration Changes

### Making your Orange Shirts (Veterans) immune to the dangers of Life Support

Set NoSupplyEffectVets, EVAEffectVets and NoHomeEffectVets to 0.

Note: If your Veteran has already been affected by any of these conditions, switching the configuration to 0 will not return your Veteran to their normal selves.  You will either need to recover, feed, or pamper them back to happiness or you will need to hack your save file to restore their profession.

### Disabling Habitation

The easiest way of disabling Habitation, is to simply make it so that there are no downsides to being homesick and tired of the vessel your kerbal is in.  Set both NoHomeEffect and NoHomeEffectVets to 0.

## Example Kolonization Config File

     KOLONIZATION_SETTINGS
     {
     	OrbitMultiplier = .1   \\Relative rate for research aboard orbital kolonies compared to surface
     	EfficiencyMultiplier = 10000  \\The square root of how much research must be done to provide a 100% boost
     	MinBaseBonus = 0.0  \\Safeguard to make sure you don't harm yourself
     	StartingBaseBonus = 1.0 \\A new base on a newly kolonized planet has this
     	ScienceMultiplier =  0.000005  \\Botany researched per second per hobo, yields Science
     	RepMultiplier =  0.00001   \\Kolonization researched per second per Pilot, yields Reputation
     	FundsMultiplier = 0.25  \\Geology researched per second per Engineer, yields Funds
     }




















