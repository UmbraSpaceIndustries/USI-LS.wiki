Do you need a Lab to recycle supplies? What about that greenhouse? They add a flat amount of mass but is it always worth it? Well it depends on if you are taking just 1 kerbal, or 2-5 kerbals on your trip. All of the day amounts below don't include the 15 day grace period at the end. So if something is listed as good for 28 days of life support you can actually get by for 43 days. You might want to ignore that to leave you a buffer for a bad transfer or count on that 15 days for a crew of 5 since it reduces your load by 75 Kerbal-days.

# Fundamentals #

Before we get to the meat we need to go over storage. The mini-pack and inline supply tanks all have a dry mass of their max supplies .0002. So 5 mini-packs has the same dry mass and the same max supplies as the 1.25 inline tank. 9 1.25 tanks per 2.5. 3 and a third 2.5 tanks per 3.75 tank. That means that if I want to bring 5,250 supplies it is best to bring 1 2.5 tank, 1 1.25 tank and 3 mini-packs (4500+500+100\*3=5,300). Fertilizer only comes in mini-packs. All converters have mulch storage so you don't need to worry about adding more.

Kerbals use 16.2 supplies per day. Kerbals with a Mobile Processing Lab use 4.86 supplies per day instead. 1 unit of fertilizer counts as 8.5 units of supplies when run through a converter. When checking to see how many Kerbals a converter can sustain figure out the consumption per day for a Kerbal after recyclers and then compare to the output of supplies per day for your converter.

# 1 Kerbal #

1 Kerbal needing life support for 28 days or fewer had might as well just haul his supplies. 16.2 supplies per day for 28 days is 453.6 supplies which fits in a 1.25 inline tank for a total mass of .5536 tons. Once your supply count drops to 400 or below start using mini-packs instead to save on dry mass.

1 Kerbal needing life support for 29 days up to 2,181 days should use the smaller greenhouse. A greenhouse with 16.2 units of supplies and 53.4 units of fertilizer has a mass of .5696 tons and will cover the kerbal for 29 days. A greenhouse with 16.2 units of supplies and 100 units of fertilizer along with 4,054.9 units of fertilizer stored in 41 mini-packs has a mass of 5.4911 tons and will cover the kerbal for 2,181 days.

1 Kerbal needing life support for 2,182 or more days should use the smaller greenhouse and a Mobile Processing Lab. A greenhouse with 4.9 supplies and 100 units of fertilizer along with 1,147.1 units of fertilizer stored in 12 mini-packs plus the MPL has a mass of 5.492 tons and will cover the kerbal for 2,182 days.

# 2-5 Kerbals #

2-5 Kerbals needing life support for 117 kerbal-days (58.5-23.4 actual days) or fewer had might as well just haul their supplies. 16.2 supplies per day for 117 Kerbal-Days is 1,895.4 supplies which fits in three 1.25 inline tanks and 4 mini-packs for a total mass of 2.2754 tons.

2-5 Kerbals needing life support for 118 kerbal-days (59-23.6 actual days) up to 1,305 kerbal-days (652.5-261 actual days) should use the larger greenhouse. A large greenhouse with 57.8 units of supplies and 227.2 units of fertilizer has a mass of 2.285 tons and will cover them for 118 kerbal-days. A large greenhouse with 57.8 units of supplies and 500 units of fertilizer along with 1,985.3 units of fertilizer stored in 20 mini-packs has a mass of 4.9431 tons and will cover them for 1,305 Kerbal-Days.

2-5 Kerbals needing life support for 1,306 kerbal-days (653-261.2 actual days) or more should use the smaller greenhouse and a Mobile Processing Lab. A small greenhouse with 57.8 units of supplies and 100 units of fertilizer along with 646.2 units of fertilizer stored in 7 mini-packs plus the MPL has a mass of 4.944 and will cover them for 1,306 kerbal-days.

# The Math #

So you care to see how we found that information? Want to know how to figure it out with parts other than the parts included in USI-LS? First we need to define terms. D is just the Karbal-days that you need the supplies to last. R is the rate of consumption per day. M is the mass of static parts such as the greenhouse or MPL. Now here is the formula:

Mass = D\*R\*.001 + Ceiling(D\*R/100)\*.02 + M

The first part of the sum covers the actual supplies you are carrying. The second the containers you are using to carry them. The third is the cost of your converters and recyclers. The ceiling function is there because the moment you go beyond the tank limit of your tank you need a whole new one for the next 100 supplies. This means that there are jumps in the equation if you were to graph it. However, for the sake of estimation you can simplify your equation by removing the Ceiling and get the following:

Mass = D\*R\*.001 + D\*R\*.01\*.02 + M  
or  
Mass = D\*R\*.0012 + M

Well now that is just a simple linear equation. So what happens when we start messing with the variables? D is set by your mission so we will consider constant. So to find the most efficient mass we are going to tweak R and M. R is normally 16.2 but is modified by both recyclers and converters. For a recycler of 70% efficiency you multiply 16.2 by (1-.7) to get your new R (4.86 in this case). When using a converter you only need a days worth of supplies to start with and the rest is fertilizer which always divides your rate by 8.5. So now instead of supply storage you are using Fertilizer storage. Every time you decrease R you are increasing M for the cost of the recycler or converter, meaning they are better for long term missions. The last caveat is for storage. If your recycler or converter comes with storage for supplies or fertilizer you don't need to add the dry mass of containers for that amount. It is easier to just reduce M by .02 for every 100 supplies or fertilizer you need up to its storage so it gets picked up in the middle term of the equation.

To finish we can look at the formulas for 1 kerbal as an example.  
Mass Supplies = D\*16.2\*.0012 + 0  
Mass MPL = D\*4.86\*.0012 + 3.5  
Mass Greenhouse = 16.2\*.001 + ((D-1)\*16.2/8.5)\*.0012 + .48  
Mass MPL+Greenhouse = 4.86\*.001 + ((D-1)\*4.86/8.5)\*.0012 + 3.98  

Just the supplies has 0 for M and the steepest slope. The MPL adds a huge constant mass and has the second steepest slope. The greenhouse adds a small flat mass but has the second best slope. The initial 16.2\*.001 is the mass of the first day of supplies and since the first day is covered directly by supplies we only need fertilizer for the second day on, hence the D-1. We also reduced the mass of the greenhouse from the base .5 to .48 to account for the fact that the first 100 fertilizer is stored in the greenhouse itself. The MPL and greenhouse combined have the worst flat mass tax but the best slope.
