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
ALTERNATIVE FUNCTION givenDaysCropsForCustomerWithoutCheckingSeason(seasonStartDate, maximumPossibleCropsKG)
ALTERNATIVE FUNCTION givenDaysCropsForCustomer(currentCropsKG, currentDate, customerOrderDate, maximumPossibleCropsKG)
order is made today (currentDate) for some future date (customerOrderDate) we know how much of strawberries was collected yesterday. By that we know in which phase of the season we are. 
# Purpose of this is to fit the estimation bell curve to the real life situation as well as is possible. 
FUNCTION givenDaysCropsForCustomer(seasonStart, currentCropsKG, currentDate, customerOrderDate, maximumPossibleCropsKG)
 #all the dates I separate in day and month variables, fore ease of use
   seasonPhase = calculate what is the date (phase) of the season using currentCropsKG and seasonStart. 
   # find the place in the curve where the current crops kg fits, two possible places, in the start and in the end
   # actual start date gives us the "anchor" position.   
   IF (currentDate - actualStartDate) <= 15 THEN
     seasonPhase = we are in the start part of the season
   ELSE
     seasonPhase = we are in the end part of the season
   howManyDaysToOrder = orderDate - currentDate
   IF seasonPhase  == startSeason THEN
     we calculate cropsKG of orderDate starting from the first half of the curve
   IF seasonPhase == endSeason THEN
     we calculate cropsKG of orderDate starting from the SECOND half of the curve
````

Edit the links below, change picture name to what you have uploaded to wiki images folder. Best to clone wiki locally and push up to master. Clone wiki to separate directory, not under your code repository. After done, you can remove this instruction text.
## Use case diagram
![Use Case Diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/ucase_.PNG "Logo Title Text 1")

## Class diagram
![Class diagram here](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/class_.PNG "Logo Title Text 1")

## Sequence diagram, optional
![Sequence diagram](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/sequence_.PNG "Logo Title Text 1")


   