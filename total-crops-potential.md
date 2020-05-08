1. Here we predict crops potential for rest of the season. 
1. As an input we will have realized crops of given day (current date). For simplicity we will use test data generation functions with bell curve as before.
1. Inside our crops estimation function we must have an equation we use for crops prediction: a bell curve again, but different than the one used in test data generation. 
1. inside function we match the current days realized crops of the given day to the curve. 
1. We will generate rest of the crops from that date onward as "predicted daily crops" 
1. We must delete previous "predicted daily crops" from database. 

To be specified: consider 3 day resting period of the row. 
Helpful thinking pattern: think a row as a very small field

# PSEUDOCODE 
```
FUNCTION PredictedCropsPotential(currentDays, currentDaysKG)
  FOR currentBellCurveDay is not at bellcurves endOfTheSeason
     bellCurveCrops = calculate next belcurve day crops
     IF we are in the middle of the season 
        IF currentDaysKG < calculatedKG
	   phaseOfSeasonDay = currentBellCurveDay 
        ENDIF
     ELSE we are in the beginning of the season
        IF currentDaysKG > calculatedKG
	   phaseOfSeasonDay = currentBellCurveDay 
	ENDIF
   END FOR
      calculateRestOfTheCrops(phaseOfSeasonDay)
END FUNCTION

# calculate rest of the season crops starting from phaseOfSeasonDay
FUNCTION calculateRestOfTheCrops(phaseOfSeasonDay)
   

END FUNCTION
```
Edit the links below, change picture name to what you have uploaded to wiki images folder. Best to clone wiki locally and push up to master. Clone wiki to separate directory, not under your code repository. After done, you can remove this instruction text.
## Use case diagram
![Use Case Diagram here](![Use case](https://user-images.githubusercontent.com/62008955/81385354-e330eb80-911b-11ea-9e1c-d4210bf9c377.PNG)
"Logo Title Text 1")

## Class diagram
![Class diagram here](![](![Case](https://user-images.githubusercontent.com/62008955/81385228-a95fe500-911b-11ea-9bb8-0213f8f790c7.PNG)) "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](![Case](https://user-images.githubusercontent.com/62008955/81385228-a95fe500-911b-11ea-9bb8-0213f8f790c7.PNG) "Logo Title Text 1")
