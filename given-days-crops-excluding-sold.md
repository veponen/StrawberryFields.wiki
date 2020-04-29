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

FUNCTION calculateCropsWithSquareEguation(futureDate)

END FUNCTION
```