1. Here we predict crops potential for rest of the season. 
1. As an input we must have realized crops to given day (current date), day by day. For simplicity we will use test data generation functions with bell curve as before.
1. Inside our crops estimation function we must have an equation we use for crops prediction: a bell curve again, but different than the one used in test data generation. 
1. inside function we match the current days realized crops of the given day to the curve. 
1. We will generate rest of the crops from that date onward as "predicted daily crops" 
1. We must delete previous "predicted daily crops" from database. 

To be specified: consider 3 day resting period of the row. 
Helpful thinking pattern: think a row as a very small field
