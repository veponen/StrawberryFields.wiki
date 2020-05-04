This functionality is meant for following situation: farmer gets a call. Customer wants to order for example 10 kg for some future date, like next Sunday 5 days from now. Farmer needs to know if there is still free predicted crops to sell. 
predicting given days crops excluding sold by calculating how much of the given day has been sold already.
* Here we are calculating crops of some future date excluding what has been sold at that date
* We must have an equation to calculate crops, 30 days time span. 
   * give user possibility to select from two (2) equations. 
        * One of the equation is bell curve. 
        * Another equation is combined out of 3 parts. from days [1,10] a line from zero to max daily crops kg. from [11,19] max daily crops. [20,30] from max daily kg to 0 kg. 

* We are getting as parameter current date and realized crops of that date for the whole field.
* if needed we can get the total realized crops until current date.
* We are also getting as parameter the date, of which the crops must be predicted, the prediction date. 
* We match current days crops amount to the selected equation, we select the closest day. (I suggest use running day number when generating)
* we read from database orders the ordered amount of strawberries. This should be done in a separate function we can mock in unitest
* Then we check prediction dates crops estimation and will give it back as a return value. 

Think about what data is needed more for prediction if any. 
In case there are more parameters needed from outside, assume that there is fieldSettings-subsystem, you can get those.

# Pseudocode 
```
FUNCTION daysCropsExcludingSold(futureDate, selectedEquation )
   calculateGivenDaysCrops(futureDate, selectedEquation)
   read and sum up from database table Orders.orderKG how much has been sold for the given day
END FUNCTION

FUNCTION calculateGivenDaysCrops(futureDate, selectedEquation)
  IF selectedEquation == bellcurve
    calculateCropsWithBellCurve()
  ELSE 
    calculateCropsWithSquareEguation()
  END IF
  RETURN cropsKG
END FUNCTION

FUNCTION calculateCropsWithBellCurve(futureDate)

END FUNCTION

FUNCTION calculateCropsWithSquareEquation(futureDate)
   seasonStartDate = get season start from fieldSettings
   maximumCropsKG = get season start from fieldSettings
   # calculate in which part of the season the futureDate is
   seasonDay = futureDate - seasonStartDate
   IF futureDate is in first part of the equation
      # calculate crops with first part equation
      firstPartEquation(maximumCropsKG,seasonStartDate,futureDate)
   IF futureDate is in second part of the equation
      calculate crops with first part equation
   IF futureDate is in third part of the equation
      calculate crops with first part equation
END FUNCTION

FUNCTION firstPartEquation(maximumCropsKG,seasonStartDate,futureDate)
   threeEquationPoints[3] = fieldSettings.getEquationPoints() # for example [9,11,20] mocked function in unittests
   #equation starts from 0 and ends to threeEquationPoints[0]
   #equation is a line. start and end points above. at start point value is 0 at endpoint value is maximumCropsKG
   convert futureDate to scale starting from running number 1 using seasonStartDate
   cropsPredicted = 
END FUNCTION

FUNCTION secondPartEquation(maximumCropsKG,seasonStartDate)
   #equation starts from threeEquationPoints[0] and ends to threeEquationPoints[1]
   
END FUNCTION

FUNCTION thirdPartEquation(maximumCropsKG,seasonStartDate)
   #equation starts from threeEquationPoints[1] and ends to threeEquationPoints[2]

END FUNCTION

```
![alt text](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/Use_Case_Diagram.png "Logo Title Text 1")
![alt text](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/Class_Diagram.png "Logo Title Text 1")
![alt text](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/Sequence_Diagram.png "Logo Title Text 1")
