# General description on fertilization
Fertilization is put to field via drip irrigation.
The fertilization must have different levels. when cropping season, much more nitrogen must be delivered. When cropping season has not started, not much nitrogen needed. 
Irrigation volume changes. Flow is steady but it is about how many times per day it is done. fertilization is done once per day. There must be enough water for irrigation per day so that "johtoluku" stays low enough.
# Programming 2 task is about predicting. 
If weather forecast has lot of rain, then irrigation can not be done. 
1. "johtoluku" need to be kept low enough
2. Depending on season start, different kind of fertilization needed. 
3. need to make fertilization prediction for one week NPK (nitrogen, Phosphor, Kalium)
fertilization is connected to weather prediction, season start (before season different  fertilization)

Forecast for fertilization must be done for next 5 days. 
Test data needed: rain, sun 


```
FUNCTION FertilizationPrediction5days()
   Check the current date
   Ask season status
   Get weather forecast for 5 days (Gabor)
   Ask Irrigation prediction according to weather for next 5 days
   by season and weather calculate fertilization need for next 5 days
   according to daily irrigation need, calculate "johtoluku"
   if "Johtoluku" too high: warning? allocation of fertilization to next day or day before?

END FUNCTION
```
