# HubSpot Deals API Integration

## API

- **Name:** HubSpot CRM Deals API v3
- **Authentication:** Private App Access Token
- **Endpoint:**
  - `GET /crm/v3/objects/deals`

## Query Parameters

- `limit` – number of records to return per request.
- `after` – cursor for pagination; use the `paging.next.after` value from the previous response.
- `properties` – comma-separated list of deal properties you want in the response.
- `archived` – set to `false` (default) for active deals, `true` to include archived deals.

## Sample Response (JSON)
```json
{
  "results": [
    {
      "id": "123456",
      "properties": {
        "dealname": "Example deal",
        "amount": "1000",
        "dealstage": "appointmentscheduled"
      }
    }
  ],
  "paging": {
    "next": {
      "after": "NTI1Cg%3D%3D"
    }
  }
}
