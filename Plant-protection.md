Here we are mostly worried about coming weather, since it affects both possibility to apply plant protection operations and the possibility of disease or pest appearing. Of course also past weather affects to disease or pest appearing. 
If lot of rain and relatively warm, then plant diseases like mold may appear. 
If the weather is warm and dry, pests will appear.
[Thermal sum](https://en.wikipedia.org/wiki/Accumulated_thermal_unit) is defining factor. When thermal sum hits some value, after that some disease or pest can appear. 
For testing purposes, create imaginary pests and diseases having features (attributes) related to weather and causing appearance. For diseases, past rain is affecting to appearance. 

For example you might have an "imaginary disease number four" if weather has been 5 days rainy, and coming weather is also rainy, and that disease would have triggering thermal sum or 150 and that would also be filled in following 3'rd day for example, then you could fire alarm that "imaginary disease number four is gonna happen 3 day from now...". Or something like that. 

About plant protection operations: if really windy and if raining, then spraying can not be done. Also, because any living thing is developing by thermal sum, also plant protection operations are depending on thermal sum. 

In case there are more parameters needed from outside, assume that there is fieldSettings-subsystem, you can get those. 

```
FUNCTION plantProtectionPrediction()
   actualWeatherPast5Days = check past 5 days of weather
   predictedWeatherListFor5Days = get weather prediction for next 5 day
   currentThermalSum = get current thermal sum
   predictedPestAppearances = predictPestAppearance(currentThermalSum)
   predictDiseaseAppearance = predictDiseaseAppearance(currentThermalSum, pastRainPerDay)
   listOfProtectionDaysPossible = predictPossiblePlantProtectionDays(weatherListFor5Days)
   Delete previous predictions from database
   add new predictions to database
END FUNCTION

FUNCTION predictPestAppearance(currentThermalSum)
   
END FUNCTION

FUNCTION predictDiseaseAppearance(currentThermalSum, pastRainPerDay)
   
END FUNCTION

FUNCTION predictPossiblePlantProtectionDays(weatherListFor5Days)

END FUNCTION 
```

Edit the links below, change picture name to what you have uploaded to wiki images folder. Best to clone wiki locally and push up to master. Clone wiki to separate directory, not under your code repository. After done, you can remove this instruction text.
## Use case diagram
![Use Case Diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/ucase_.PNG "Logo Title Text 1")

## Class diagram
![Class diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/class_.PNG "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/sequence_.PNG "Logo Title Text 1")
