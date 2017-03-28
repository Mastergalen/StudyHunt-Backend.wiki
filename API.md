Prefix all requests with `/api/v1`

## GET /libraries

List all libraries

Response

```json
[
  {
    "id": "int",
    "name": "string",
    "available": "int",
    "capacity": "int",
    "energyEfficiency": "int",
  },
  {}
]
```

***

## GET /libraries/{id}

Response:

```json
{
  "id": "int",
  "name": "string", 
  "available": "int",
  "capacity": "int",
  "energyEfficiency": "int",
  "spaceMap": {
    "gridHeight": "int",
    "gridWidth": "int",
    "seats": [
      {
        "coordinate": ["int", "int"],
        "available": true
      },
      {}
    ]
  }
}
```
***

## GET /search

Parameters:

* name - Name of library

Response: 
```json
[
  {
    "id": "int",
    "name": "string",
    "available": "int",
    "capacity": "int",
    "energyEfficiency": "int",
  },
  {}
]
```

---

## POST /sensors/{sensorId}

Send live data from sensor to the backend.

Request body:

```
{
  sensorId: string,
  temperature: float,
  luminosity: int
  seats: {
    "1": bool,
    "2": bool,
    "3": bool,
    ...
  }
}
```

## GET /global

Gets the global free seat capacity and energy efficiency.

```
{
  "energyEfficiency": int,
  "capacity": int,
  "vacantSeats": int
}
```