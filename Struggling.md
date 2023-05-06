# Struggling Overview
The moment you start swallowing a mob, they'll start struggling. Unlike previous versions, this won't actually deal damage to you, but will instead increase the overwhelmed value. The overwhelmed value has a maximum of 100 and the higher it is, the worse effects for the player are. You will also gain a higher slowness penalty if you are too overwhelmed.

# Mobs Escaping
If the overwhelmed value is high enough, mobs can actually escape from you. This chance is determined by how large the mob is, their current health, and how overwhelmed you are. When a mob escapes, you'll be unable to swallow another mob for 10 seconds and the escaped mob will gain 20 seconds of immunity from anyone swallowing them.

# Losing and Negating Overwhelmed
Overhwlmed will decrease naturally depending on how much under your max size you are. When completely empty, your overwhelmed will drain extremely fast. If you want to slow how fast you are gaining overwhemed, simply have both hands empty, crouch, and look down. This will activate a belly rubbing state where all overwhelmed gain will be reduced by 35%.

# Exact Numbers
Overwhelmed gain is calculated based upon [10 * % mob takes of of your max size * mob's current health %]. This means a mob that is the same as your max size that is at full health will struggle for 10 overwhelmed.

Escape chance is calculated by [((Overwhelmed value - 50) / 2) + (30 * % mob takes of of your max size) - ( 30 * missing health % of mob)]. The number created by this calculation is a chance out of 100 that the mob escapes on a struggle. This gives a relative maximum chance of 45% of a mob escaping if the overwhelmed value is 100, the mob is the size of your max size, and is perfectly healthy.