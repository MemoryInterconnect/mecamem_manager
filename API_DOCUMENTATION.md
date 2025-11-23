# MECA Swap REST API Documentation

## Overview

The MECA Swap REST API provides a management interface for MECA swap allocations. It allows you to create, list, retrieve, and delete swap allocations backed by NBD (Network Block Device) devices.

**Base URL:** `/api/v1`

**Content-Type:** `application/json`

---

## Table of Contents

1. [Data Models](#data-models)
2. [Endpoints](#endpoints)
   - [Create MECA Swap Allocation](#1-create-meca-swap-allocation)
   - [List MECA Swap Allocations](#2-list-meca-swap-allocations)
   - [Get Single MECA Swap Allocation](#3-get-single-meca-swap-allocation)
   - [Delete MECA Swap Allocation](#4-delete-meca-swap-allocation)
3. [Error Responses](#error-responses)
4. [Examples](#examples)

---

## Data Models

### MecaSwapCreate (Request)

Request body for creating a new MECA swap allocation.

```json
{
  "size_mb": 8192,
  "owner": "user1"
}
```

**Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `size_mb` | integer | No | Size of the swap allocation in megabytes. If not provided, uses system default. |
| `owner` | string | No | An opaque identifier for the owner of this allocation. Can be any string value. |

**Notes:**
- Both fields are optional
- If `size_mb` is omitted, the underlying `get_meca_mem` command will determine the size
- If `owner` is omitted, it will be stored as `null`

---

### MecaSwapResponse (Response)

Represents a single MECA swap allocation.

```json
{
  "id": 42,
  "nbd_device": "/dev/nbd2",
  "size_mb": 8192,
  "status": "active",
  "owner": "user1",
  "created_at": "2025-11-23T10:00:00Z",
  "updated_at": "2025-11-23T10:00:00Z"
}
```

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Unique identifier for this allocation (primary key) |
| `nbd_device` | string | Path to the NBD device (e.g., `/dev/nbd2`) |
| `size_mb` | integer or null | Size in megabytes, may be null if not determined |
| `status` | string | Current status: `"active"`, `"deleted"`, or `"failed"` |
| `owner` | string or null | Owner identifier, may be null |
| `created_at` | string (ISO 8601) | UTC timestamp when the allocation was created |
| `updated_at` | string (ISO 8601) | UTC timestamp when the allocation was last updated |

**Status Values:**
- `"active"` - The swap allocation is currently active and in use
- `"deleted"` - The swap allocation has been freed/deleted
- `"failed"` - The allocation attempt failed (for debugging purposes)

---

### MecaSwapListResponse (Response)

Paginated list of MECA swap allocations.

```json
{
  "items": [
    {
      "id": 42,
      "nbd_device": "/dev/nbd2",
      "size_mb": 8192,
      "status": "active",
      "owner": "user1",
      "created_at": "2025-11-23T10:00:00Z",
      "updated_at": "2025-11-23T10:00:00Z"
    },
    {
      "id": 43,
      "nbd_device": "/dev/nbd3",
      "size_mb": 4096,
      "status": "active",
      "owner": "user2",
      "created_at": "2025-11-23T10:05:00Z",
      "updated_at": "2025-11-23T10:05:00Z"
    }
  ],
  "total": 2
}
```

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `items` | array | Array of `MecaSwapResponse` objects |
| `total` | integer | Total number of allocations matching the query (not limited by pagination) |

---

## Endpoints

### 1. Create MECA Swap Allocation

Creates a new MECA swap allocation by calling the system-level `get_meca_mem` program.

**Endpoint:** `POST /api/v1/meca-swaps`

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "size_mb": 8192,
  "owner": "user1"
}
```

**Success Response:**

- **Status Code:** `201 Created`
- **Response Body:**
```json
{
  "id": 42,
  "nbd_device": "/dev/nbd2",
  "size_mb": 8192,
  "status": "active",
  "owner": "user1",
  "created_at": "2025-11-23T10:00:00Z",
  "updated_at": "2025-11-23T10:00:00Z"
}
```

**Error Responses:**

| Status Code | Scenario | Response Body |
|-------------|----------|---------------|
| `400 Bad Request` | Invalid request payload | `{"detail": "Validation error message"}` |
| `422 Unprocessable Entity` | Schema validation failed | FastAPI default validation error |
| `500 Internal Server Error` | System call failed | `{"detail": "Failed to allocate MECA memory: <error>"}` |

**Behavior:**

1. Validates the input request body
2. Calls `get_meca_mem` system program with the specified size (if provided)
3. Parses the output to extract the NBD device path and actual size
4. Creates a database record with `status="active"`
5. Returns the created resource

**Notes:**
- If the system call fails, no `active` record is created
- A `failed` status record may be created for debugging purposes
- The `nbd_device` path is extracted from the `get_meca_mem` output
- The allocation is immediately active and available for use

---

### 2. List MECA Swap Allocations

Retrieves a paginated list of MECA swap allocations with optional filtering.

**Endpoint:** `GET /api/v1/meca-swaps`

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `owner` | string | No | - | Filter by owner identifier |
| `status` | string | No | - | Filter by status (`active`, `deleted`, `failed`) |
| `limit` | integer | No | 50 | Maximum number of items to return |
| `offset` | integer | No | 0 | Number of items to skip (for pagination) |

**Success Response:**

- **Status Code:** `200 OK`
- **Response Body:**
```json
{
  "items": [
    {
      "id": 42,
      "nbd_device": "/dev/nbd2",
      "size_mb": 8192,
      "status": "active",
      "owner": "user1",
      "created_at": "2025-11-23T10:00:00Z",
      "updated_at": "2025-11-23T10:00:00Z"
    }
  ],
  "total": 1
}
```

**Examples:**

```bash
# Get all allocations
GET /api/v1/meca-swaps

# Get allocations for a specific owner
GET /api/v1/meca-swaps?owner=user1

# Get only active allocations
GET /api/v1/meca-swaps?status=active

# Paginate results (get items 50-99)
GET /api/v1/meca-swaps?limit=50&offset=50

# Combine filters
GET /api/v1/meca-swaps?owner=user1&status=active&limit=10
```

**Notes:**
- Results are paginated with a default limit of 50 items
- The `total` field indicates the total count across all pages
- All filters are optional and can be combined
- Empty result set returns `{"items": [], "total": 0}`

---

### 3. Get Single MECA Swap Allocation

Retrieves details of a specific MECA swap allocation by ID.

**Endpoint:** `GET /api/v1/meca-swaps/{id}`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | integer | The unique identifier of the allocation |

**Success Response:**

- **Status Code:** `200 OK`
- **Response Body:**
```json
{
  "id": 42,
  "nbd_device": "/dev/nbd2",
  "size_mb": 8192,
  "status": "active",
  "owner": "user1",
  "created_at": "2025-11-23T10:00:00Z",
  "updated_at": "2025-11-23T10:00:00Z"
}
```

**Error Responses:**

| Status Code | Scenario | Response Body |
|-------------|----------|---------------|
| `404 Not Found` | Allocation ID does not exist | `{"detail": "Not Found"}` |

**Example:**

```bash
GET /api/v1/meca-swaps/42
```

---

### 4. Delete MECA Swap Allocation

Frees a MECA swap allocation by calling the system-level `free_meca_mem` program and marking the record as deleted.

**Endpoint:** `DELETE /api/v1/meca-swaps/{id}`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | integer | The unique identifier of the allocation to delete |

**Success Response:**

- **Status Code:** `204 No Content`
- **Response Body:** *(empty)*

**Error Responses:**

| Status Code | Scenario | Response Body |
|-------------|----------|---------------|
| `404 Not Found` | Allocation ID does not exist | `{"detail": "Not Found"}` |
| `500 Internal Server Error` | System call failed | `{"detail": "Failed to free MECA memory: <error>"}` |

**Behavior:**

The behavior depends on the current status of the allocation:

1. **Status is `"active"`:**
   - Calls `free_meca_mem` with the NBD device path
   - On success: Updates status to `"deleted"`, updates `updated_at` timestamp
   - On failure: Returns 500 error, status remains `"active"`

2. **Status is `"deleted"`:**
   - Operation is idempotent
   - Does not call `free_meca_mem` again
   - Returns 204 No Content immediately

3. **Status is `"failed"`:**
   - Marks the record as `"deleted"` without calling `free_meca_mem`
   - Updates `updated_at` timestamp
   - Returns 204 No Content

**Example:**

```bash
DELETE /api/v1/meca-swaps/42
```

**Notes:**
- This operation is idempotent - calling DELETE multiple times on the same resource is safe
- Once deleted, the allocation cannot be reactivated
- The database record is retained (soft delete) for audit purposes
- If the system call fails, the status remains unchanged to allow retry

---

## Error Responses

All error responses follow a consistent JSON format:

```json
{
  "detail": "Error message describing what went wrong"
}
```

### Common Error Status Codes

| Status Code | Meaning | When It Occurs |
|-------------|---------|----------------|
| `400 Bad Request` | Invalid request | Malformed JSON or invalid parameter values |
| `404 Not Found` | Resource not found | Requested allocation ID does not exist |
| `422 Unprocessable Entity` | Validation error | Request body doesn't match the expected schema |
| `500 Internal Server Error` | Server error | System call failure or unexpected error |

### Error Examples

**400 Bad Request:**
```json
{
  "detail": "Invalid value for size_mb: must be positive"
}
```

**404 Not Found:**
```json
{
  "detail": "Not Found"
}
```

**422 Unprocessable Entity:**
```json
{
  "detail": [
    {
      "loc": ["body", "size_mb"],
      "msg": "value is not a valid integer",
      "type": "type_error.integer"
    }
  ]
}
```

**500 Internal Server Error:**
```json
{
  "detail": "Failed to allocate MECA memory: get_meca_mem returned error code 1"
}
```

---

## Examples

### Complete Workflow

#### 1. Create a new allocation

```bash
curl -X POST http://localhost:8000/api/v1/meca-swaps \
  -H "Content-Type: application/json" \
  -d '{
    "size_mb": 8192,
    "owner": "user1"
  }'
```

**Response:**
```json
{
  "id": 1,
  "nbd_device": "/dev/nbd2",
  "size_mb": 8192,
  "status": "active",
  "owner": "user1",
  "created_at": "2025-11-23T10:00:00Z",
  "updated_at": "2025-11-23T10:00:00Z"
}
```

#### 2. List all allocations

```bash
curl http://localhost:8000/api/v1/meca-swaps
```

**Response:**
```json
{
  "items": [
    {
      "id": 1,
      "nbd_device": "/dev/nbd2",
      "size_mb": 8192,
      "status": "active",
      "owner": "user1",
      "created_at": "2025-11-23T10:00:00Z",
      "updated_at": "2025-11-23T10:00:00Z"
    }
  ],
  "total": 1
}
```

#### 3. Get specific allocation

```bash
curl http://localhost:8000/api/v1/meca-swaps/1
```

**Response:**
```json
{
  "id": 1,
  "nbd_device": "/dev/nbd2",
  "size_mb": 8192,
  "status": "active",
  "owner": "user1",
  "created_at": "2025-11-23T10:00:00Z",
  "updated_at": "2025-11-23T10:00:00Z"
}
```

#### 4. Delete allocation

```bash
curl -X DELETE http://localhost:8000/api/v1/meca-swaps/1
```

**Response:** `204 No Content` (empty body)

#### 5. Verify deletion

```bash
curl http://localhost:8000/api/v1/meca-swaps/1
```

**Response:**
```json
{
  "id": 1,
  "nbd_device": "/dev/nbd2",
  "size_mb": 8192,
  "status": "deleted",
  "owner": "user1",
  "created_at": "2025-11-23T10:00:00Z",
  "updated_at": "2025-11-23T10:05:00Z"
}
```

### Advanced Examples

#### Create allocation with minimal parameters

```bash
curl -X POST http://localhost:8000/api/v1/meca-swaps \
  -H "Content-Type: application/json" \
  -d '{}'
```

#### Filter by owner

```bash
curl "http://localhost:8000/api/v1/meca-swaps?owner=user1"
```

#### Filter by status

```bash
curl "http://localhost:8000/api/v1/meca-swaps?status=active"
```

#### Paginate results

```bash
# First page (items 0-49)
curl "http://localhost:8000/api/v1/meca-swaps?limit=50&offset=0"

# Second page (items 50-99)
curl "http://localhost:8000/api/v1/meca-swaps?limit=50&offset=50"
```

#### Combine multiple filters

```bash
curl "http://localhost:8000/api/v1/meca-swaps?owner=user1&status=active&limit=20&offset=0"
```

---

## Notes and Best Practices

### Idempotency

- **DELETE operations are idempotent:** Calling DELETE on an already-deleted allocation returns 204 without error
- **POST operations are NOT idempotent:** Each POST creates a new allocation with a new NBD device

### Resource Lifecycle

```
[Created] --POST--> [active] --DELETE--> [deleted]
                      |
                      +---(system call fails)---> [active] (retry possible)

[Created] --POST (fails)--> [failed] --DELETE--> [deleted]
```

### Status Transitions

- `active` → `deleted`: Normal deletion flow
- `failed` → `deleted`: Cleanup of failed allocations
- `deleted` → (terminal state): No transitions from deleted

### Concurrency Considerations

- The API does not prevent concurrent creation of multiple allocations
- NBD device assignment is handled by the `get_meca_mem` system program
- Each allocation receives a unique NBD device

### Audit Trail

- All allocations are retained in the database even after deletion
- Use the `created_at` and `updated_at` timestamps to track lifecycle
- Query `status=deleted` to see historical allocations

### Error Recovery

- If a DELETE operation fails (500 error), the status remains `active`
- You can retry the DELETE operation
- For `failed` allocations, DELETE will clean them up without calling the system program

---

## API Versioning

The current API version is **v1**, indicated by the `/api/v1` prefix in all endpoints.

Future versions may be introduced as `/api/v2`, `/api/v3`, etc., while maintaining backward compatibility with v1.

---

## Support

For issues or questions about this API, please refer to the main README.md file in the project repository.
