As sofware developers we want to create strawberry crops data for system level testing. 

Strawberry crops data is generated between dates 1.7.2020 and 1.8.2020. 
Maximum harvested strawberry crops for test purposes is 1000 kg. 
Generate strawberry crops with following function: f(x) = (sin(2 * π * (x - 1/4)) + 1) / 2
This function gives values from 0 to 1. Calculate crops of the day as follows: 
harvest = f(x) * 1000
Then the harvest amount need to be randomized: add a random number to it. The random number must be between -20 and +20. Calculated harvest obviously cannot be negative, so if that happens save 0 as harvest for the day.

We must be able to change initial harvest amount and dates of crops data generation.