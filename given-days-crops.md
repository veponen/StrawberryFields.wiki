* Here we are calculating crops of some future date.
* We must have an equation to calculate crops, bell curve can be used as before, about 1 month time span. 
* We are getting current date and realized crops of that date for the whole field.
* We are also getting the date, of which the crops must be predicted, let us call that prediction date. 
* We match current days crops amount to the bell curve, we select the closest day. (I suggest use running day number when generating)
* Then we check prediction dates crops estimation and will give it back as a return value. 
