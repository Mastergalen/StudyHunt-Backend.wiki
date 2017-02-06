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

## PUT /sensors/{id}

Parameters:

* gridEyeImage: 2D Array 8x8, heatmap info