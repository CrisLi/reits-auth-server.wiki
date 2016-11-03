## Tenants 

#### List All Tenants

```
GET [/api/tenants]
```

```json
Response 200 (application/json)

[
  {
    "_id": "008b04e1-cb30-44c5-8514-7fd151328406",
    "name": "first-tenant",
    "profile": {
      "phoneNumber": "900-900-9000",
      "email": "first-tenant@abc.com"
    },
    "description": "a demo tenant"
  },
  {
    "_id": "19b520a8-e5bf-4b8b-a86d-0c56d1a79793",
    "name": "second-tenant",
    "profile": {
      "phoneNumber": "900-900-9000",
      "email": "second-tenant@abc.com"
    },
    "description": "a demo tenant"
  }
]
```

#### Create Tenant

```
POST [/api/tenants]
```

```json
Request (application/json)

Header

    Authorization: Bearer {{Token}}

Body
    
    {
      "name": "first-tenant",
      "profile": {
        "phoneNumber": "900-900-9000",
        "email": "first-tenant@abc.com"
      },
      "description": "a demo tenant"
    }
```

```json
Response 201 (application/json)

    {
      "_id": "008b04e1-cb30-44c5-8514-7fd151328406",
      "name": "first-tenant",
      "profile": {
        "phoneNumber": "900-900-9000",
        "email": "first-tenant@abc.com"
      },
      "description": "a demo tenant"
    }
```