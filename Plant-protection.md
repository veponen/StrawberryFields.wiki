Here we are mostly worried about coming weather, since it affects both possibility to apply plant protection operations and the possibility of disease or pest appearing. Of course also past weather affects to disease or pest appearing. 
If lot of rain and relatively warm, then plant diseases like mold may appear. 
If the weather is warm and dry, pests will appear.
[Thermal sum](https://en.wikipedia.org/wiki/Accumulated_thermal_unit) is defining factor. When thermal sum hits some value, after that some disease or pest can appear. 
For testing purposes, create imaginary pests and diseases having features (attributes) related to weather and causing appearance. For diseases, past rain is affecting to appearance. 

For example you might have an "imaginary disease number four" if weather has been 5 days rainy, and coming weather is also rainy, and that disease would have triggering thermal sum or 150 and that would also be filled in following 3'rd day for example, then you could fire alarm that "imaginary disease number four is gonna happen 3 day from now...". Or something like that. 

About plant protection operations: if really windy and if raining, then spraying can not be done. Also, because any living thing is developing by thermal sum, also plant protection operations are depending on thermal sum. 

In case there are more parameters needed from outside, assume that there is fieldSettings-subsystem, you can get those. 

```
class PlantProtection()

 city = input city
 humidity = 55

FUNCTION actualWeather()
 frequency=24
 api_key = '4a6f862204ea4ff4962120500200405'
 hist_weather_data = retrieve_hist_data(api_key,location_list,start_date,end_date,frequency,location_label = 
 False,export_csv = True,store_df = True)
END FUNCTION


FUNCTION SumRainPerDay()
 make sum of Rain Per Day from actualWeather()
END FUNCTION


FUNCTION predictPestAppearance(currentThermalSum)
  if SumRainPerDay() < 50:
     return 1
  elif SumRainPerDay() >=50 and SumRainPerDay() <=80:
     return 2
  elif SumRainPerDay() >80:
     return 3
   
END FUNCTION

FUNCTION predictDiseaseAppearance(currentThermalSum, pastRainPerDay)
   risk = PlantProtection.predictedPestAppearances()
   TermalSum = PlantProtection.currentThermalSum()
   make if and return low/medium/high posibility to appear a disease
END FUNCTION


FUNCTION listOfProtectionDaysPossible()
 humidity = 77
 CloudCover = 50
 if  row[humidity] <= humidity and row[CloudCover] <= CloudCover
  print List of protection days possible row[date]
END FUNCTION 

actualWeatherPast5Days = check past 5 days of weather
predictedWeatherListFor5Days = get weather prediction for next 5 day
currentThermalSum = get current thermal sum
predictedPestAppearances = predictPestAppearance(currentThermalSum)
predictDiseaseAppearance = predictDiseaseAppearance(currentThermalSum, pastRainPerDay)
listOfProtectionDaysPossible = predictPossiblePlantProtectionDays(weatherListFor5Days)
   add new predictions to database
END FUNCTION

```


## Use case diagram
![Use Case Diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/case_diagram.PNG "Logo Title Text 1")

## Class diagram
![Class diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/class.PNG "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/sequence_.PNG "Logo Title Text 1")
