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