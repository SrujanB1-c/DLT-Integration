# Database Schema – HubSpot Deals

## Table Name

`hubspot_deals`

---

## Fields

The `hubspot_deals` table stores normalized deal data extracted from the HubSpot Deals API.

| Field          | Description                               |
|----------------|-------------------------------------------|
| id             | Unique identifier of the deal             |
| dealname       | Name/title of the deal                    |
| amount         | Deal amount/value                         |
| stage          | Deal stage                                |
| closedate      | When the deal is (or was) closed          |
| createdate     | When the deal record was created          |
| updatedate     | When the deal record was last updated     |
| _extracted_at  | Timestamp when data was extracted from API |
| _scan_id       | Identifier of the ETL run/scan            |
| _tenant_id     | Tenant / customer identifier              |

---

## PostgreSQL Data Types

We use standard PostgreSQL types:

- `TEXT` – for string fields (`id`, `dealname`, `stage`, `_scan_id`, `_tenant_id`)
- `NUMERIC` – for numeric amounts (`amount`)
- `TIMESTAMP` – for date-time fields (`closedate`, `createdate`, `updatedate`, `_extracted_at`)

---

## Sample SQL – Table Definition

```sql
CREATE TABLE hubspot_deals (
  id TEXT PRIMARY KEY,
  dealname TEXT,
  amount NUMERIC,
  stage TEXT,
  closedate TIMESTAMP,
  createdate TIMESTAMP,
  updatedate TIMESTAMP,
  _extracted_at TIMESTAMP,
  _scan_id TEXT,
  _tenant_id TEXT
);
