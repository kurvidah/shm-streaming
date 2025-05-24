# SHM Streaming Platform API Documentation v1.0

## Table of Contents
- [1. Overview](#1-overview)
- [2. Authentication & Authorization](#2-authentication--authorization)
- [3. User Management](#3-user-management)
- [4. Role Management](#4-role-management)
- [5. Subscription Management](#5-subscription-management)
- [6. Billing Operations](#6-billing-operations)
- [7. Content Management](#7-content-management)
- [8. Media Episodes](#8-media-episodes)
- [9. Watch History](#9-watch-history)
- [10. Review System](#10-review-system)
- [11. Device Management](#11-device-management)
- [12. Administrative Operations](#12-administrative-operations)
- [13. Security Implementation](#13-security-implementation)
- [14. Error Handling](#14-error-handling)
- [15. Rate Limiting](#15-rate-limiting)

## 1. Overview

### API Configuration
- **Base URL:** `/api/v1`
- **Content Type:** `application/json`
- **Protocol:** HTTPS (Production), HTTP (Development)
- **Authentication:** JWT Bearer Token
- **Version:** 1.0
- **API Standard:** RESTful Architecture

### Response Format
All API responses follow a consistent structure with appropriate HTTP status codes and standardized error handling.

## 2. Authentication & Authorization

### User Registration
**Endpoint:** `POST /auth/register`

Creates a new user account with comprehensive profile information.

**Request Parameters:**
```json
{
  "username": "string (required, 3-50 characters)",
  "email": "string (required, valid email format)",
  "password": "string (required, minimum 8 characters)",
  "gender": "string (optional, enum: male/female/other)",
  "age": "integer (optional, 13-120)",
  "region": "string (optional, ISO country code)"
}
```

**Success Response (201 Created):**
```json
{
  "success": true,
  "message": "User account created successfully",
  "data": {
    "user_id": "integer",
    "username": "string",
    "email": "string"
  }
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": "Validation failed",
  "details": {
    "email": "Email address already exists",
    "password": "Password must contain at least 8 characters"
  }
}
```

### User Authentication
**Endpoint:** `POST /auth/login`

Authenticates user credentials and returns a JWT access token.

**Request Parameters:**
```json
{
  "email": "string (required)",
  "password": "string (required)"
}
```

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Authentication successful",
  "data": {
    "user_id": "integer",
    "username": "string",
    "email": "string",
    "role_id": "integer",
    "token": "string (JWT)",
    "expires_in": "integer (seconds)"
  }
}
```

**Error Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": "Invalid credentials",
  "message": "Email or password is incorrect"
}
```

## 3. User Management

### Retrieve Current User Profile
**Endpoint:** `GET /users/me`  
**Authorization:** Bearer Token Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "user_id": "integer",
    "username": "string",
    "email": "string",
    "gender": "string",
    "birthdate": "ISO 8601 date string",
    "region": "string",
    "created_at": "ISO 8601 datetime",
    "last_login": "ISO 8601 datetime"
  }
}
```

### Update Current User Profile
**Endpoint:** `PUT /users/me`  
**Authorization:** Bearer Token Required

**Request Parameters:**
```json
{
  "username": "string (optional)",
  "email": "string (optional)",
  "gender": "string (optional)",
  "birthdate": "ISO 8601 date (optional)"
}
```

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Profile updated successfully",
  "data": {
    "user_id": "integer",
    "username": "string",
    "email": "string",
    "gender": "string",
    "birthdate": "ISO 8601 date"
  }
}
```

### Delete Current User Account
**Endpoint:** `DELETE /users/me`  
**Authorization:** Bearer Token Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "User account deleted successfully"
}
```

### Retrieve User by ID (Administrative)
**Endpoint:** `GET /users/:id`  
**Authorization:** Admin Role Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "user_id": "integer",
    "username": "string",
    "email": "string",
    "gender": "string",
    "birthdate": "ISO 8601 date",
    "region": "string",
    "role": "string",
    "status": "string",
    "created_at": "ISO 8601 datetime"
  }
}
```

### Retrieve All Users (Administrative)
**Endpoint:** `GET /users`  
**Authorization:** Moderator Role Required

**Query Parameters:**
- `limit` (integer): Maximum records returned (default: 50, max: 100)
- `page` (integer): Page number for pagination (default: 1)
- `search` (string): Search by username or email
- `role` (string): Filter by user role
- `status` (string): Filter by account status

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "users": [
      {
        "user_id": "integer",
        "username": "string",
        "email": "string",
        "gender": "string",
        "birthdate": "ISO 8601 date",
        "role": "string",
        "status": "string",
        "created_at": "ISO 8601 datetime"
      }
    ],
    "pagination": {
      "current_page": "integer",
      "total_pages": "integer",
      "total_records": "integer",
      "limit": "integer"
    }
  }
}
```

### Update User by ID (Administrative)
**Endpoint:** `PUT /users/:id`  
**Authorization:** Admin Role Required

**Request Parameters:**
```json
{
  "username": "string (optional)",
  "email": "string (optional)",
  "gender": "string (optional)",
  "birthdate": "ISO 8601 date (optional)",
  "role": "string (optional)",
  "status": "string (optional)"
}
```

### Delete User by ID (Administrative)
**Endpoint:** `DELETE /users/:id`  
**Authorization:** Admin Role Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "User account deleted successfully"
}
```

## 4. Role Management

### Retrieve All Roles
**Endpoint:** `GET /roles`  
**Authorization:** Bearer Token Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "role_id": "integer",
      "role_name": "string",
      "description": "string",
      "permissions": ["array of strings"]
    }
  ]
}
```

### Create New Role (Administrative)
**Endpoint:** `POST /roles`  
**Authorization:** Admin Role Required

**Request Parameters:**
```json
{
  "role_name": "string (required)",
  "description": "string (optional)",
  "permissions": ["array of permission strings (optional)"]
}
```

**Success Response (201 Created):**
```json
{
  "success": true,
  "message": "Role created successfully",
  "data": {
    "role_id": "integer",
    "role_name": "string",
    "description": "string"
  }
}
```

## 5. Subscription Management

### Retrieve All Subscription Plans
**Endpoint:** `GET /plans`  
**Authorization:** Public Access

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "plan_id": "integer",
      "plan_name": "string",
      "description": "string",
      "price": "decimal",
      "currency": "string",
      "max_devices": "integer",
      "hd_available": "boolean",
      "ultra_hd_available": "boolean",
      "duration_days": "integer",
      "features": ["array of strings"],
      "is_active": "boolean"
    }
  ]
}
```

### Retrieve Subscription Plan Details
**Endpoint:** `GET /plans/:id`  
**Authorization:** Public Access

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "plan_id": "integer",
    "plan_name": "string",
    "description": "string",
    "price": "decimal",
    "currency": "string",
    "max_devices": "integer",
    "hd_available": "boolean",
    "ultra_hd_available": "boolean",
    "duration_days": "integer",
    "features": ["array of strings"],
    "is_active": "boolean",
    "created_at": "ISO 8601 datetime"
  }
}
```

### Create Subscription Plan (Administrative)
**Endpoint:** `POST /plans`  
**Authorization:** Admin Role Required

**Request Parameters:**
```json
{
  "plan_name": "string (required)",
  "description": "string (optional)",
  "price": "decimal (required)",
  "currency": "string (default: USD)",
  "max_devices": "integer (required)",
  "hd_available": "boolean (default: false)",
  "ultra_hd_available": "boolean (default: false)",
  "duration_days": "integer (required)"
}
```

### Subscribe to Plan
**Endpoint:** `POST /subscriptions`  
**Authorization:** Bearer Token Required

**Request Parameters:**
```json
{
  "plan_id": "integer (required)",
  "payment_method": "string (optional)"
}
```

**Success Response (201 Created):**
```json
{
  "success": true,
  "message": "Subscription created successfully",
  "data": {
    "subscription_id": "integer",
    "plan_id": "integer",
    "user_id": "integer",
    "start_date": "ISO 8601 date",
    "end_date": "ISO 8601 date",
    "status": "string",
    "auto_renewal": "boolean"
  }
}
```

### Retrieve Current User Subscriptions
**Endpoint:** `GET /subscriptions/me`  
**Authorization:** Bearer Token Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "subscription_id": "integer",
      "plan_name": "string",
      "status": "string",
      "start_date": "ISO 8601 date",
      "end_date": "ISO 8601 date",
      "auto_renewal": "boolean",
      "days_remaining": "integer"
    }
  ]
}
```

### Retrieve Subscription Details (Administrative)
**Endpoint:** `GET /subscriptions/:id`  
**Authorization:** Admin Role Required

## 6. Billing Operations

### Retrieve User Billing History
**Endpoint:** `GET /billing/me`  
**Authorization:** Bearer Token Required

**Query Parameters:**
- `limit` (integer): Maximum records (default: 25)
- `page` (integer): Page number (default: 1)
- `status` (string): Filter by payment status

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "billing_records": [
      {
        "billing_id": "integer",
        "subscription_id": "integer",
        "amount": "decimal",
        "currency": "string",
        "due_date": "ISO 8601 date",
        "payment_date": "ISO 8601 date",
        "payment_status": "string",
        "payment_method": "string",
        "transaction_id": "string"
      }
    ],
    "pagination": {
      "current_page": "integer",
      "total_pages": "integer",
      "total_records": "integer"
    }
  }
}
```

### Process Payment
**Endpoint:** `POST /billing/pay`  
**Authorization:** Bearer Token Required

**Request Parameters:**
```json
{
  "user_subscription_id": "integer (required)",
  "amount": "decimal (required)",
  "payment_method": "string (required)",
  "payment_token": "string (optional)"
}
```

**Success Response (200 OK):**
```json
{
  "success": true,
  "message": "Payment processed successfully",
  "data": {
    "transaction_id": "string",
    "amount": "decimal",
    "status": "string",
    "payment_date": "ISO 8601 datetime"
  }
}
```

## 7. Content Management

### Retrieve Movies Catalog
**Endpoint:** `GET /movies`  
**Authorization:** Bearer Token Required

**Query Parameters:**
- `search` (string): Search by title or description
- `genre` (string): Filter by genre
- `release_year` (integer): Filter by release year
- `is_available` (boolean): Filter by availability
- `limit` (integer): Maximum records (default: 20)
- `page` (integer): Page number (default: 1)
- `sort` (string): Sort order (title, release_year, rating)

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "movies": [
      {
        "movie_id": "integer",
        "title": "string",
        "poster": "string (URL)",
        "description": "string",
        "release_year": "integer",
        "genres": ["array of strings"],
        "duration": "integer (minutes)",
        "rating": "decimal",
        "is_available": "boolean",
        "imdb_id": "string",
        "slug": "string",
        "media_count": "integer"
      }
    ],
    "pagination": {
      "current_page": "integer",
      "total_pages": "integer",
      "total_records": "integer"
    }
  }
}
```

### Retrieve Movie Details
**Endpoint:** `GET /movies/:id`  
**Authorization:** Bearer Token Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "movie_id": "integer",
    "title": "string",
    "poster": "string (URL)",
    "description": "string",
    "release_year": "integer",
    "genres": ["array of strings"],
    "duration": "integer",
    "rating": "decimal",
    "is_available": "boolean",
    "imdb_id": "string",
    "slug": "string",
    "created_at": "ISO 8601 datetime",
    "media": [
      {
        "media_id": "integer",
        "episode": "integer",
        "season": "integer",
        "description": "string",
        "file_path": "string",
        "duration": "integer",
        "status": "string"
      }
    ]
  }
}
```

### Create Movie (Administrative)
**Endpoint:** `POST /movies`  
**Authorization:** Admin Role Required

**Request Parameters:**
```json
{
  "title": "string (required)",
  "poster": "string (URL, optional)",
  "description": "string (optional)",
  "release_year": "integer (required)",
  "genres": ["array of strings (optional)"],
  "duration": "integer (required, minutes)",
  "rating": "decimal (optional)",
  "is_available": "boolean (default: true)",
  "imdb_id": "string (optional)"
}
```

### Update Movie (Administrative)
**Endpoint:** `PUT /movies/:id`  
**Authorization:** Admin Role Required

### Delete Movie (Administrative)
**Endpoint:** `DELETE /movies/:id`  
**Authorization:** Admin Role Required

## 8. Media Episodes

### Retrieve Movie Episodes
**Endpoint:** `GET /movies/:id/media`  
**Authorization:** Bearer Token Required

### Add Episode to Movie (Administrative)
**Endpoint:** `POST /movies/:id/media`  
**Authorization:** Admin Role Required

**Request Parameters:**
```json
{
  "episode": "integer (required)",
  "season": "integer (optional)",
  "description": "string (optional)",
  "file_path": "string (required)",
  "duration": "integer (optional, seconds)"
}
```

## 9. Watch History

### Record Watch Activity
**Endpoint:** `POST /watch-history`  
**Authorization:** Bearer Token Required

**Request Parameters:**
```json
{
  "movie_id": "integer (required)",
  "media_id": "integer (optional)",
  "watch_duration": "integer (required, seconds)",
  "completed": "boolean (default: false)"
}
```

### Retrieve User Watch History
**Endpoint:** `GET /watch-history`  
**Authorization:** Bearer Token Required

**Query Parameters:**
- `limit` (integer): Maximum records (default: 25)
- `page` (integer): Page number (default: 1)

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "watch_history": [
      {
        "watch_id": "integer",
        "movie_id": "integer",
        "movie_title": "string",
        "watch_duration": "integer",
        "total_duration": "integer",
        "progress_percentage": "decimal",
        "completed": "boolean",
        "last_watched": "ISO 8601 datetime"
      }
    ],
    "pagination": {
      "current_page": "integer",
      "total_pages": "integer",
      "total_records": "integer"
    }
  }
}
```

