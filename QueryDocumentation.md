# Database Query Documentation

## Table of Contents
- [1. Overview](#1-overview)
- [2. Movie Management Queries](#2-movie-management-queries)
  - [2.1 Movie Retrieval Operations](#21-movie-retrieval-operations)
  - [2.2 Movie Creation Operations](#22-movie-creation-operations)
  - [2.3 Movie Update Operations](#23-movie-update-operations)
  - [2.4 Movie Deletion Operations](#24-movie-deletion-operations)
- [3. Query Parameters](#3-query-parameters)
- [4. Best Practices](#4-best-practices)
- [5. Performance Considerations](#5-performance-considerations)

## 1. Overview

This document provides comprehensive SQL query specifications for the SHM Streaming Platform database operations. All queries are optimized for performance and maintain data integrity through proper relationship management and constraint handling.

### Database Schema References
- **Primary Tables:** `movies`, `genres`, `media`, `movie_genre`
- **Relationship Type:** Many-to-many between movies and genres
- **Constraint Policy:** CASCADE deletion for referential integrity

## 2. Movie Management Queries

### 2.1 Movie Retrieval Operations

#### 2.1.1 Retrieve All Movies with Associated Data

**Base Query Structure:**
```sql
SELECT 
    m.*,
    g.genre_name,
    media.*
FROM movies m
LEFT JOIN movie_genre mg ON m.movie_id = mg.movie_id
LEFT JOIN genres g ON mg.genre_id = g.genre_id
LEFT JOIN media ON m.movie_id = media.movie_id
WHERE 1 = 1
```

**Purpose:** Retrieves comprehensive movie catalog with associated genres and media information  
**Return Set:** All movies with their complete metadata, genre associations, and media files  
**Performance Note:** Uses LEFT JOIN to include movies without genres or media files

#### 2.1.2 Dynamic Filtering Extensions

The base query supports dynamic filtering through conditional WHERE clause extensions:

**Search Functionality:**
```sql
AND (
    m.title LIKE CONCAT('%', ?, '%') 
    OR m.description LIKE CONCAT('%', ?, '%') 
    OR m.imdb_id LIKE CONCAT('%', ?, '%')
)
```
**Parameters:** Search term (string)  
**Scope:** Title, description, and IMDB identifier fields

**Genre-Based Filtering:**
```sql
AND g.genre_name LIKE CONCAT('%', ?, '%')
```
**Parameters:** Genre name (string)  
**Scope:** Exact or partial genre name matching

**Release Year Filtering:**
```sql
AND m.release_year = ?
```
**Parameters:** Release year (integer)  
**Scope:** Exact year matching

**Availability Status Filtering:**
```sql
AND m.is_available = ?
```
**Parameters:** Availability status (boolean)  
**Scope:** Content availability flag

#### 2.1.3 Movie Retrieval by Identifier

**Numeric Identifier Query:**
```sql
SELECT 
    m.*,
    g.genre_name,
    media.*
FROM movies m
LEFT JOIN movie_genre mg ON m.movie_id = mg.movie_id
LEFT JOIN genres g ON mg.genre_id = g.genre_id
LEFT JOIN media ON m.movie_id = media.movie_id
WHERE m.movie_id = ?
```
**Parameters:** Movie ID (integer)  
**Use Case:** Direct database ID lookup

**Slug-Based Identifier Query:**
```sql
SELECT 
    m.*,
    g.genre_name,
    media.*
FROM movies m
LEFT JOIN movie_genre mg ON m.movie_id = mg.movie_id
LEFT JOIN genres g ON mg.genre_id = g.genre_id
LEFT JOIN media ON m.movie_id = media.movie_id
WHERE LOWER(REPLACE(m.title, ' ', '-')) = LOWER(?)
```
**Parameters:** URL slug (string)  
**Use Case:** SEO-friendly URL routing  
**Processing:** Converts title to lowercase, replaces spaces with hyphens

### 2.2 Movie Creation Operations

#### 2.2.1 Primary Movie Record Creation

**Movie Entity Insertion:**
```sql
INSERT INTO movies (
    title,
    poster,
    description,
    release_year,
    duration,
    is_available,
    imdb_id
) VALUES (?, ?, ?, ?, ?, ?, ?)
```
**Parameters:** 
- `title` (string, required)
- `poster` (string, optional)
- `description` (text, optional)
- `release_year` (integer, required)
- `duration` (integer, required, minutes)
- `is_available` (boolean, default: true)
- `imdb_id` (string, optional)

#### 2.2.2 Genre Association Management

**Existing Genre Association:**
```sql
INSERT INTO movie_genre (movie_id, genre_id) 
VALUES (?, ?)
```
**Parameters:** Movie ID (integer), Genre ID (integer)  
**Prerequisite:** Genre must exist in genres table

**New Genre Creation:**
```sql
INSERT INTO genres (genre_name) 
VALUES (?)
```
**Parameters:** Genre name (string)  
**Use Case:** Creating genre that doesn't exist in system  
**Follow-up:** Execute genre association query after creation

### 2.3 Movie Update Operations

#### 2.3.1 Primary Movie Record Update

**Movie Metadata Update:**
```sql
UPDATE movies
SET 
    title = ?,
    poster = ?,
    description = ?,
    release_year = ?,
    duration = ?,
    is_available = ?,
    imdb_id = ?
WHERE movie_id = ?
```
**Parameters:** All movie fields plus Movie ID for WHERE condition  
**Scope:** Updates all editable movie attributes

#### 2.3.2 Genre Association Update

**Complete Genre Reassociation:**
```sql
-- Step 1: Remove existing associations
DELETE FROM movie_genre 
WHERE movie_id = ?;

-- Step 2: Create new genre if necessary
INSERT INTO genres (genre_name) 
VALUES (?);

-- Step 3: Create new association
INSERT INTO movie_genre (movie_id, genre_id) 
VALUES (?, ?);
```
**Process Flow:**
1. Clear existing genre associations
2. Create new genres if they don't exist
3. Establish new genre associations

**Parameters:** Movie ID, Genre name(s), Genre ID(s)

### 2.4 Movie Deletion Operations

#### 2.4.1 Complete Movie Removal

**Cascading Movie Deletion:**
```sql
DELETE FROM movies 
WHERE movie_id = ?
```
**Parameters:** Movie ID (integer)  
**Database Behavior:** CASCADE constraints automatically remove:
- Associated genre relationships
- Related media files
- User reviews and ratings
- Watch history entries

**Safety Note:** This operation is irreversible and removes all associated data

## 3. Query Parameters

### Parameter Types and Validation

| Parameter Type | SQL Type | Validation Requirements | Example Values |
|---------------|----------|------------------------|---------------|
| **Movie ID** | INTEGER | Positive integer, must exist | 1, 15, 2847 |
| **Title** | VARCHAR(255) | 1-255 characters, required | "Inception", "The Matrix" |
| **Description** | TEXT | 0-2000 characters, optional | Movie synopsis |
| **Release Year** | INTEGER | 1900-current year | 2010, 2023 |
| **Duration** | INTEGER | 1-600 minutes | 148, 95, 180 |
| **IMDB ID** | VARCHAR(20) | Optional, format: tt[0-9]+ | "tt1375666" |
| **Genre Name** | VARCHAR(100) | 1-100 characters | "Action", "Drama" |
| **Search Query** | VARCHAR(255) | 1-255 characters | "action movies" |
| **Availability** | BOOLEAN | true/false | true, false |

## 4. Best Practices

### 4.1 Query Optimization Guidelines

**Indexing Strategy:**
- Primary indexes on `movie_id`, `genre_id`
- Composite indexes on frequently filtered combinations
- Full-text indexes on `title` and `description` for search operations

**Parameter Binding:**
- Always use parameterized queries to prevent SQL injection
- Validate input parameters before query execution
- Use appropriate data types for parameter binding

**Transaction Management:**
- Wrap multi-step operations (create movie + genres) in transactions
- Implement proper rollback mechanisms for failed operations
- Use connection pooling for high-concurrency scenarios

### 4.2 Error Handling Protocols

**Common Error Scenarios:**
- Duplicate movie titles (handle with UNIQUE constraint violations)
- Referenced genre IDs that don't exist (handle with foreign key violations)
- Invalid parameter types (handle with input validation)
- Database connection failures (implement retry mechanisms)

## 5. Performance Considerations

### 5.1 Query Performance Optimization

**Large Dataset Handling:**
- Implement LIMIT and OFFSET for pagination
- Use covering indexes for frequently accessed columns
- Consider partitioning for tables with millions of records

**Join Optimization:**
- Monitor query execution plans for inefficient joins
- Consider denormalization for frequently accessed data
- Use appropriate join types based on data relationships

### 5.2 Monitoring and Maintenance

**Performance Metrics:**
- Track query execution times
- Monitor index usage statistics
- Analyze slow query logs regularly

**Database Maintenance:**
- Regular index rebuilding schedules
- Statistics updates for query optimizer
- Periodic cleanup of orphaned records

---