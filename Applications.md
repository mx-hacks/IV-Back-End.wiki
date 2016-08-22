# 1st step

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