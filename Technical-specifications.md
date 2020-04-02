# Technical documentations and specifications
These may be moved later to where code is. Currently we have only been learning by doing without restrictions, like rigid database plan. That will change
## initial database tables list
* WeatherActual: Table for realized weather data from external sources. 
* WeatherPrediction: Table for predicted data if it is available. 
* CropsRealized: Daily picked agregated data, for speedy planning
* CropsEstimated: Estimated data for the whole field. 
* Field: Field identification data for dashboard
* Rows: Straberry rows
* Customers: 
* Orders: Customer ordered strawberry and fulfilled orders
* RowsOfOrders: connecting orders to rows
### Testing and analytics database.
* CropsPerRowPredicted: Rough prediction (Gaussian curve) of crops potential of a single row for the season. Used for both testing and for real life operations. For every row the crops is followed and future prediction is adjusted after every picking, regenerated. 2-3 day pause between picking days must be planned.
* WeatherDataTest: weather data for testing purposes only
* CustomerOrdersTest: generated customer orders. 
## Database tables with fields (columns)
* WeatherActual
  * Date: Observation date
  * minTemp: Daily observed minimum Celsius 
  * MaxTemp: Daily observed maximum Celsius. 
  * Rain: Millimeters of observed rain.
* WeatherPrediction
  * date: Date of the predicted weather conditions
  * minTemp: Predicted minimum temperature Celsius
  * maxTemp: Predicted maximum temperature Celsius
  * rain: millimeters of rain on prediction day
* CropsRealizedPerRow
  * date: Of the realized crops
  * KG: of the realized crops
* CropsEstimatedPerRow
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
* CropsPerRowPredicted
  * predictionDate: date of prediction
  * predictedKG: This is calculated daily (every day) from current date to predicted end of season.
* WeatherDataTest
  
* CustomerOrdersTest
