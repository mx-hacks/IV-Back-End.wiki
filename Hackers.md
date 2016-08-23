# Schools List
Return a list of participating schools (new ones can be added using another endpoint).

**Resource:** `/hackers/schools/`

**Method:** `GET`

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