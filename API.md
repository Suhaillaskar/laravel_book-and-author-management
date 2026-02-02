# API Documentation (Future Implementation)

## Overview
This document outlines potential REST API endpoints that can be added to the Book Management System.

## Base URL
```
http://localhost:8000/api
```

## Authentication
Future implementation may include token-based authentication (Laravel Sanctum).

## Endpoints

### Authors

#### Get All Authors
```
GET /api/authors
```
**Response:**
```json
{
  "data": [
    {
      "id": 1,
      "name": "J.K. Rowling",
      "email": "jk.rowling@example.com",
      "bio": "British author...",
      "birth_date": "1965-07-31",
      "nationality": "British",
      "books_count": 7,
      "created_at": "2024-01-01T00:00:00.000000Z",
      "updated_at": "2024-01-01T00:00:00.000000Z"
    }
  ],
  "meta": {
    "current_page": 1,
    "last_page": 5,
    "per_page": 10,
    "total": 50
  }
}
```

#### Get Single Author
```
GET /api/authors/{id}
```
**Response:**
```json
{
  "data": {
    "id": 1,
    "name": "J.K. Rowling",
    "email": "jk.rowling@example.com",
    "bio": "British author...",
    "birth_date": "1965-07-31",
    "nationality": "British",
    "books": [
      {
        "id": 1,
        "title": "Harry Potter and the Philosopher's Stone",
        "isbn": "978-0-7475-3269-9"
      }
    ]
  }
}
```

#### Create Author
```
POST /api/authors
```
**Request Body:**
```json
{
  "name": "Author Name",
  "email": "author@example.com",
  "bio": "Author biography",
  "birth_date": "1980-01-01",
  "nationality": "American"
}
```

#### Update Author
```
PUT /api/authors/{id}
```
**Request Body:** Same as Create Author

#### Delete Author
```
DELETE /api/authors/{id}
```
**Response:**
```json
{
  "message": "Author deleted successfully"
}
```

### Books

#### Get All Books
```
GET /api/books
```
**Query Parameters:**
- `author_id` - Filter by author
- `search` - Search in title and description
- `min_price` - Minimum price filter
- `max_price` - Maximum price filter

**Response:**
```json
{
  "data": [
    {
      "id": 1,
      "title": "Harry Potter and the Philosopher's Stone",
      "author": {
        "id": 1,
        "name": "J.K. Rowling"
      },
      "isbn": "978-0-7475-3269-9",
      "published_date": "1997-06-26",
      "pages": 223,
      "language": "English",
      "price": 19.99
    }
  ]
}
```

#### Get Single Book
```
GET /api/books/{id}
```

#### Create Book
```
POST /api/books
```
**Request Body:**
```json
{
  "title": "Book Title",
  "author_id": 1,
  "isbn": "978-0-123456-78-9",
  "published_date": "2024-01-01",
  "pages": 300,
  "language": "English",
  "description": "Book description",
  "price": 25.99
}
```

#### Update Book
```
PUT /api/books/{id}
```

#### Delete Book
```
DELETE /api/books/{id}
```

## Error Responses

### Validation Error (422)
```json
{
  "message": "The given data was invalid.",
  "errors": {
    "email": [
      "The email has already been taken."
    ]
  }
}
```

### Not Found (404)
```json
{
  "message": "Resource not found"
}
```

### Server Error (500)
```json
{
  "message": "Internal server error"
}
```

## Implementation Guide

To implement these API endpoints, you would need to:

1. Create API controllers in `app/Http/Controllers/Api/`
2. Define API routes in `routes/api.php`
3. Create API resources for data transformation
4. Implement authentication (Laravel Sanctum)
5. Add rate limiting
6. Write API tests

### Example API Controller Structure

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Author;
use Illuminate\Http\Request;

class AuthorApiController extends Controller
{
    public function index()
    {
        $authors = Author::withCount('books')->paginate(10);
        return response()->json($authors);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:authors',
            // ... other validations
        ]);

        $author = Author::create($validated);
        return response()->json($author, 201);
    }

    // ... other methods
}
```

## Notes
- All responses are in JSON format
- Timestamps are in ISO 8601 format
- Pagination follows Laravel's default structure
- API versioning can be implemented using URL prefixes (e.g., `/api/v1/`)
