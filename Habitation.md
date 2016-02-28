Kerbals can only stay in a confined space for so long. How long exactly is determined by several factors:

* The amount of space in the vessel
* Any "hab multiplier" parts on the vessel
* Number of kerbals aboard
* Level of wear

Hab time is measured in "kerbal-months" (each of which is equivalent to thirty six-hour "kerbal-days"). If a vessel has 3 kerbal-months, one kerbal can remain aboard for 3 months before Bad Things happen - or two kerbals can remain aboard for 1.5 months, or three kerbals for 1 month, etc. 

## Habitat Space

Each seat provides one kerbal-month of hab time. In addition, specialized hab parts provide additional kerbal-months - for example, the Hitchhiker Can provides 12.5 extra kerbal-months. 

Part|Source|Mass|Crew Capacity|Additional Kerbal Months
|---|---|---:|---:|---:
Hitchhiker Storage|Stock|2.500|4|12.50
Habitat Inflatable (Surface)|UKS|0.750|4|3.75
Habitat Inflatable (Orbital)|UKS|1.250|10|6.25
Karibou Cockpit|Karibou|3.000|3|1.00
Karibou Shelter|Karibou|0.240|2|1.20

## Habitat Multipliers

The kerbal-months provided by your hab space is multiplied by the vessel's total hab multiplier value. A vessel has a base hab multiplier of 1; any additional multipliers provided by parts are added to that to get the vessel's final multiplier.

For example, a Cupola has a multiplier of 1.76. If a vessel has two Cupolae, its final multiplier is 1 + (1.76 * 2) = 4.52.

Part|Source|Habitation Multiplier
---|---|---:
Cupola Module|Stock|1.76
Aeroponics Module|UKS|1.25
Kerbitat Module|UKS|3.00
Karibou Crew Cabin|Karibou|3.00

## Crew Size

The total kerbal-months provided by the vessel's hab space and multipliers is then divided by the total number of kerbals aboard to determine the number of months that the crew has before consequences occur.

## Wear

Over very long durations, hab parts will gradually wear out, decreasing their effectiveness. This is typically only a factor over timescales significantly longer than a vessel's actual hab time - for example, a space station with a rotating crew would eventually be impacted by wear. 

Wear can be reversed by using an EVA engineer to "perform maintenance" (via the right-click menu) on each affected part. This requires and consumes nearby MaterialKits.

Wear is disabled by default in USI-LS, though having UKS installed will enable it.