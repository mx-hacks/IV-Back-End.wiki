# Sponsors

**Resource:** `/contact/sponsors/`

**Method:** `POST`

**Arguments:**
 * first_name
 * last_name
 * email (`validated`)
 * company
 * message (`optional`)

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
# Support

**Resource:** `/contact/support/`

**Method:** `POST`

**Arguments:**
 * name
 * email (`validated`)
 * message

**Sample response:**
```
{
  "data": {
    "name": "Margot Duek",
    "email": "margotduek@gmail.com",
    "message": "Hola, quisiera saber si puedo llevar amigos al evento. Saludos, Gracias"
  },
  "message": "Mail sent to support team.",
  "status": "ok"
}
```