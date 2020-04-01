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
* CropsPerRow: Rough prediction of crops potential of a single row for the season. Used for both testing and for real life operations. For every row the crops is followed and future prediction is adjusted after every picking, regenerated. 
* WeatherDataTest: weather data for testing purposes only
* CustomerOrdersTest: generated customer orders. 
## Detailed database 
* WeatherActual
* WeatherPrediction
* CropsRealized
* CropsEstimated
* Field
* Rows
* Customers
* Orders
* CropsPerRow
* WeatherDataTest
* CustomerOrdersTest
