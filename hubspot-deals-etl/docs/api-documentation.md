# API Documentation

This document describes the REST API exposed by the HubSpot Deals ETL service.

---

## Authentication

All endpoints (except `/health`) require a **Bearer token**.

GET    /health
POST   /scan/start
GET    /scan/status
GET    /docs/


### HTTP Header

```http
Authorization: Bearer YOUR_API_TOKEN
Content-Type: application/json

#### Health Check

**Endpoint**

GET /health
 