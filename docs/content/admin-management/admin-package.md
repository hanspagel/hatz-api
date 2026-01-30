# Admin - Package

Querying packages within the Hatz platform.

## Get Packages

Get package(s) by ID or name. Must provide at least one parameter.

### Endpoint

`GET /v1/admin/packages`

### Query Parameters

* `id` (optional): Package ID to fetch (e.g., "package_abc123")
* `name` (optional): Package name to search for

Note: At least one of id or name must be provided.

###  Example Query - By Name

```bash
curl 'https://ai.hatz.ai/v1/admin/packages?name=Professional' \
  -H 'X-API-Key: $HATZ_API_KEY'
```

### Response

```json
[
  {
    "id": "package_abc123",
    "name": "Professional"
  }
]
```
