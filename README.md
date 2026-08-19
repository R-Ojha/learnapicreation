# Enterprise Transaction Flow API - MuleSoft Integration & Error Handling Architecture

A production-ready MuleSoft 4 integration service demonstrating end-to-end HTTP request processing, dynamic header-based security and rate-limiting validations, and centralized HTTP error contract mappings.

---

## 📌 Architecture Overview

This application demonstrates a lightweight, consolidated API architecture built in **MuleSoft 4 (Anypoint Studio)**:
* **Consolidated Validation Layer:** Single-node multi-condition gate checking authentication, RBAC authorization, rate thresholds, and server operational state.
* **Resilient Error Handling:** Centralized `On Error Continue` strategy mapping functional and runtime exceptions directly to standard HTTP status codes (`400`, `401`, `403`, `429`, `500`, `503`).
* **Decoupled Status Mapping:** Propagation of `vars.httpStatus` to the HTTP Listener response headers, ensuring strict adherence to RESTful standards.

---

## 🛠️ API Specification

### Endpoint: `GET /coreTransactionFlow`

#### Request Headers
| Header Key | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | String | Yes | Bearer token (`Bearer my-secret-token`) |
| `role` | String | Yes | User access role (`admin`) |
| `request-count` | Number | No | Simulated rate limit counter (Max: `5`) |
| `maintenance` | Boolean | No | Maintenance mode trigger (`true` / `false`) |

#### Query Parameters
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `num1` | Number | Yes | First numerical operand |
| `num2` | Number | Yes | Second numerical operand (Cannot be `0`) |

---

## 📊 Error Contract Matrix

| HTTP Status | Error Type | Scenario Trigger | Sample Response |
| :--- | :--- | :--- | :--- |
| **`200 OK`** | Success | Valid headers and query parameters | `{"status": "success", "result": 30}` |
| **`400 Bad Request`** | Client Error | Non-numeric input parameters | `{"statusCode": 400, "error": "Bad Request", ...}` |
| **`401 Unauthorized`** | Security | Missing or invalid `Authorization` header | `{"statusCode": 401, "error": "Unauthorized", ...}` |
| **`403 Forbidden`** | Security (RBAC) | Role header is not `admin` | `{"statusCode": 403, "error": "Forbidden", ...}` |
| **`429 Too Many Requests`** | Governance | `request-count` exceeds threshold (> 5) | `{"statusCode": 429, "error": "Too Many Requests", ...}` |
| **`500 Internal Server Error`** | Server Error | Unhandled arithmetic exception (`num2=0`) | `{"statusCode": 500, "error": "Internal Server Error", ...}` |
| **`503 Service Unavailable`** | Maintenance | `maintenance: true` header flag | `{"statusCode": 503, "error": "Service Unavailable", ...}` |

---

## 🚀 Deployment & Local Setup

### Prerequisites
* **Anypoint Studio 7.x**
* **Mule Runtime 4.4.x / 4.6.x**
* **JDK 8 or 11**
* **Postman** for endpoint verification

### Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/learnapicreation.git
