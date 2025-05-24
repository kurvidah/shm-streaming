# Admin API Documentation v2.0

## Overview

This document provides comprehensive documentation for the Admin API, which offers full administrative access to manage all system resources through RESTful endpoints. The API implements a generic CRUD controller pattern to ensure consistency across all resource endpoints.

## Architecture

### Generic CRUD Controller

The Admin API utilizes a generic CRUD controller implemented in `controllers/crudController.ts`. This controller provides standardized, reusable functions for handling Create, Read, Update, and Delete operations across all resources.

**Controller Features:**
- Dynamic table name configuration
- Configurable ID column specification
- Field-level access control (allowed/excluded fields)
- Consistent error handling and response formatting

### Standard HTTP Methods

| HTTP Method | Endpoint Pattern        | Operation | Controller Function |
|-------------|------------------------|-----------|-------------------|
| `GET`       | `/admin/{resource}`    | Retrieve all records | `getAll()`     |
| `GET`       | `/admin/{resource}/:id`| Retrieve single record | `getById()`   |
| `POST`      | `/admin/{resource}`    | Create new record | `createOne()`    |
| `PUT`       | `/admin/{resource}/:id`| Update existing record | `updateOne()` |
| `DELETE`    | `/admin/{resource}/:id`| Delete record | `deleteOne()`    |

## Authentication & Authorization

All Admin API endpoints require administrative privileges. Access control is enforced through the `admin` middleware, which validates user permissions before processing requests.

## Query Parameters & Filtering

### Standard Query Parameters

| Parameter | Scope | Type | Description | Default |
|-----------|-------|------|-------------|---------|
| `limit` | `GET` requests | Integer | Maximum number of records returned | 100 |
| `page` | `GET` requests | Integer | Page number for pagination | 1 |

### Field-Based Filtering

All `GET` collection endpoints support filtering by any available column using query parameters:

**Basic Filtering:**
```
GET /admin/{resource}?{field}={value}
```

**Comparison Operators:**

| Operator | Syntax | Description | Example |
|----------|--------|-------------|---------|
| Greater than | `field>value` | Records where field value exceeds specified value | `rating>3` |
| Less than | `field<value` | Records where field value is below specified value | `season<5` |
| Equals | `field=value` | Exact match filtering | `status=active` |

**Example Queries:**
- `GET /admin/movies?rating>3` - Retrieve movies with ratings above 3
- `GET /admin/media?season<5&status=available` - Retrieve available media from seasons 1-4
- `GET /admin/users?role=admin&region=NA` - Retrieve admin users from North America

## API Endpoints

### Billing Management

**Endpoint:** `/admin/billings`

**Supported Operations:**
- List all billing records with optional filtering
- Retrieve individual billing record
- Create new billing entry
- Update existing billing information
- Delete billing record

**Query Example:**
```http
GET /admin/billings?payment_status=paid&limit=5&page=2
```

**Request Body Schema (POST/PUT):**
```json
{
  "user_id": 1,
  "subscription_id": 2,
  "due_date": "2025-06-01",
  "payment_date": "2025-06-02",
  "payment_status": "paid",
  "payment_method": "credit_card",
  "amount": 19.99
}
```

### Device Management

**Endpoint:** `/admin/devices`

**Query Example:**
```http
GET /admin/devices?user_id=1&device_type=tv
```

**Request Body Schema (POST/PUT):**
```json
{
  "device_type": "tv",
  "device_name": "Living Room TV",
  "user_id": 1
}
```

### Media Content Management

**Endpoint:** `/admin/media`

**Query Example:**
```http
GET /admin/media?season=2&status=available
```

**Request Body Schema (POST/PUT):**
```json
{
  "episode": 3,
  "season": 2,
  "description": "The return of the hero.",
  "file_path": "/media/season2/ep3.mp4",
  "status": "available"
}
```

### Movie Management

**Endpoint:** `/admin/movies`

**Query Example:**
```http
GET /admin/movies?rating>3
```

**Request Body Schema (POST/PUT):**
```json
{
  "title": "Inception",
  "description": "A dream within a dream.",
  "release_date": "2010-07-16",
  "duration": 148,
  "rating": 4.8,
  "imdb_id": "tt1375666"
}
```

### Subscription Plan Management

**Endpoint:** `/admin/plans`

**Query Example:**
```http
GET /admin/plans?hd_available=true
```

**Request Body Schema (POST/PUT):**
```json
{
  "plan_name": "Premium",
  "price": 15.99,
  "max_devices": 4,
  "hd_available": true,
  "ultra_hd_available": true,
  "duration_days": 30
}
```

### Review Management

**Endpoint:** `/admin/reviews`

**Query Example:**
```http
GET /admin/reviews?movie_id=5&rating=5
```

**Request Body Schema (POST/PUT):**
```json
{
  "user_id": 1,
  "movie_id": 5,
  "media_id": null,
  "rating": 5,
  "review_text": "Amazing!"
}
```

### User Subscription Management

**Endpoint:** `/admin/subscriptions`

**Query Example:**
```http
GET /admin/subscriptions?user_id=1
```

**Request Body Schema (POST/PUT):**
```json
{
  "plan_id": 2,
  "user_id": 1,
  "start_date": "2025-05-01",
  "end_date": "2025-06-01"
}
```

### User Management

**Endpoint:** `/admin/users`

**Query Example:**
```http
GET /admin/users?role=admin&region=NA
```

**Request Body Schema (POST/PUT):**
```json
{
  "username": "johnsmith",
  "email": "john@example.com",
  "role": "admin",
  "gender": "male",
  "birthdate": "1990-01-01",
  "region": "NA"
}
```

> **Security Note:** The `GET /admin/users/:id` endpoint automatically excludes the `password` field from the response for security purposes.

## Response Format

All API responses follow a consistent structure:

**Success Response (200/201):**
```json
{
  "success": true,
  "data": { /* resource data */ },
  "message": "Operation completed successfully"
}
```

**Error Response (4xx/5xx):**
```json
{
  "success": false,
  "error": "Error description",
  "details": { /* additional error context */ }
}
```

## Best Practices

1. **Pagination:** Always use `limit` parameter for large datasets to optimize performance
2. **Filtering:** Combine multiple query parameters for precise data retrieval
3. **Error Handling:** Implement proper error handling for all API calls
4. **Security:** Ensure admin authentication tokens are properly managed and secured
5. **Rate Limiting:** Respect API rate limits to maintain system stability

---

*This documentation is current as of May 25, 2025. For the latest updates and additional technical details, please refer to the source code repository.*