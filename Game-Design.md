# Winning
You will win the game when the bunny escapes from the pan and jumps off the stove. You will loose the game if the water, and thus the bunny, boils.

# Player Actions
* Accelerometers – You can knock the device to knock the pan from one hob to the next. This can be done in the four directions.
* Hob Switches – Holding you finger on a hob switch will turn it off.
* Tapping the pan lid – This will open or close the pan lid.

# Game Actions
* The game will turn the hobs on to try and boil the bunny.
* The bunny will try to climb out of the pan when the lid is open.
* When the lid closes, the bunny will fall into the pan and flail around for a while before trying to climb out again.

# Events
* When the pan is on a hob that is lit, the temperature in the pan will rise. This rise will be quicker when the lid is closed.
* When the pan is on a hob that is unlit, the temperature in the pan will drop. The drop will be slower when the lid is closed.
* When the pan Knocks up against the edge of the stove it will knock the bunny back into the pan and the lid will fall shut.
When the appropriate switch has been pressed for the required time the hob will turn off. 

# Levels
* The AI used to turn the hobs on can become quicker and cleverer as the levels increase.
* The rate at which the water changes can be changed in levels.
* The sensitivity of the accelerometers can be changed.
* The number of hobs can be changed.

# Behaviour
A hob stays hot after being turned off. Thus the water temperature in the pan will drop faster moving a pan to a cold hob, than turning the hob that it is on, off. The AI will get quicker at turning a hob back on, the longer that the pan is on that hob. This will ensure that not moving the pan will never win.
The bunny will always try and climb out of the pan, except when having just been knocked back into the pan by the closing of the lid. The bunny cannot open the lid from the inside.