## 10. Review System

### Submit Movie Review
**Endpoint:** `POST /reviews`  
**Authorization:** Bearer Token Required

**Request Parameters:**
```json
{
  "movie_id": "integer (required)",
  "media_id": "integer (optional)",
  "rating": "integer (required, 1-5)",
  "review_text": "string (optional, max 1000 characters)"
}
```

**Success Response (201 Created):**
```json
{
  "success": true,
  "message": "Review submitted successfully",
  "data": {
    "review_id": "integer",
    "movie_id": "integer",
    "rating": "integer",
    "review_text": "string",
    "created_at": "ISO 8601 datetime"
  }
}
```

### Retrieve Movie Reviews
**Endpoint:** `GET /reviews/movie/:movie_id`  
**Authorization:** Bearer Token Required

**Query Parameters:**
- `limit` (integer): Maximum records (default: 20)
- `page` (integer): Page number (default: 1)
- `sort` (string): Sort order (newest, oldest, rating_high, rating_low)

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": {
    "reviews": [
      {
        "review_id": "integer",
        "user_id": "integer",
        "username": "string",
        "rating": "integer",
        "review_text": "string",
        "created_at": "ISO 8601 datetime",
        "helpful_count": "integer"
      }
    ],
    "statistics": {
      "average_rating": "decimal",
      "total_reviews": "integer",
      "rating_distribution": {
        "1": "integer",
        "2": "integer",
        "3": "integer",
        "4": "integer",
        "5": "integer"
      }
    }
  }
}
```

## 11. Device Management

### Retrieve Registered Devices
**Endpoint:** `GET /devices`  
**Authorization:** Bearer Token Required

**Success Response (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "device_id": "integer",
      "device_type": "string",
      "device_name": "string",
      "platform": "string",
      "last_used": "ISO 8601 datetime",
      "is_active": "boolean",
      "registered_at": "ISO 8601 datetime"
    }
  ]
}
```

