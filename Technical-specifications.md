# Technical documentations and specifications
These may be moved later to where code is. Currently we have only been learning by doing without restrictions, like rigid database plan. That will change
## initial database tables list
* WeatherActual: Table for realized weather data from external sources. 
* WeatherPrediction: Table for predicted data if it is available. 
* CropsRealizedPerRow: Daily picked aggregated data per day per row. Collected from all the lines. picking days are 3 days apart.
* CropsEstimatedPerRow: Estimated per day data for the row. First this is guessed, later it will be estimated per earlier realized crops. Maximum total sum of one hectare field is 5000 kg for the whole season. 
This is rough prediction (Gaussian curve) of crops potential of a single row for the season. Used for both testing and for real life operations. For every row the crops is followed and future prediction is adjusted after every picking, regenerated. 2-3 day pause between picking days must be planned.
* Field: Field identification data for dashboard
* Rows: Straberry rows, Row count for one hectare is 100. (plants in a row are 30 cm apart each other)
* Customers: 
* Orders: Customer ordered strawberry and fulfilled orders
* RowsOfOrders: connecting orders to rows
### Testing and analytics database.
* WeatherDataTest: weather data for testing purposes only
* CustomerOrdersTest: generated customer orders. 
## Database tables with fields (columns)
* WeatherActual
  * Date: Observation date
  * minTemp: Daily observed minimum Celsius 
  * MaxTemp: Daily observed maximum Celsius. 
  * Rain: Millimeters of observed rain.
* WeatherPrediction
  * predictionDate: Date when this prediction record was created
  * date: Date of the predicted weather conditions
  * minTemp: Predicted minimum temperature Celsius
  * maxTemp: Predicted maximum temperature Celsius
  * rain: millimeters of rain on prediction day
* CropsRealizedPerRow
  * RowId
  * date: Of the realized crops
  * KG: of the realized crops
* CropsEstimatedPerRow
  * predictionDate: date of prediction
  * rowId
  * predictedKG: This is calculated daily (every day) from current date to predicted end of season.
  * date: date of the estimate in future from current date.
  * KG: Estimated crops amount in of the future date.
* Field
  * fieldId: unique key. 
  * fieldName: name of the field for reports, for guiding customers and workers to correct location
* Rows
  * fieldId: Foreign key to field inside which the row is.
  * rowNumber: The number of the sign in the end of the row. Unique ID
* Customers
  * customerId: unique Id to connect customer data for external data sources. 
  * customerName: Name of the customer for discussions and giving directions. 
  * customerPhone: To connect customer in case of reservation cancellation or changes.
* Orders
  * orderDate
  * customerId
  * orderKG
  * DateOfActualPicking
  * realizedKG
## Crows foot diagram 
general instructions on how to add image to wikipages: upload image first to "images" folder and do linking as can see in source text below. that way you can also preview your document with pictures locally in visual studio code. You can also be sure that the picture shows well when you uppload.

![alt text](https://raw.githubusercontent.com/wiki/veponen/StrawberryFields/images/crowfoot.PNG "Logo Title Text 1")

