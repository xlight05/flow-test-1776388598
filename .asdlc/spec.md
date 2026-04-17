# Overview

The Todo List REST API is a backend service that enables users to create, manage, and track personal tasks through a set of HTTP endpoints. It provides persistent storage for todo items, allowing client applications (web, mobile, or CLI) to integrate a reliable task management backend without building their own storage layer.

The target users are application developers who need a dependable, well-documented task management API, and end users who interact with it indirectly through client applications. The system prioritizes simplicity, data integrity, and predictable behavior, exposing a clean resource-oriented API over standard HTTP with durable persistence.

The high-level approach is to offer standard CRUD operations over todo items, with filtering, pagination, and status tracking, secured by authentication and backed by a relational data store that ensures consistency and durability.

# Capabilities

## Todo Item Management
- Users can create a new todo item with a title, optional description, optional due date, and optional priority.
- Users can retrieve a single todo item by its unique identifier.
- Users can list all their todo items.
- Users can update any editable field of an existing todo item (title, description, due date, priority, status).
- Users can delete a todo item by its identifier.
- Users can mark a todo item as completed or reopen a completed item.
- Each todo item must have a unique identifier, creation timestamp, and last-updated timestamp.
- Titles are required and must be between 1 and 200 characters.
- Descriptions are optional and limited to 2,000 characters.

## Listing, Filtering, and Sorting
- Users can filter todo items by status (e.g., open, completed).
- Users can filter todo items by priority.
- Users can filter todo items by due date range.
- Users can search todo items by a text query matching the title or description.
- Users can sort results by creation date, due date, or priority.
- List endpoints must support pagination with configurable page size and return total counts.

## API Behavior
- The API must follow REST conventions with appropriate HTTP methods and status codes.
- The API must accept and return JSON payloads.
- All responses must include a consistent error format with a machine-readable code and human-readable message.
- Invalid requests must return clear validation errors identifying offending fields.
- Requests for non-existent resources must return a not-found response.
- The API must expose a health check endpoint reporting service and database connectivity status.
- The API must expose a version or info endpoint.

## Authentication and Authorization
- All todo endpoints must require authentication.
- Each todo item must be owned by the authenticated user and only accessible to that user.
- Unauthorized or invalid credential requests must return an appropriate authentication error.
- Authentication tokens must have a defined expiration and be revocable.

## Data Persistence and Integrity
- All todo data must be persisted durably in a relational database.
- Deletions must be reflected immediately across subsequent reads.
- Concurrent updates to the same item must not result in data corruption.
- The system must support database schema migrations with versioning.
- Timestamps must be stored and returned in UTC using ISO 8601 format.

## Non-Functional Requirements
- The API must respond to typical single-item read requests in under 200 ms under normal load.
- The system must handle at least 100 concurrent requests without errors.
- All inputs must be validated and sanitized to prevent injection attacks.
- All network traffic must be served over HTTPS in production.
- The system must log all requests, errors, and significant events with correlation identifiers.
- The API must enforce reasonable rate limits per authenticated user.
- The system must provide clear, up-to-date API documentation including request/response schemas and examples.
- The system must be configurable through environment-based settings (e.g., database connection, ports, secrets) without code changes.
