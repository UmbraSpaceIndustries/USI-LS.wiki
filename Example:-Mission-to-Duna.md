Your kerbals have gotten bored with exploring the Mun and Minmus and they want to visit another planet. Wernher determines that Duna is the best choice. He calculates that the round trip will last 1150 days and asks you to plan the life support requirements for a crew of three. 

## Supplies

Each kerbal will consume 10.8 kg of `Supplies` per Kerbin-day. (`Supplies` represent all of the water, oxygen, and food that kerbals need to survive.) That means the trip will require 10.8 kg of `Supplies` per kerbal per day * 3 kerbals * 1150 days = 37,260 kg of `Supplies`, or 37.26 metric tons (not counting the containers to hold them)! Surely we can do better than that!

### Recyclers

If we bring along a science lab, we can borrow some of its chemistry equipment to recycle most of our life support materiel, greatly reducing the `Supplies` we need to bring. 

The [MPL-LG-2] (http://wiki.kerbalspaceprogram.com/wiki/Mobile_Processing_Lab_MPL-LG-2) includes a life support recycler rated for 50% efficiency for up to four kerbals. That means it reduces our three kerbals’ consumption of `Supplies` by 50%. We now need only 50% of what we needed before: 37.26 tons * 50% = 18.63 tons.

Since the lab itself weighs 3.5 tons, we’re now planning to haul 22.13 tons of equipment and `Supplies` to keep our crew alive. That means we’re already saving 37.26 - (18.63 + 3.5) = 15.13 tons! Just remember to switch on the Life Support function for the lab once the kerbals are aboard - it consumes 0.26 `ElectricCharge` per second.

We can still do better, though…

### Converters

If we bring along a greenhouse, our kerbals can grow their own `Supplies` during the trip using the `Mulch` they produce (from consuming `Supplies`) and a little bit of fertilizer. This will allow us to reduce our mass requirements even more.

The Nom-O-Matic 5000 can produce up to 2.8512 kg of `Supplies` per day from 2.59 kg of Mulch and 0.26 kg of `Fertilizer`. The `Mulch` we get for “free” since our kerbals produce it as waste. That means that bringing along `Fertilizer` to grow `Supplies` reduces our mass by a factor of 2.8512 / 0.26 = 11. So instead of bringing along 18.63 tons of `Supplies`, we can instead bring along 0.89424 tons of `Fertilizer`.

Our total life support mass is now:
* 3.5 tons for the science lab, for its recycler
* 0.154 tons for the greenhouse
* 0.89424 tons of `Fertilizer`

You’ll also need to bring along a handful of Supplies so that the crew can make some Mulch for the greenhouse to start working. And don’t forget to to turn on the greenhouse, either! (The button is labeled “Agroponics”.) It will consume 0.26 `ElectricCharge` per second.

## Habitation 

_The following still reflects 0.5 numbers; it has not been updated for v0.7_

The crew has reluctantly accepted that they’ll be eating food farmed from their own waste, but they’re not willing tolerate cramped quarters for the trip - it’s more than two and a half years long, after all. They’ll need some space to stretch their legs.

### Habitat Space

A kerbal can sit in her crash couch for 30 days before getting grumpy. The Hitchhiker Storage Can has additional habitation space above and beyond just its seats: 12.5 kerbal-months (or 375 kerbal-days) per can (plus 120 kerbal-days since it has four seats). Our crew requires 3 kerbals * 1150 days = 3450 kerbal-days of habitat space to avoid getting grumpy. That means we’d need seven hitchhiker cans to give our crew enough space.

Again, we can improve on this…

### Habitat Multipliers

Some activities really help kerbals relax and forget about the stresses of being cooped up in a spaceship. They seem to love staring out the window, for example - the bigger the better. Happily, we have some very big windows in the Cupola Module, which acts as a multiplier for our habitat space. 

The cupola has a hab multiplier value of 1.76. (Hab multipliers are additive, and the vessel has an intrinsic multiplier of 1; so if a vessel has one cupola, its hab space is 2.76 times more effective.) That means that for each cupola we include, we reduce the number of hitchhiker cans we need.

Here are some configurations that will give us at least 3450 kerbal-days of total habitation time:

Cupola|Hitchhiker|Kerbal-Days|Mass
---|---|---|---:
0|7|3465|17.50
1|3|4181|9.26
2|2|4746|8.52
3|1|3674|**7.78**
8|0|3619|14.08

In this case, having three cupolae and one hitchhiker can will save us the greatest mass; though you may prefer another configuration - for example, having two of each will give us the largest safety margin in case the trip takes longer than expected.

Note: 

This example was prepared before the distinction between Hab time and Home time. These calculations pertain to the calculation of the necessary Home time. The Kerbals will start with 3674 kerbal-days of Hab time and Home time with the selected configuration. Home time will decrease by 3450 kerbal-days over the course of the mission.

If the mission plan calls for a separate lander, note that the lander will need to provide enough Hab time to carry the kerbals down to the surface and return to the main ship in orbit. Home time will be unaffected by the time spent on the lander. Hab time will reset upon returning to the main ship.