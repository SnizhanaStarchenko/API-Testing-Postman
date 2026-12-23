# Restful-Booker API Testing (Postman)

API testing portfolio project for **Restful Booker**, built with Postman. The collection covers authentication, CRUD operations, authorization checks, negative testing, response assertions, dynamic environment state, and test data cleanup.

## Project Overview

This repository contains an exported Postman collection and environment configuration designed to run sequentially via **Postman Collection Runner**.

Dynamic environment variables (`token`, `bookingId`, and `expectedBooking`) carry state across requests so test execution stays consistent and self-contained.

## API Under Test

**Target API:** Restful Booker - https://restful-booker.herokuapp.com

### Endpoints Covered

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/auth` | Generate an authentication token |
| `GET` | `/booking` | Retrieve all booking IDs |
| `POST` | `/booking` | Create a new booking |
| `GET` | `/booking/{id}` | Retrieve a booking by ID |
| `PUT` | `/booking/{id}` | Fully update an existing booking |
| `PATCH` | `/booking/{id}` | Partially update an existing booking |
| `DELETE` | `/booking/{id}` | Delete a booking |

## Tools & Technologies

* **Postman** - API requests, Collection Runner, environment variables, and test automation
* **JavaScript** - writing test scripts and assertions
* **Git & GitHub** - version control and documentation

## Test Scope & Coverage

### 1. Positive Tests

* **Create Token:** verifies `200`, non-empty string `token`, saves `token` to environment.
* **Get All Booking IDs:** verifies `200` and array response.
* **Create Booking:** verifies `200`, numeric `bookingid`, matches request payload, saves `bookingId` and `expectedBooking`.
* **Get Booking:** verifies `200` and compares response body against `expectedBooking`.
* **Update Booking (PUT):** sends auth via `Cookie` header, verifies `200`, validates updated payload, updates `expectedBooking`.
* **Partial Update Booking (PATCH):** sends auth via `Cookie` header, verifies `200`, checks updated fields and preservation of unchanged fields.

### 2. Negative Tests

* **Get Booking With Invalid ID** (`/booking/999999999`): expects `404`.
* **Empty Booking Body** (`{}` on `POST /booking`): expects `500` (observed API behavior).
* **Invalid ID Format** (`/booking/abc`): expects `404`.
* **Update Booking Without Authentication:** expects `403`.
* **Delete Booking Without Authentication:** expects `403`.
* **Invalid Credentials:** expects `200`, `"reason": "Bad credentials"`, and absence of `token`.

### 3. Cleanup

* **Delete Booking:** deletes the test booking with `Cookie` auth, verifies `201` and `"Created"`, unsets `expectedBooking`.
* **Verify Booking Deleted:** requests the deleted booking, expects `404`, resets `bookingId` and `token`.

## Collection Structure & Execution Order

Folders must run in order:

`Positive Tests` → `Negative Tests` → `Cleanup`

`Positive Tests` creates the booking and token; `Negative Tests` reuses `bookingId` for authorization and error checks; `Cleanup` removes test data at the end.

## Headers & Scripting Notes

* Collection-level pre-request script sets `Accept: application/json`.
* `Content-Type: application/json` is configured for `POST`, `PUT`, and `PATCH` requests.
* Test scripts cover status codes, payload/field comparisons, data types, and `pm.environment.set()` / `pm.environment.unset()`.

## How to Run

1. Open **Postman**.
2. Import [Restful-Booker API Testing.postman_collection.json](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/postman/Restful-Booker%20API%20Testing.postman_collection.json) and [Restful-Booker Env.postman_environment.json](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/postman/Restful-Booker%20Env.postman_environment.json).
3. Select **Restful-Booker Env**.
4. Confirm `baseUrl` is https://restful-booker.herokuapp.com.
5. Open **Collection Runner** for **Restful-Booker API Testing**.
6. Keep folder order as **Positive Tests → Negative Tests → Cleanup** and run.

## Notable API Behaviors & Findings

* **Invalid credentials return HTTP 200:** `POST /auth` responds with `200` and `{"reason": "Bad credentials"}` instead of `401`.
* **Empty booking body returns HTTP 500:** `POST /booking` with `{}` triggers an internal server error (`500`) instead of `400 Bad Request`.

## Test Results & Screenshots

### Run results
![Run Results](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/screenshots/RunResults.png?raw=true)
*Postman Collection Runner execution summary confirming all automated assertions passed successfully.*

<details>
<summary><b>Click to expand additional screenshots</b> (Collection Structure, Create Booking, Automated Tests, Negative Test)</summary>

### Collection Structure
![Collection Structure](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/screenshots/CollectionStructure.png?raw=true)

*Organized Postman collection structure covering Positive Tests, Negative Tests, and Cleanup folders.*

### Create Booking
![Create Booking](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/screenshots/CreateBooking.png?raw=true)
*Sample `POST /booking` request with dynamic test data generation in the Pre-request script and response validation.*

### Automated Tests
![Automated Tests](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/screenshots/AutomatedTests.png?raw=true)
*Example of Postman Post-response test scripts verifying status codes, response schema, headers, and data accuracy.*

### Negative Test
![Negative Test](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/screenshots/NegativeTest.png?raw=true)
*Example of a negative test scenario validating API error handling and expected response.*

</details>

## Test Execution Summary

* Total requests: 14
* Total assertions: 23
* Passed: 23
* Failed: 0

## Project Files

| File | Description |
| :--- | :--- |
| [Restful-Booker API Testing.postman_collection.json](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/postman/Restful-Booker%20API%20Testing.postman_collection.json) | Exported Postman collection with requests and scripts |
| [Restful-Booker Env.postman_environment.json](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/postman/Restful-Booker%20Env.postman_environment.json) | Environment variables configuration |
| [README.md (this file)](https://github.com/SnizhanaStarchenko/API-Testing-Postman/blob/main/README.md) | Project documentation |

---

**Author:** Snizhana Starchenko
