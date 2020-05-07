# General description on fertilization
Fertilization is put to field via drip irrigation.
The fertilization must have different levels. We are considering only Nitrogen, other nutrients we do not care about. when cropping season, much more nitrogen must be delivered. When cropping season has not started, not much nitrogen needed. When cropping season ends, Nitrogen levels are lowered. 
Irrigation volume changes. Flow is steady but it is about how many times per day it is done. fertilization is done once per day. There must be enough water for irrigation per day so that "johtoluku" stays low enough.
# Programming 2 task is about predicting. 
If weather forecast has lot of rain, then irrigation can not be done. Irrigation prediction need to be asked from another subsystem inside our application. function name is irrigationPrediction5Days. Subsystem is [Irrigation volume prediction](https://github.com/veponen/StrawberryFields/wiki/Irrigation-volume-prediction)
1. "johtoluku" ([conductivity](https://en.wikipedia.org/wiki/Conductivity_(electrolytic))) need to be kept low enough. 
2. Depending on season start, different kind of fertilization needed. 
3. need to make fertilization prediction for one week NPK (nitrogen, Phosphor, Kalium)
fertilization is connected to weather prediction, season start (before season different  fertilization)

Forecast for fertilization must be done for next 5 days. 
Test data needed: heat, degrees in celcius. Warmer the weather, faster plant is growing so more nutrients the plant will use.

In case there are more parameters needed from outside, assume that there is fieldSettings-subsystem, you can get those.

```
FUNCTION FertilizationPrediction5days()
   Check the current date
   Ask season status
   calculateFertilizationForNext5Days()
   according to daily irrigation need, calculate "johtoluku"
   if "Johtoluku" too high: warning? allocation of fertilization to next day or day before?
END FUNCTION

FUNCTION calculateFertilizationForNext5Days()
   Get weather forecast for 5 days (Gabor), spesifically get temperature: hot => more salty water.
   gramsOfSalt[5] = getAmountOfSalt(temperatureForNext5Days) # amount of salt for 5 days in a list
   # Ask Irrigation prediction according to weather for next 5 days
   litresOfWaterForNext5Days[5] = irrigationPrediction5Days() # this is from other module
   by season and weather calculate fertilization need for next 5 days
END FUNCTION

FUNCTION getAmountOfSalt(temperatureForNext5Days)
   if more 15 degrees => hot weather 
   if hot weather amount of salt is multiplied 1,5
   for every kg harvested from the field 2 gram of salt needed to put back to field. 
   bell curve used for predicting crops. 
   we need to know where are we in the season, is current date day 4 for example.
   return a list of salt for next 5 days, each day amount of salt. 
END FUNCTION

FUNCTION askSeasonStatus()
   gives back if we are on cropping season
END FUNCTION

DUMMY FUNCTION irrigationPrediction5Days()
   # THIS is defined elsewhere. we assume to get total litres for one day.
END FUNCTION
```

Edit the links below, change picture name to what you have uploaded to wiki images folder. Best to clone wiki locally and push up to master. Clone wiki to separate directory, not under your code repository. After done, you can remove this instruction text.
## Use case diagram
![Use Case Diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/ucase_.PNG "Logo Title Text 1")

## Class diagram
![Class diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/class_.PNG "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/sequence_.PNG "Logo Title Text 1")

