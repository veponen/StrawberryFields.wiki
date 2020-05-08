USE CASE: Farmer is getting a call. Customer is reserving picking time in future. Farmer needs to know what is the predicted crops of that future date customer is trying to reserve picking time to. Farmer knows roughly where we are in the season, are we in start of the season, in the middle or at the end part of the season. 

* Here we are calculating crops of some future date.
* We must have an equation to calculate crops, bell curve can be used as before, about 1 month time span, given as a parameter.
* We are getting current date and realized crops of that date for the whole field.
* We are getting the season start date
* We are also getting the date, of which the crops must be predicted, let us call that prediction date. 
* We match current days crops amount to the bell curve, we select the closest day. (I suggest use running day number when generating)
* Then we check prediction dates crops estimation and will give it back as a return value. 



# Pseudo
````
ALTERNATIVE FUNCTION givenDaysCropsForCustomerWithoutCheckingSeason(seasonStartDate, maximumPossibleCropsKG, CustomerOrderDate)
Since we assume a perfect Triangular progression of the crop yield across the season, we calculate the daily change/increment of it by dividing the MaxPossibleCropsKG by 15.
We use a loop to count how many days into the season the order is, and whether or not the ordered day is actually within the season.
We then use That number to calculate how many strawberries the client would be able to get that day
IF it is the First half of the season, a.k.a days 1-15, the calculation is Daycount*Increment
IF it is the second half of the season, a.k.a. days 16-30, the calculation is increment *(-((daycount-15)-15))

## Use case diagram
![Use Case Diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/UseCaseAK.png "Logo Title Text 1")

## Class diagram
![Class diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/"ClassDiagram_AK.png" "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/sequence_.PNG "Logo Title Text 1")


   