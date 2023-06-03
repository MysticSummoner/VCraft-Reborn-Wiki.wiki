# Swallowing Overview
Pressing the swallow keybind ("n" by default), will attempt to swallow any prey that is in front of you. Upon successfully finding a suitable prey, you will begin to swallow them, noted by the increase in the swallow counter. You'll have to swallow down your prey 1 unit at a time, all the way up to their total size.

# Finding a Target
There are multiple things that can decide if a target can be eaten. The reasons a prey might not be able to be eaten are:
1. Swallowing the prey would put your current belly size over it's max capacity
2. You spat up a prey too recently
3. It would exceed the hard limit of 20 prey
4. The prey had been spit up by a pred too recently
5. There are special limitations on the prey

The current prey with special limitations are: Vex (can fly through things, therefore cannot be eaten), Wither (needs a special charm).

# Swallowing Speed
You'll swallow faster depending on how far up you're looking. Looking all the way up will let you swallow at your max speed, while looking all the way down will only let you swallow at 15% of your max speed, following an exponential curve function. So to ensure you get meals down as fast as possible, make sure to always look up!