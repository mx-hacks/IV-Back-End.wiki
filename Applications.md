# Submit application

User will submit a new application by entering it's email.

**Resource:** `/applications/`

**Method:** `POST`

**Arguments:**
 * email (`validated`)

**Sample response:**
```
{
  "email": "p@pablotrinidad.me",
  "status": "ok",
  "step": 1,
  "message": "New application in progress."
}
```
# Submit application

User will submit a new application by entering it's email.

**Resource:** `/applications/`

**Method:** `POST`

**Arguments:**
 * email (`validated`)

**Sample response:**
```
{
  "email": "p@pablotrinidad.me",
  "status": "ok",
  "step": 1,
  "message": "New application in progress."
}
```
# Add personal info

This is part of the 2nd step.

**Resource:** `/applications/:email/personal/`

**Method:** `PUT`

**Arguments:**
 * first_name
 * last_name
 * age `80 > age > 11`
 * male `bool`
 * female `bool`
 * phone_number
 * email `validated`

**Sample response:**
```
{
  "email": "p@pablotrinidad.me",
  "status": "ok",
  "step": 1,
  "message": "New application in progress."
}
```
# Submit application

User will submit a new application by entering it's email.

**Resource:** `/applications/`

**Method:** `POST`

**Arguments:**
 * email (`validated`)

**Sample response:**
```
{
  "female": false,
  "last_name": "Chen",
  "male": true,
  "first_name": "Li",
  "email": "li@mlh.io",
  "status": "ok",
  "message": "Personal info updated",
  "age": 24,
  "phone_number": "+525512941565"
}
```