### Register New Device
**Endpoint:** `POST /devices`  
**Authorization:** Bearer Token Required

**Request Parameters:**
```json
{
  "device_type": "string (required: mobile, tablet, tv, desktop)",
  "device_name": "string (required)",
  "platform": "string (optional)",
  "device_info": "object (optional)"
}
```

**Success Response (201 Created):**
```json
{
  "success": true,
  "message": "Device registered successfully",
  "data": {
    "device_id": "integer",
    "device_type": "string",
    "device_name": "string",
    "status": "active"
  }
}
```

## 12. Administrative Operations

All administrative routes require appropriate role-based authorization.

### Administrative User Management
- `GET /admin/users` - Retrieve all users with advanced filtering
- `PATCH /admin/users/:id` - Partial user profile updates
- `DELETE /admin/users/:id` - Permanent user account deletion

### Administrative Billing Management
- `GET /admin/billing` - Comprehensive billing analytics
- `POST /admin/billing/refund` - Process refund transactions

### Administrative Content Management
- `GET /admin/movies` - Enhanced movie catalog with administrative metadata
- `POST /admin/movies/bulk` - Bulk content import operations

### System Analytics
- `GET /admin/analytics/users` - User engagement analytics
- `GET /admin/analytics/content` - Content performance metrics
- `GET /admin/analytics/revenue` - Financial reporting

