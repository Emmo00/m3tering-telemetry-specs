# M3tering Telemetry Service API Specification

## 1. Health Check

**Endpoint:**

```
GET /health
```

**Description:**
Used to verify that the telemetry service is up and responsive.

**Response:**

* **200 OK**

```json
{ "status": "ok" }
```

---

## 2. Receive Batch Payloads

**Endpoint:**

```
POST /batch-payloads
```

**Description:**
Accepts an array of transaction payload objects from m3ter devices.

**Request Body:**
Array of objects with the following schema:

```json
[
  {
    "m3ter_id": "number",
    "message": "string" // transaction payload in hex or specified format
  }
]
```

**Example Request:**

```json
[
  {
    "m3ter_id": 2,
    "message": "000000000061919cbc1b88ebcf09830c89958803d100735ba94a9d037e5ce56da4d1caf891aca3b98b72bc9d0ebaa36248dd894081f022bd32d210b523ab655395f64a65586d5f01"
  }
]
```

**Response Codes:**

* **202 Accepted** → Payload accepted for processing.
* **400 Bad Request** → Invalid schema or malformed payload.
* **500 Internal Server Error** → Service failure.

**Success Response:**

```json
{
  "status": "accepted",
  "count": 1
}
```

---

Do you want me to extend this spec in **OpenAPI (Swagger) format** so you can plug it directly into tools like Postman or code generators?
