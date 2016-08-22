# Sponsors

**Resource:** `/contact/sponsors/`
**Method:** `POST`
**Arguments:**
 * **first_name**
 * **last_name**
 * **email** (`validated`)
 * **company**
 * **message** (`optional`)

**Sample response:**
```
{
  "data": {
    "first_name": "Pablo",
    "last_name": "Trinidad",
    "email": "p@ihk.io",
    "company": "Inventive",
    "message": ""
  },
  "status": "ok",
  "message": "Mail sent to sponsorships team."
}
```