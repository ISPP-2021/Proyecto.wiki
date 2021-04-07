# Indice

1. [BookingController](#BookingController)
   1. [All](#all)
   2. [One](#one)
   3. [Create](#Create)
   4. [Update](#Update)
   5. [Cancel](#Create)
   6. [Complete](#Create)

2. [BusinessController](#BusinessController)
   1. [All](#all)
   2. [One](#one)
   3. [Create](#Create)
   4. [Update](#Update)
   5. [Delete](#Delete)

3. [ServiseController](#ServiseController)
   1. [All](#all)
   2. [One](#one)
   3. [Create](#Create)
   4. [Update](#Update)



# BookingController

```java
@RequestMapping("/bookings")
```
## All
### Request

```java
@GetMapping
    public CollectionModel<EntityModel<Booking>> all() 
```

### Response

```json
{
    "_embedded": {
        "bookingList": [
            {
                "id": 1,
                "bookDate": "2021-01-27T21:00:00.000+00:00",
                "emisionDate": "2022-01-27T21:00:00.000+00:00",
                "status": "IN_PROGRESS",
                "new": false,
                "_links": {
                    "self": {
                        "href": "http://localhost:8080/bookings/1"
                    },
                    "/bookings": {
                        "href": "http://localhost:8080/bookings"
                    },
                    "cancel": {
                        "href": "http://localhost:8080/bookings/1/cancel"
                    },
                    "complete": {
                        "href": "http://localhost:8080/bookings/1/complete"
                    }
                }
            }
        ]
    },
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings"
        }
    }
}
```
## One
### Request

```java
@GetMapping("/{id}")
    public EntityModel<Booking> one(@PathVariable Integer id)
```

### Response

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "IN_PROGRESS",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        },
        "cancel": {
            "href": "http://localhost:8080/bookings/1/cancel"
        },
        "complete": {
            "href": "http://localhost:8080/bookings/1/complete"
        }
    }
}
```

## Create
### Request

```java
@RequestMapping(value = "", method = RequestMethod.POST, produces = "application/json")
    public ResponseEntity<Booking> create(@Valid @RequestBody Booking booking,
                                            BindingResult bindingResult, 
                                            UriComponentsBuilder ucBuilder)
```

### Response

**Example input**

```json
{  
    "consumer_id" : "1",
    "servise_id" : null,
    "book" : "2021-01-27 22:00:00",
    "emision" : "2022-01-27 22:00:00",
    "status" : "IN_PROGRESS"
}
```

**Example output**
```json
{
    "id": 2,
    "bookDate": null,
    "emisionDate": null,
    "status": "IN_PROGRESS",
    "new": false
}
```

## Update

### Request

```java
@RequestMapping(value = "/{id}", method = RequestMethod.PUT, produces = "application/json")
	public ResponseEntity<Booking> update(@PathVariable("id") Integer id, 
                                            @RequestBody @Valid Booking newBooking, 
                                            BindingResult bindingResult)
```

### Response 

**Example input**

```json
{  
    "consumer_id" : "1",
    "servise_id" : null,
    "book" : "2021-01-27 22:00:00",
    "emision" : "2030-01-27 22:00:00",
    "status" : "CANCELLED"
}
```

**Example output**

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "IN_PROGRESS",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        },
        "cancel": {
            "href": "http://localhost:8080/bookings/1/cancel"
        },
        "complete": {
            "href": "http://localhost:8080/bookings/1/complete"
        }
    }
}
```

## Cancel

### Request

```java
@DeleteMapping("/{id}/cancel")
    public ResponseEntity<?> cancel(@PathVariable Integer id)
```

### Response

#### Positive case

**State n**

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "IN_PROGRESS",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        },
        "cancel": {
            "href": "http://localhost:8080/bookings/1/cancel"
        },
        "complete": {
            "href": "http://localhost:8080/bookings/1/complete"
        }
    }
}
```
**Action** : `/bookings/1/cancel`

**State n+1**

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "CANCELLED",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        }
    }
}
```

#### Negative case

**State n**

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "CANCELLED",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        }
    }
}
```

**Action** : `/bookings/1/cancel`

**State n+1**

```json
{
    "title": "Method not allowed",
    "detail": "You can't cancel a booking that is in the CANCELLED status"
}
```

## Complete

### Request

```java
@PutMapping("/{id}/complete")
    public ResponseEntity<?> complete(@PathVariable Integer id)
```

### Response

#### Positive case

**State n**

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "IN_PROGRESS",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        },
        "cancel": {
            "href": "http://localhost:8080/bookings/1/cancel"
        },
        "complete": {
            "href": "http://localhost:8080/bookings/1/complete"
        }
    }
}
```

**Action** : `/bookings/1/complete`

**State n+1**

```json
{
    "id": 1,
    "bookDate": "2021-01-27T21:00:00.000+00:00",
    "emisionDate": "2022-01-27T21:00:00.000+00:00",
    "status": "COMPLETED",
    "new": false,
    "_links": {
        "self": {
            "href": "http://localhost:8080/bookings/1"
        },
        "/bookings": {
            "href": "http://localhost:8080/bookings"
        }
    }
}
```

# BusinessController

```java
@RequestMapping("/business")
```
## All
### Request

```java
@RequestMapping(value="", method=RequestMethod.GET, produces="application/json")
    public ResponseEntity<?> all() 
```

### Response

```json
   