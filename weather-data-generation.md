We as developers want to generate weather data for system testing purposes. Temperature data is generated for whole growing season (from early spring to late autumn): daily minimum and maximum. We will use gaussian curve and randomizing to generate temperatures. Data should be as close as possible to normal temperatures in Finland. 

Data is generated for every date between dates 1.3.2020 and 20.11.2020. 
Weather data temperature generation must be done for minTemp and maxTemp with following function: 
f(x) = (sin(2 * π * (x - 1/4)) + 1) / 2 
This function gives values from 0 to 1. Calculate temperatures of the day as follows: 
maxTemp = f(x) * 25, 
minTemp = f(x) * 10

For every date record (embedded dictionary) in weatherData, randomize both minTemp and maxTemp as follows:
generate random value between -7 and +7 and add it to maxTemp
generate random value between -5 and +5 and add it to minTemp
If minTemp is now bigger than maxTemp, swap the values (make sure that the maxTemp has the bigger value and minTemp has the smaller value) https://en.wikipedia.org/wiki/Swap_(computer_programming)

There is also need to have knowledge on following: during winter has there been times when temperatures have been around -20 for one week and no snow on the ground. Also there is need to know if Autumn has been long and warm. 