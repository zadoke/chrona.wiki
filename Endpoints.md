### `GET /train/:trainnumber`

This endpoint returns information about a specific train.

**Path Parameters**:
- `trainnumber` (required): The train number for which to retrieve information.

**Response**:
The response is a JSON object containing the following fields:
- `id` (integer): The train number that was requested.
- `arrivalTime` (string): The arrival time of the train in the format "dd-mm-yyyy hh:mm:ss".
- `departureTime` (string): The departure time of the train in the format "dd-mm-yyyy hh:mm:ss".
- `destination` (string): The destination of the train.
- `duration` (string): The duration of the train journey in the format "hh:mm".
- `operator` (string): The operator of the train.
- `origin` (string): The origin of the train.
- `serviceType` (string): The type of service provided by the train.
- `status` (string): The status of the train.
- `stops` (array): An array of objects representing the stops made by the train. Each object contains the following fields:
     - `stationId` (integer): The ID of the station at this stop.
    - `delayInfo` (string): Information about any delays at this stop. If there is a delay, shows updated arrival time in 24-hour format "hh:mm".
    - `scheduledTime` (string): The scheduled time of arrival at this stop in 24-hour format "hh:mm".
    - `stationName` (string): The name of the station at this stop.
    - `trainPassed` (boolean): Whether or not the train has already passed this stop.

--- 

### `GET /station/search/:query`

This endpoint returns a list of stations that match the search query.

**Path Parameters**:
- `query` (required): The search query to use when searching for stations.

**Response**:
The response is a JSON array of objects representing the stations that match the search query. Each object contains the following fields:
- `id` (integer): The ID of the station.
- `name` (string): The name of the station.

--- 

### `GET /station/:station_number/arrivals` OR `GET /station/:station_number/departures`

This endpoint returns information about the arrivals or departures of trains at a specific station.

**Path Parameters**:
- `station_number` (required): The station number for which to retrieve arrival/departure information.

**Response**:
The response is a JSON object containing the following fields:
- `stationId` (integer): The ID of the station.
- `stationName` (string): The name of the station.
- `trains` (array): An array of objects representing the trains arriving at the station. Each object contains the following fields:
    - `carriages` (integer): Number of train carriages (usually 8 or 4).
    - `date` (string): The date of arrival in the format "dd-mm-yyyy".
    - `destinationStationId` (integer): The ID of the destination station.
    - `destinationStationName` (string): The name of the destination station.
    - `info` (string): Additional information about the train, normally delay information.
    - `operator` (string): The operator of the train.
    - `originStationId` (integer): The ID of the origin station.
    - `originStationName` (string): The name of the origin station.
    - `serviceType` (string): The type of service provided by the train.
    - `time` (string): The time of arrival in 24-hour format "hh:mm".
    - `trainNumber` (integer): The number of the train.
    - `trainPassed` (boolean): Whether or not the train has already passed.
