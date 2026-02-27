# Grimoire – Personal Wiki App (Android)

Grimoire is a personal wiki-style Android application that allows users to create, edit, organize, and manage pages of notes locally on their device.

The app uses Android Room for structured local persistence and follows a clean DAO-based architecture.

---

## Overview

Grimoire is designed as a lightweight personal knowledge manager where users can:

- Create pages with titles and content
- Edit and update existing pages
- Delete pages
- Assign tags to pages
- Retrieve pages by title or ID
- Persist data locally using SQLite (via Room)

All data is stored locally — no cloud sync, no external backend.

---

## Architecture

The backend uses:

- **Room Database**
- **DAO pattern**
- **Entity modeling**
- **TypeConverters for complex data types**
- **Database migrations**

### Database Structure

**Entity:** `Page`
- `id` (auto-generated primary key)
- `title` (String)
- `content` (String)
- `tags` (List<String>, stored via TypeConverter)

---

## Core Components

### `AppDatabase`
- Singleton Room database instance
- Thread-safe initialization
- Handles schema migrations

Migration implemented:
- Version 1 → 2
- Adds `tags` column to `pages` table

---

### `Page` Entity

Represents a wiki page with:
- Title
- Content
- Dynamic tag list
- Utility methods for updating and retrieving data

Includes:
- Multiple constructors
- Getter/setter methods
- Tag management helpers
- Content size calculation

---

### `PageDao`

Provides database access methods:

- `insert(Page)`
- `update(Page)`
- `delete(Page)`
- `getAllPages()`
- `getPageById(int)`
- `getPageByTitle(String)`
- `insertAll(List<Page>)`
- `updateAll(List<Page>)`
- `clearAllPages()`

Implements both single-object and bulk operations.

---

### `Converters`

Handles persistence of `List<String>` tags by:

- Converting List → Comma-separated String (for storage)
- Converting String → List (for retrieval)

---

## Data Flow

1. UI creates or modifies a `Page`
2. DAO performs CRUD operation
3. Room persists changes to SQLite
4. Tags are automatically converted via TypeConverters

---

## Technical Highlights

- Room ORM with custom TypeConverters
- Schema migration handling
- Singleton database pattern
- DAO abstraction for clean data access
- Local-first architecture
- Structured entity modeling

---

## Future Improvements

- Full-text search
- Tag-based filtering
- Export / import functionality
- Markdown rendering
- Cloud synchronization
- Encryption for private notes

---

## Tech Stack

- Java
- Android SDK
- Room Persistence Library
- SQLite

---

## Purpose

This project demonstrates:

- Android local data persistence
- Clean backend architecture
- Migration-safe schema evolution
- Practical use of Room annotations
- Managing relational data in a mobile environment
