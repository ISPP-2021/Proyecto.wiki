# Indice

1. [BookingController](#BookingController)
   1. [All](#all)
   2. [One](#one)
   3. [Create](#Create)
   4. [Update](#Update)
   5. [Cancel](#Create)
   6. [Complete](#Create)

2. [BusinessController](#BusinessController)
   1. [All](#allbusiness)
   2. [One](#oneBu)
   3. [My Business](#MyBusiness)
   4. [Update](#Update)
   5. [Create](#Create)
   6. [Delete](#Delete)
   7. [Add Services](#AddServices)

3. [UserController](#UserController)
   1. [Login](#login)
   2. [Profile](#profile)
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
## All (business)
### Request

```java
@RequestMapping(value="", method=RequestMethod.GET, produces="application/json")
    public ResponseEntity<?> all() 
```

### Response

```json
   [
    {
        "id": 1,
        "name": "Pizzeria Gus",
        "address": "address_1",
        "businessType": "RESTAURANT",
        "automatedAccept": true,
        "supplier": {
            "id": 1,
            "name": "Augusto",
            "lastname": "Garcia",
            "dni": "00000000A",
            "email": "cosas@gmail.com",
            "user": {
                "username": "aug",
                "password": "1234",
                "token": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJzb2Z0dGVrSldUIiwic3ViIjoiYXVnIiwiYXV0aG9yaXRpZXMiOlsib3duZXIiXSwiaWF0IjoxNjE3Nzk5MTg3LCJleHAiOjE2MTc4MDUxODd9.ReBVW1_LwQ3l354xU2q_bLEhZqD71__2fFFCQ3O1A24mi6AUShIbvupjkoGCJh2wNJCzEcQrklJC7KVgglk6Bg",
                "enabled": true,
                "authorities": [
                    {
                        "id": 4,
                        "authority": "owner",
                        "new": false
                    }
                ]
            },
            "new": false
        },
        "option": {
            "id": 1,
            "automatedAccept": true,
            "limitAutomated": 3,
            "defaultDeposit": 0.7,
            "depositTimeLimit": 5,
            "new": false
        },
        "services": [
            {
                "id": 2,
                "name": "Beber",
                "description": "Beber con amigos y buenas tapas",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 4,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Beber",
                        "new": false
                    }
                ],
                "new": false
            },
            {
                "id": 8,
                "name": "Menú del día",
                "description": "Menú del día de la pizzería",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [],
                "new": false
            },
            {
                "id": 1,
                "name": "Comer",
                "description": "Ven a comer al restaurante y disfruta",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 2,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    },
                    {
                        "id": 1,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    },
                    {
                        "id": 3,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "COMPLETED",
                        "servise": "Comer",
                        "new": false
                    }
                ],
                "new": false
            }
        ],
        "new": false
    }
]```

## One
### Request

```java
@RequestMapping(value = "/{id}", method = RequestMethod.GET, produces = "application/json")
public ResponseEntity<?> one(@PathVariable("id") Integer id)
```

### Response

```json
{
        "id": 1,
        "name": "Pizzeria Gus",
        "address": "address_1",
        "businessType": "RESTAURANT",
        "automatedAccept": true,
        "supplier": {
            "id": 1,
            "name": "Augusto",
            "lastname": "Garcia",
            "dni": "00000000A",
            "email": "cosas@gmail.com",
            "user": {
                "username": "aug",
                "password": "1234",
                "token": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJzb2Z0dGVrSldUIiwic3ViIjoiYXVnIiwiYXV0aG9yaXRpZXMiOlsib3duZXIiXSwiaWF0IjoxNjE3Nzk5MTg3LCJleHAiOjE2MTc4MDUxODd9.ReBVW1_LwQ3l354xU2q_bLEhZqD71__2fFFCQ3O1A24mi6AUShIbvupjkoGCJh2wNJCzEcQrklJC7KVgglk6Bg",
                "enabled": true,
                "authorities": [
                    {
                        "id": 4,
                        "authority": "owner",
                        "new": false
                    }
                ]
            },
            "new": false
        },
        "option": {
            "id": 1,
            "automatedAccept": true,
            "limitAutomated": 3,
            "defaultDeposit": 0.7,
            "depositTimeLimit": 5,
            "new": false
        },
        "services": [
            {
                "id": 2,
                "name": "Beber",
                "description": "Beber con amigos y buenas tapas",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 4,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Beber",
                        "new": false
                    }
                ],
                "new": false
            },
            {
                "id": 1,
                "name": "Comer",
                "description": "Ven a comer al restaurante y disfruta",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 2,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    },
                    {
                        "id": 1,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    }
                ],
                "new": false
            }
        ],
        "new": false
    }
```

## MyBusiness

### Request

Se hace la petición a /business/mybusiness

```java
@RequestMapping(value = "/myBusiness", method = RequestMethod.GET, produces = "application/json")
public ResponseEntity<?> myBussiness(SecurityContextHolder contextHolder)
```

### Response

Devuelve UNA LISTA de negocios.

```json
[{
        "id": 1,
        "name": "Pizzeria Gus",
        "address": "address_1",
        "businessType": "RESTAURANT",
        "automatedAccept": true,
        "supplier": {
            "id": 1,
            "name": "Augusto",
            "lastname": "Garcia",
            "dni": "00000000A",
            "email": "cosas@gmail.com",
            "user": {
                "username": "aug",
                "password": "1234",
                "token": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJzb2Z0dGVrSldUIiwic3ViIjoiYXVnIiwiYXV0aG9yaXRpZXMiOlsib3duZXIiXSwiaWF0IjoxNjE3Nzk5MTg3LCJleHAiOjE2MTc4MDUxODd9.ReBVW1_LwQ3l354xU2q_bLEhZqD71__2fFFCQ3O1A24mi6AUShIbvupjkoGCJh2wNJCzEcQrklJC7KVgglk6Bg",
                "enabled": true,
                "authorities": [
                    {
                        "id": 4,
                        "authority": "owner",
                        "new": false
                    }
                ]
            },
            "new": false
        },
        "option": {
            "id": 1,
            "automatedAccept": true,
            "limitAutomated": 3,
            "defaultDeposit": 0.7,
            "depositTimeLimit": 5,
            "new": false
        },
        "services": [
            {
                "id": 2,
                "name": "Beber",
                "description": "Beber con amigos y buenas tapas",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 4,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Beber",
                        "new": false
                    }
                ],
                "new": false
            },
            {
                "id": 1,
                "name": "Comer",
                "description": "Ven a comer al restaurante y disfruta",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 2,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    },
                    {
                        "id": 1,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    }
                ],
                "new": false
            }
        ],
        "new": false
    }
]
```

## Update
### Request

```java
@RequestMapping(value = "/{id}", method = RequestMethod.PUT, produces = "application/json")
public ResponseEntity<?> update(@PathVariable("id") Integer id, @RequestBody @Valid Business newBusiness, BindingResult bindingResult)
```

### Response

JSON del Negocio Actualizado.

## Create
### Request

```java
@RequestMapping(value = "", method = RequestMethod.POST, produces = "application/json")
public ResponseEntity<?> create(@Valid @RequestBody Business business, BindingResult bindingResult, UriComponentsBuilder ucBuilder)
```

### Response

JSON del mismo negocio creado.

## Delete
### Request

```java
@RequestMapping(value = "/{id}", method = RequestMethod.DELETE, produces = "application/json")
public ResponseEntity<?> delete(@PathVariable("id") Integer id)
```

### Response

No Content.

## AddService
### Request

```java
@RequestMapping(value = "/{id}/addition", method = RequestMethod.PUT, produces = "application/json")
public ResponseEntity<?> addServise(@PathVariable("id") Integer id, @RequestBody @Valid Servise servise,
BindingResult bindingResult)
```

```json

{
                "id": 1,
                "name": "Comer",
                "description": "Ven a comer al restaurante y disfruta",
                "price": 20.3,
                "duration": 2,
                "capacity": 2,
                "deposit": 40.7,
                "tax": 0.05,
                "business": "1",
                "bookings": [
                    {
                        "id": 2,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    },
                    {
                        "id": 1,
                        "bookDate": "2021-01-27T22:00:00.000+00:00",
                        "emisionDate": "2022-01-27T22:00:00.000+00:00",
                        "status": "IN_PROGRESS",
                        "servise": "Comer",
                        "new": false
                    }
                ],
                "new": false
            }

```


# UserController

## Login

### Request

```java
@RequestMapping(value = "/login", method = RequestMethod.POST, produces = "application/json")
public ResponseEntity<?> login(@RequestBody User credentials)
```

### Response

```json
{
    "username": "aug",
    "password": "1234",
    "token": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJzb2Z0dGVrSldUIiwic3ViIjoiYXVnIiwiYXV0aG9yaXRpZXMiOlsib3duZXIiXSwiaWF0IjoxNjE3ODIwMjM3LCJleHAiOjE2MTc4MjYyMzd9.ioeZem-EsZYZEjgq8IXhFXs4TaUPmKhZOk73ibZ7XR0gWbaY4htCGtvPxoznFSadeouCaeAqHJcif3AtV9Pd2g",
    "enabled": true,
    "authorities": [
        {
            "id": 4,
            "authority": "owner",
            "new": false
        }
    ]
}
```

## Profile
### Request

```java
@RequestMapping(value = "/profile", method = RequestMethod.GET, produces = "application/json")
	public ResponseEntity<?> profile(SecurityContextHolder contextHolder)
```

### Response SUPPLIER

```json

{
    "id": 1,
    "name": "Augusto",
    "lastname": "Garcia",
    "dni": "00000000A",
    "email": "cosas@gmail.com",
    "user": {
        "username": "aug",
        "password": "1234",
        "token": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJzb2Z0dGVrSldUIiwic3ViIjoiYXVnIiwiYXV0aG9yaXRpZXMiOlsib3duZXIiXSwiaWF0IjoxNjE3ODIwMjM3LCJleHAiOjE2MTc4MjYyMzd9.ioeZem-EsZYZEjgq8IXhFXs4TaUPmKhZOk73ibZ7XR0gWbaY4htCGtvPxoznFSadeouCaeAqHJcif3AtV9Pd2g",
        "enabled": true,
        "authorities": [
            {
                "id": 4,
                "authority": "owner",
                "new": false
            }
        ]
    },
    "new": false
}

```

### Response CONSUMER

```json 
{
    "id": 1,
    "name": "Jose",
    "lastname": "Garcia",
    "dni": "23487343A",
    "email": "cosas@gmail.com",
    "user": {
        "username": "josito",
        "password": "1234",
        "token": "Bearer eyJhbGciOiJIUzUxMiJ9.eyJqdGkiOiJzb2Z0dGVrSldUIiwic3ViIjoiam9zaXRvIiwiYXV0aG9yaXRpZXMiOlsidXNlciJdLCJpYXQiOjE2MTc4MjAzNjUsImV4cCI6MTYxNzgyNjM2NX0.aQorR9b_nUIJkRcTTdEktvYZ9qVtIOi8yTY4-czXGTg20QUmgZUh7mqZx-K_xLw7uYsuFWYRsgV2sIsvqcK6Cw",
        "enabled": true,
        "authorities": [
            {
                "id": 1,
                "authority": "user",
                "new": false
            }
        ]
    },
    "bookings": [
        {
            "id": 4,
            "bookDate": "2021-01-27T22:00:00.000+00:00",
            "emisionDate": "2022-01-27T22:00:00.000+00:00",
            "status": "IN_PROGRESS",
            "servise": "Beber",
            "new": false
        },
        {
            "id": 1,
            "bookDate": "2021-01-27T22:00:00.000+00:00",
            "emisionDate": "2022-01-27T22:00:00.000+00:00",
            "status": "IN_PROGRESS",
            "servise": "Comer",
            "new": false
        }
    ],
    "new": false
}

```