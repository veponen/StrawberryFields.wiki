* For irrigation volume prediction 5 days weather prediction need to be retrieved.  
* There is a base volume for irrigation need, it will be changed by multiplying it with percentage coefficients. we get base volume from fieldSettings subsystem (currently not implemented).
* Of weather information, heat, rain, wind and sun are affecting to daily irrigation need => coefficient mentioned above 
   * hot tempereature, lot of wind, sunny weather => more water needed. for example fieldSettings.getTempCoefficient(mintemp, maxtemp)
   * rains a lot => less water needed. 
   * coefficient's or coefficient lists for all these weather components need to be asked from fieldSettings subsystem (currently not implemented)
* When in cropping season, irrigation volume must be higher than other times. 
* field soil type affects to irrigation volume: more coarce => more irrigation, more organic material => less irrigation.
* Irrigation is not done in one irrigation run but in several irrigation runs. 
* Irrigation volume is devided equally between irrigation runs. 
* Irrigation run count need to be asked from fieldSettings subsystem (currently not implemented)
* system will give daily irrigation prediction for next 5 days: FUNCTION irrigationPrediction5Days
* most of the parameters are asked from the fieldSettings subsystem (currently not implemented)
# Pseudo Code
```
CLASS WeatherCollectedData
   url1 = 'https://api.openweathermap.org/data/2.5/onecall?lat=64.286670&lon=27.622125&units=metric&appid=e25afeccd6e22a2e996bed2809e43452'
   url2 = 'https://api.openweathermap.org/data/2.5/forecast?lat=64.286670&lon=27.622125&units=metric&appid=e25afeccd6e22a2e996bed2809e43452'
   FUNCTION load_and_read_from_API_1
      read information from url1
      check if the time running this program is from 0AM to 3AM.
      temp_rain_uv_info = []
      FOR each day in data from url1
         sunset=each_date['sunset']
         sunrise=each_date['sunrise']
         temp_max=each_date['temp']['max']
         temp_min=each_date['temp']['min']
         rain_info=each_date.get('rain',0)
         uvi_index=each_date['uvi']
         APPEND all information inside For loops to temp_rain_uv_info
      END FOR
      RETURN temp_rain_uv_info
   END FUNCTION
   
   FUNCTION load_and_read_from_API_2
      read information from url2
      date_humid_wind={}
      FOR each 3 hour in data from url2
         date = dt.datetime.strftime(fieldSetting.unix_to_UTC_time(each_3_hour['dt']),'%Y-%m-%d')
         time = dt.datetime.strftime(fieldSetting.unix_to_UTC_time(each_3_hour['dt']),'%H:%M:%S')
         IF date not in date_humid_wind
            initate a date key, then add humidity and wind speend information corresponding to time into date_humid_wind
         ELSE
            use the existed date key, then add humidity and wind speend information corresponding to time into date_humid_wind
         END IF
      END FOR

      humid_wind_info=[]
      FOR each date key in date_humid_wind
         get the data weather information on each date
         IF that date have all 8 point of surveyed time
            get wind information at 3AM
            get wind information at 3PM
            find the minimum humidity on that date
            APPEND all information inside the If statement into humid_wind_info
         END IF
      END FOR
      RETURN humid_wind_info
   END FUNCTION
END CLASS

CLASS FinalWeatherData(WeatherCollectedData)
   FUNCTION finalizeData
      weather_info_array initial array has 7 columns with first row is [0,0,0,0,0,0,0]
      temp_rain_uv = load_and_read_from_API_1()
      humid_wind = load_and_read_from_API_2()
      FOR load1, load2 in (temp_rain_uv and humid_wind)
         sunset_time=fieldSetting.unix_to_UTC_time(load1['sunset'])
         sunrise_time=fieldSetting.unix_to_UTC_time(load1['sunrise'])
         amount_time_light_in_seccond=(sunset_time-sunrise_time).seconds 
         maxTemp = fieldSetting.CelciusToFahrenheit(load1['temp_max'])
         minTemp = fieldSetting.CelciusToFahrenheit(load1['temp_min'])
         min_humid = load2['min_humid'] # humidity percetage
         solarGrad = fieldSetting.UviToSolarGrad(load1['uvi_index'],amount_time_light_in_seccond)
         rain=fieldSetting.MilimetToInch(load1['rain_info'])
         wind_3AM=fieldSetting.ms_To_mph(load2['wind_3AM'])
         wind_3PM=fieldSetting.ms_To_mph(load2['wind_3PM'])
         
         VSTACK all information inside For loop into weather_info_array parameter
      END FOR
      RETURN weather_info_array from the second row, because the first row just meaningless [0,0,0,0,0,0,0]
   END FUNCTION
END CLASS
```

Edit the links below, change picture name to what you have uploaded to wiki images folder. Best to clone wiki locally and push up to master. Clone wiki to separate directory, not under your code repository. After done, you can remove this instruction text.
## Use case diagram
![Use Case Diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/irrigation_use_case_diagram.png "Logo Title Text 1")

## Class diagram
![Class diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/Class_diagram.jpg "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/sequence_.PNG "Logo Title Text 1")
