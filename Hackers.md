# Hacker Object
```
{
  "status": "ok",
  "message": "New application in progress.",
  "hacker": {
    "id": 5,
    "first_name": "",
    "last_name": "",
    "email": "pablo@inventivehack.com",
    "age": null,
    "male": false,
    "female": false,
    "phone_number": "",
    "school": null,
    "campus": null,
    "school_identification": "",
    "education_level": "",
    "major": "",
    "school_join_year": 0,
    "school_graduation_year": 0,
    "tshirt_size": "",
    "dietary_restrictions": "",
    "first_time_hacker": true,
    "first_time_event": true,
    "created": "2016-08-24T16:28:44.527273",
    "modified": "2016-08-24T16:28:44.527297"
  }
}
```

# Schools List
Return a list of participating schools (new ones can be added using another endpoint).

**Resource:** `/hackers/schools/`

**Method:** `GET`

**Search:** It's posible filter schools by name using the `search` parameter.

**Sample response:**
```
[
  {
    "id": 3,
    "name": "IPN"
  },
  {
    "id": 1,
    "name": "Tecnológico de Monterrey"
  },
  {
    "id": 2,
    "name": "UNAM"
  }
]
```
# Add school

**Resource:** `/hackers/schools/`

**Method:** `POST`

**Arguments:**
 * name

**Sample response:**
```
{
  "id": 10,
  "name": "Instiruto Tecnológico de Monterrey"
}
```
# List school campus

**Resource:** `/hackers/schools/:id/campus/`

**Method:** `GET`

**Search:** It's posible filter school campus by name using the `search` parameter.

**Sample response:**
```
[
  {
    "id": 1,
    "name": "Campus Santa Fe",
    "school": 1
  },
  {
    "id": 5,
    "name": "Campus Estado de México",
    "school": 1
  }
]
```
# Add school campus

**Resource:** `/hackers/schools/:id/campus/`

**Method:** `POST`

**Arguments:**
 * name

**Sample response:**
```
{
  "id": 6,
  "name": "Campus Monterrey",
  "school": 1
}
```
# Education levels

**Resource:** `/hackers/levels/`

**Method:** `GET`

**Sample response:**
```
[
  "Secundaria",
  "Preparatoria",
  "Bachillerato",
  "Maestría",
  "Doctorado"
]
```