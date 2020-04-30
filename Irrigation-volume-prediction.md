* For irrigation volume prediction 5 days weather prediction need to be retrieved.  
* There is a base volume for irrigation need, it will be changed by multiplying it with percentage coefficient
* Of weather information, heat, rain, wind and sun are affecting to daily irrigation need => coefficient mentioned above 
   * hot tempereature, lot of wind, sunny weather => more water needed
   * rains a lot => less water needed. 
   * coefficient's or coefficient lists for all these weather components need to be asked from fieldSettings subsystem (currently not implemented)
* When in cropping season, irrigation volume must be higher than other times. 
* field soil type affects to irrigation volume: more coarce => more irrigation, more organic material => less irrigation.
* Irrigation is not done in one irrigation run but in several irrigation runs. 
* Irrigation volume is devided equally between irrigation runs. 
* Irrigation run count need to be asked from fieldSettings subsystem (currently not implemented)
* system will give daily irrigation prediction for next 5 days: FUNCTION irrigationPrediction5Days
* most of the parameters are asked from the fieldSettings subsystem (currently not implemented)
## Pseudo code
```
FUNCTION irrigationPrediction5Days(temperature, rain, wind, uvi)
    IF temperature > 8 AND wind > 3 AND uvi > 1.5 AND rain == 0
        RETURN 'more water needed'
    ELIF rain > 0
        RETURN 'less water needed'