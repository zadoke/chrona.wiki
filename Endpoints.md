GET /train/:trainnumber
This endpoint returns information about a specific train.

Path Parameters:

trainnumber (required): The train number for which to retrieve information.
Response: The response is a JSON object containing the following fields:

arrivalTime (string): The arrival time of the train in the format “dd-mm-yyyy hh:mm:ss”.
departureTime (string): The departure time of the train in the format “dd-mm-yyyy hh:mm:ss”.
destination (string): The destination of the train.
duration (string): The duration of the train journey in the format “hh:mm”.
operator (string): The operator of the train.
origin (string): The origin of the train.
serviceType (string): The type of service provided by the train.
status (string): The status of the train.
stops (array): An array of objects representing the stops made by the train. Each object contains the following fields:
delayInfo (string): Information about any delays at this stop.
scheduledTime (string): The scheduled time of arrival at this stop in 24-hour format “hh:mm”.
stationId (integer): The ID of the station at this stop.
stationName (string): The name of the station at this stop.
trainPassed (boolean): Whether or not the train has already passed this stop.