## 13. Security Implementation

### Authentication Requirements
- **Protected Routes:** Require valid JWT token in `Authorization: Bearer <token>` header
- **Token Expiration:** Tokens expire after 24 hours
- **Refresh Mechanism:** Automatic token refresh available through `/auth/refresh`

### Role-Based Authorization
| Role | Permissions |
|------|------------|
| **User** | Basic content access, profile management, subscription management |
| **Moderator** | User list access, content moderation, basic administrative functions |
| **Admin** | Full system access, user management, content management, financial operations |

### Security Headers
All responses include appropriate security headers:
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `X-XSS-Protection: 1; mode=block`
- `Strict-Transport-Security: max-age=31536000`

## 14. Error Handling

### Standard Error Response Format
```json
{
  "success": false,
  "error": "Error type",
  "message": "Human-readable error description",
  "details": {
    "field": "Specific field error message"
  },
  "error_code": "SPECIFIC_ERROR_CODE",
  "timestamp": "ISO 8601 datetime"
}
```

### HTTP Status Codes
| Status Code | Description | Usage |
|-------------|-------------|-------|
| 200 | OK | Successful GET, PUT, DELETE operations |
| 201 | Created | Successful POST operations |
| 400 | Bad Request | Invalid request parameters or validation errors |
| 401 | Unauthorized | Authentication required or invalid credentials |
| 403 | Forbidden | Insufficient permissions for requested operation |
| 404 | Not Found | Requested resource does not exist |
| 409 | Conflict | Resource conflict (e.g., duplicate email) |
| 422 | Unprocessable Entity | Validation errors with detailed field information |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server errors |

## 15. Rate Limiting

### Rate Limit Configuration
| Endpoint Category | Requests per Minute | Requests per Hour |
|------------------|-------------------|------------------|
| Authentication | 5 | 20 |
| User Operations | 60 | 1000 |
| Content Browsing | 120 | 5000 |
| Administrative | 30 | 500 |

### Rate Limit Headers
All responses include rate limiting information:
- `X-RateLimit-Limit`: Maximum requests allowed
- `X-RateLimit-Remaining`: Remaining requests in current window
- `X-RateLimit-Reset`: Timestamp when limit resets

---

## Future Enhancements

### Planned Features
- **Content Recommendations:** `GET /movies/recommendations`
- **Top-Rated Content:** `GET /movies/top-rated`
- **Password Recovery:** `POST /auth/forgot-password`
- **Password Management:** `PATCH /users/update-password`
- **Advanced Search:** Enhanced filtering and search capabilities
- **Social Features:** User following, shared watchlists
- **Content Analytics:** Detailed viewing statistics and insights

---
