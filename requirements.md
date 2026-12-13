# Bookshelf Enhancement Requirements
## Based on Chaptarr Feature Analysis

**Version**: 1.0
**Date**: 2025-11-11
**Source**: Chaptarr v0.9.86.0 Decompilation Analysis

---

## Overview

This document outlines requirements for integrating Chaptarr's enhanced features into the Bookshelf project. Requirements are organized by feature area with clear boundaries, priorities, and implementation guidance.

**Priority Levels**:
- **P0** (Critical): Core functionality, breaking changes, foundational infrastructure
- **P1** (High): Major features that significantly improve user experience
- **P2** (Medium): Quality of life improvements, enhanced metadata
- **P3** (Low): Nice-to-have features, optimizations

---

## R1: Database Schema Multi-Provider Support
**Priority**: P0 (Critical - Foundation for all metadata improvements)

### Description
Extend database schema to store provider IDs from multiple metadata sources (Hardcover, OpenLibrary, GoogleBooks, Audible). This enables cross-referencing, deduplication, and flexible provider switching.

### Current State
- Single provider ID storage (GoodreadsId only)
- No cross-provider matching capability
- Limited fallback options

### Target State
- Multiple provider IDs per entity (Author, Book, Edition, Series)
- Indexed columns for fast lookups
- Nullable columns to allow gradual migration

### Database Changes Required

#### Authors Table
```sql
ALTER TABLE Authors ADD COLUMN HardcoverAuthorId TEXT;
ALTER TABLE Authors ADD COLUMN OpenLibraryAuthorId TEXT;
ALTER TABLE Authors ADD COLUMN GoogleBooksAuthorId TEXT;

CREATE INDEX IX_Authors_HardcoverAuthorId ON Authors(HardcoverAuthorId);
CREATE INDEX IX_Authors_OpenLibraryAuthorId ON Authors(OpenLibraryAuthorId);
```

#### Books Table
```sql
ALTER TABLE Books ADD COLUMN HardcoverBookId TEXT;
ALTER TABLE Books ADD COLUMN OpenLibraryWorkId TEXT;
ALTER TABLE Books ADD COLUMN GoogleBooksId TEXT;

CREATE INDEX IX_Books_HardcoverBookId ON Books(HardcoverBookId);
CREATE INDEX IX_Books_OpenLibraryWorkId ON Books(OpenLibraryWorkId);
```

#### Editions Table
```sql
ALTER TABLE Editions ADD COLUMN HardcoverEditionId TEXT;
ALTER TABLE Editions ADD COLUMN OpenLibraryEditionId TEXT;
ALTER TABLE Editions ADD COLUMN GoogleBooksEditionId TEXT;
ALTER TABLE Editions ADD COLUMN AudibleASIN TEXT;

CREATE INDEX IX_Editions_HardcoverEditionId ON Editions(HardcoverEditionId);
CREATE INDEX IX_Editions_OpenLibraryEditionId ON Editions(OpenLibraryEditionId);
CREATE INDEX IX_Editions_AudibleASIN ON Editions(AudibleASIN) WHERE AudibleASIN IS NOT NULL;
```

#### Series Table
```sql
ALTER TABLE Series ADD COLUMN HardcoverSeriesId TEXT;
ALTER TABLE Series ADD COLUMN OpenLibrarySeriesId TEXT;

CREATE INDEX IX_Series_HardcoverSeriesId ON Series(HardcoverSeriesId);
```

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Datastore.Migration/chaptarr_complete_schema.cs:200-450` (table definitions)
- Model classes in `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Books/`

### Acceptance Criteria
- [ ] Migration script creates all new columns
- [ ] Indexes created for performance
- [ ] Model classes updated with new properties
- [ ] Existing data preserved during migration
- [ ] Unit tests for model serialization
- [ ] Database compatibility (SQLite + PostgreSQL)

### Dependencies
None (foundational requirement)

### Estimated Complexity
**Medium** - Database migration with multiple tables, needs careful testing

---

## R2: Configuration System for Multi-Provider Support
**Priority**: P0 (Critical - Required for provider features)

### Description
Extend configuration system to support multiple metadata providers with enable/disable flags and API credentials.

### Configuration Properties Required

```csharp
// IConfigService additions
string MetadataSource { get; set; }           // "auto", "hardcover", "goodreads", etc.
string MetadataServerUrl { get; set; }        // BookInfo V5 proxy URL

// Hardcover
bool HardcoverEnabled { get; set; }
string HardcoverApiToken { get; set; }
string HardcoverUsername { get; set; }

// OpenLibrary
bool OpenLibraryEnabled { get; set; }

// GoogleBooks
bool GoogleBooksEnabled { get; set; }
string GoogleBooksApiKey { get; set; }

// Audible/Audiobook
bool AudibleEnabled { get; set; }
bool AudnexusEnabled { get; set; }
```

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Configuration/IConfigService.cs:87-95`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Configuration/ConfigService.cs`

### Acceptance Criteria
- [ ] Configuration properties added to IConfigService
- [ ] Database Config table supports new keys
- [ ] Settings UI updated to show provider options
- [ ] API endpoints for configuration CRUD
- [ ] Validation for API tokens/credentials
- [ ] Migration for default values

### Dependencies
- R1 (Database Schema)

### Estimated Complexity
**Low** - Standard configuration pattern

---

## R3: Hardcover Direct GraphQL API Integration
**Priority**: P1 (High - Major improvement over proxy)

### Description
Implement direct integration with Hardcover's GraphQL API for high-quality metadata without dependency on third-party proxies.

### Components

#### 3.1: Hardcover GraphQL Client
**File**: `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverSearchClient.cs`

**Features**:
- GraphQL query builder
- Bearer token authentication
- Batched search (Authors + Books + Series in single request)
- Retry logic with exponential backoff
- Rate limit handling (HTTP 429 + Retry-After header)
- 8-second timeout per request
- 2 retry attempts max

**GraphQL Query**:
```graphql
query BatchedSearch($q: String!, $limit: Int!, $page: Int!) {
    authors: search(query: $q, query_type: "Author", per_page: $limit, page: $page) {
        results { hits { document { ... } } }
    }
    books: search(query: $q, query_type: "Book", per_page: $limit, page: $page) {
        results { hits { document { ... } } }
    }
    series: search(query: $q, query_type: "Series", per_page: $limit, page: $page) {
        results { hits { document { ... } } }
    }
}
```

**Endpoint**: `https://api.hardcover.app/v1/graphql`

#### 3.2: Hardcover Resource Models
**Directory**: `src/NzbDrone.Core/MetadataSource/Hardcover/Resources/`

Classes needed:
- `HardcoverAuthorResult.cs` - Author search result
- `HardcoverBookResult.cs` - Book search result
- `HardcoverSeriesResult.cs` - Series search result
- `HardcoverException.cs` - Custom exception type

#### 3.3: Domain Conversion
**File**: Update `BookInfoProxy.cs`

Methods needed:
- `ConvertHardcoverAuthor()` - Map Hardcover author to domain Author
- `ConvertHardcoverBook()` - Map Hardcover book to domain Book
- `ConvertHardcoverSeries()` - Map Hardcover series to domain Series
- `MapHardcoverResultsToDomain()` - Batch conversion

### Search Priority Flow
1. Check if `HardcoverEnabled` && token configured
2. Try Hardcover API first
3. On success: return results
4. On failure/no results: fall back to V5 proxy
5. On 401 (auth error): disable Hardcover, fall back to V5

### Error Handling

**Retry Conditions**:
- HTTP 429 (Rate Limit) → Wait for Retry-After + retry
- HTTP 5xx (Server Error) → 500ms backoff + retry
- Timeout → 500ms backoff + retry
- Network errors → 500ms backoff + retry

**No Retry**:
- HTTP 401 (Unauthorized) → Immediate fallback to V5
- HTTP 400 (Bad Request) → Log error, return empty
- GraphQL errors → Parse error, fall back if auth issue

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Hardcover/HardcoverSearchClient.cs` (Main implementation)
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Hardcover/Hardcover*Result.cs` (Models)
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.BookInfo/BookInfoProxy.cs:1325-1350` (Integration)
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.BookInfo/BookInfoProxy.cs:2793-2900` (Conversion)

### Acceptance Criteria
- [ ] HardcoverSearchClient implements IHardcoverSearchClient
- [ ] GraphQL query execution with proper auth
- [ ] Retry logic with exponential backoff
- [ ] Rate limit detection and handling
- [ ] Author/Book/Series result parsing
- [ ] Domain model conversion
- [ ] Integration with BookInfoProxy search flow
- [ ] Unit tests for client (mocked HTTP)
- [ ] Integration tests with real API
- [ ] Error handling for all failure modes
- [ ] Logging at appropriate levels

### Dependencies
- R1 (Database Schema - HardcoverAuthorId, etc.)
- R2 (Configuration - HardcoverEnabled, HardcoverApiToken)

### Estimated Complexity
**High** - GraphQL client, retry logic, domain mapping

---

## R4: Metadata Provider Health Tracking
**Priority**: P1 (High - Improves reliability)

### Description
Implement health tracking system to monitor metadata provider availability, success rates, and automatically rotate to healthy providers.

### Components

#### 4.1: Health Service
**File**: `src/NzbDrone.Core/MetadataSource/MetadataSourceHealthService.cs`

**Features**:
- Track success/failure per provider
- Rate limit detection
- Health status: Healthy, Degraded, Unhealthy
- Automatic recovery after cooldown period
- Thread-safe operation

**Health States**:
- **Healthy**: Success rate > 80%, no rate limits
- **Degraded**: Success rate 50-80% OR recently rate limited
- **Unhealthy**: Success rate < 50%, consecutive failures > 5

#### 4.2: Status Model
**File**: `src/NzbDrone.Core/MetadataSource/MetadataSourceStatus.cs`

```csharp
public class MetadataSourceStatus
{
    public string ProviderName { get; set; }
    public DateTime LastSuccess { get; set; }
    public DateTime? LastFailure { get; set; }
    public int ConsecutiveFailures { get; set; }
    public bool IsRateLimited { get; set; }
    public DateTime? RateLimitedUntil { get; set; }
    public double SuccessRate { get; set; }
}
```

#### 4.3: Health Check Integration
**File**: `src/NzbDrone.Core/HealthCheck/Checks/MetadataProviderHealthCheck.cs`

Display health warnings in UI when providers are degraded/unhealthy.

### Provider Names
- "Hardcover"
- "Goodreads" (V5 proxy)
- "Open Library"
- "Google Books"
- "Audnexus"

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/MetadataSourceHealthService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/MetadataSourceStatus.cs`

### Acceptance Criteria
- [ ] Health service tracks all providers
- [ ] ReportSuccess/ReportFailure/ReportRateLimited methods
- [ ] IsSourceHealthy() returns current status
- [ ] Automatic recovery after cooldown
- [ ] Thread-safe implementation
- [ ] Health check UI integration
- [ ] Unit tests for state transitions
- [ ] Integration tests with fallback service

### Dependencies
- R2 (Configuration)

### Estimated Complexity
**Medium** - State management, thread safety

---

## R5: Enhanced Metadata Fallback Service
**Priority**: P1 (High - Improves search reliability)

### Description
Enhance fallback service to intelligently rotate through multiple providers based on health status and search type.

### Current Fallback Order
1. Goodreads (V5 proxy)

### New Fallback Order
1. Hardcover (if enabled & healthy)
2. Open Library
3. Goodreads (V5 proxy)
4. Google Books

### Search Type Routing

**ISBN Search**: All providers
**Title Search**: All providers
**ASIN Search**: Goodreads only
**Hardcover ID**: Direct lookup (no fallback)

### Smart Rotation
- Start with last successful provider
- Skip unhealthy providers
- Skip rate-limited providers until cooldown
- Track provider performance per search type

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/MetadataFallbackService.cs`

### Acceptance Criteria
- [ ] Fallback service supports 4+ providers
- [ ] Health-aware provider selection
- [ ] Per-search-type provider order
- [ ] Provider performance tracking
- [ ] Skip rate-limited providers
- [ ] Logging of fallback attempts
- [ ] Unit tests for all fallback scenarios
- [ ] Integration tests with mock providers

### Dependencies
- R3 (Hardcover API)
- R4 (Health Tracking)

### Estimated Complexity
**Medium** - Logic complexity, multiple providers

---

## R6: OpenLibrary Direct Integration
**Priority**: P1 (High - Quality public domain metadata)

### Description
Implement direct integration with OpenLibrary API for public domain books and comprehensive book data.

### Components

#### 6.1: OpenLibrary Service
**File**: `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibraryService.cs`

**Features**:
- Search by title and author
- Search by ISBN (primary use case)
- Work and Edition distinction
- Cover image URLs
- Author biography
- Series information

**API Endpoints**:
- Search: `https://openlibrary.org/search.json?q={query}`
- ISBN: `https://openlibrary.org/isbn/{isbn}.json`
- Work: `https://openlibrary.org/works/{id}.json`
- Author: `https://openlibrary.org/authors/{id}.json`

#### 6.2: Resource Models
**Directory**: `src/NzbDrone.Core/MetadataSource/OpenLibrary/`

Classes:
- `OpenLibrarySearchResult.cs`
- `OpenLibrarySearchDoc.cs`
- `OpenLibraryBookDetails.cs`
- `OpenLibraryDetails.cs`
- `OpenLibraryAuthor.cs`
- `IOpenLibraryService.cs`

### Cover Images
- Small: `https://covers.openlibrary.org/b/id/{cover_id}-S.jpg`
- Medium: `https://covers.openlibrary.org/b/id/{cover_id}-M.jpg`
- Large: `https://covers.openlibrary.org/b/id/{cover_id}-L.jpg`

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.OpenLibrary/OpenLibraryService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.OpenLibrary/OpenLibrary*.cs`

### Acceptance Criteria
- [ ] OpenLibraryService implements IOpenLibraryService
- [ ] Search by title/author
- [ ] Search by ISBN
- [ ] Work vs Edition handling
- [ ] Cover image URL generation
- [ ] Author metadata extraction
- [ ] Series information parsing
- [ ] Integration with BookInfoProxy
- [ ] Unit tests with mock responses
- [ ] Integration tests with real API
- [ ] Rate limiting (1 req/sec recommended)

### Dependencies
- R1 (Database - OpenLibraryWorkId, OpenLibraryEditionId)
- R2 (Configuration - OpenLibraryEnabled)
- R4 (Health Tracking)

### Estimated Complexity
**Medium** - API integration, Work/Edition complexity

---

## R7: GoogleBooks Integration
**Priority**: P2 (Medium - Additional metadata source)

### Description
Integrate GoogleBooks API for mainstream published books with ISBN lookup.

### Components

#### 7.1: GoogleBooks Service
**File**: `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleBooksService.cs`

**Features**:
- Search by title/author
- Search by ISBN
- Volume info with description
- Cover thumbnails
- Publisher information
- Page count, language

**API Endpoint**:
`https://www.googleapis.com/books/v1/volumes?q={query}&key={api_key}`

#### 7.2: Resource Models
**Directory**: `src/NzbDrone.Core/MetadataSource/GoogleBooks/`

Classes:
- `GoogleBooksService.cs`
- `GoogleBooksResponse.cs`
- `GoogleBookItem.cs`
- `GoogleVolumeInfo.cs`
- `GoogleImageLinks.cs`
- `GoogleIndustryIdentifier.cs`
- `IGoogleBooksService.cs`

### API Key
Optional but recommended (higher rate limits):
- Free: 1000 requests/day
- With key: 10,000 requests/day
- Configured in `GoogleBooksApiKey`

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.GoogleBooks/GoogleBooksService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.GoogleBooks/Google*.cs`

### Acceptance Criteria
- [ ] GoogleBooksService implements IGoogleBooksService
- [ ] Search by title/author
- [ ] ISBN search
- [ ] Volume info parsing
- [ ] Cover thumbnail extraction
- [ ] ISBN extraction from industry identifiers
- [ ] Integration with fallback service
- [ ] API key configuration (optional)
- [ ] Rate limiting
- [ ] Unit tests
- [ ] Integration tests

### Dependencies
- R1 (Database - GoogleBooksId, GoogleBooksEditionId)
- R2 (Configuration - GoogleBooksEnabled, GoogleBooksApiKey)
- R4 (Health Tracking)
- R5 (Fallback Service)

### Estimated Complexity
**Medium** - API integration, ISBN mapping

---

## R8: Narrator Management System
**Priority**: P2 (Medium - Audiobook enhancement)

### Description
Implement narrator tracking, normalization, and photo management for audiobooks.

### Components

#### 8.1: Narrator Database Tables

**NarratorMetadata Table**:
```sql
CREATE TABLE NarratorMetadata (
    Id INTEGER PRIMARY KEY,
    LocalNarratorId TEXT,
    TitleSlug TEXT,
    Name TEXT NOT NULL,
    SortName TEXT,
    NameLastFirst TEXT,
    SortNameLastFirst TEXT,
    Aliases TEXT DEFAULT '[]',
    Overview TEXT,
    Disambiguation TEXT,
    Gender TEXT,
    Hometown TEXT,
    Born DATETIME,
    Died DATETIME,
    Status TEXT,
    Images TEXT,
    Links TEXT,
    HardcoverNarratorId TEXT
);

CREATE INDEX IX_NarratorMetadata_Name ON NarratorMetadata(Name);
CREATE INDEX IX_NarratorMetadata_TitleSlug ON NarratorMetadata(TitleSlug);
```

**EditionNarrators Table** (junction):
```sql
CREATE TABLE EditionNarrators (
    Id INTEGER PRIMARY KEY,
    EditionId INTEGER NOT NULL,
    NarratorMetadataId INTEGER NOT NULL,
    FOREIGN KEY (EditionId) REFERENCES Editions(Id),
    FOREIGN KEY (NarratorMetadataId) REFERENCES NarratorMetadata(Id)
);

CREATE INDEX IX_EditionNarrators_EditionId ON EditionNarrators(EditionId);
CREATE INDEX IX_EditionNarrators_NarratorMetadataId ON EditionNarrators(NarratorMetadataId);
```

#### 8.2: Narrator Services

**NarratorSearchService**:
- Search narrators by name
- Fuzzy matching for name variations
- Deduplicate by alias matching

**NarratorNormalizationService**:
- Normalize narrator names (First Last format)
- Handle name variations (Jr., Sr., initials)
- Match against existing narrators

**NarratorPhotoService**:
- Fetch narrator photos from Audnexus
- Cache narrator images locally
- Fallback to generic avatar

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Datastore.Migration/chaptarr_complete_schema.cs:450-520` (schema)
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/NarratorSearchService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/NarratorNormalizationService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/NarratorPhotoService.cs`

### Acceptance Criteria
- [ ] Database tables created
- [ ] Model classes for Narrator entities
- [ ] NarratorSearchService implementation
- [ ] Name normalization logic
- [ ] Photo fetching and caching
- [ ] UI to display narrators per edition
- [ ] API endpoints for narrator CRUD
- [ ] Migration from edition.narrator string to relationship
- [ ] Unit tests for normalization
- [ ] Integration tests

### Dependencies
- R1 (Database Schema)
- R9 (Audnexus - narrator metadata source)

### Estimated Complexity
**High** - New tables, relationships, services

---

## R9: Audnexus Integration (Audiobook Metadata)
**Priority**: P2 (Medium - Audiobook-specific data)

### Description
Integrate Audnexus API for audiobook-specific metadata including narrators, duration, and ASIN mapping.

### Components

#### 9.1: Audnexus Proxy
**File**: `src/NzbDrone.Core/MetadataSource/Audnexus/AudnexusProxy.cs`

**Features**:
- Search audiobooks by ASIN
- Get narrator information
- Duration in minutes
- Series information
- Cover images (Audible quality)

**API Endpoints**:
- Book: `https://api.audnex.us/books/{asin}`
- Author: `https://api.audnex.us/authors/{asin}`
- Chapters: `https://api.audnex.us/books/{asin}/chapters`

#### 9.2: Resource Models
**Directory**: `src/NzbDrone.Core/MetadataSource/Audnexus/Resources/`

Classes:
- `AudnexusProxy.cs`
- `IAudnexusProxy.cs`
- `AudnexusException.cs`
- Resource models for API responses

#### 9.3: ASIN Matching
**File**: `src/NzbDrone.Core/IndexerSearch/AudibleMatchingService.cs`

Features:
- Match by duration (tolerance: ±5 minutes)
- Match by narrator name
- Match by title similarity
- ASIN extraction from search results

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Audnexus/AudnexusProxy.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.IndexerSearch/AudibleMatchingService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.IndexerSearch/AudibleMatch*.cs`

### Acceptance Criteria
- [ ] AudnexusProxy implements IAudnexusProxy
- [ ] ASIN lookup functionality
- [ ] Narrator extraction
- [ ] Duration parsing
- [ ] Cover image URLs
- [ ] Series information
- [ ] Integration with search results
- [ ] ASIN matching service
- [ ] Duration-based matching
- [ ] Narrator-based matching
- [ ] Unit tests
- [ ] Integration tests

### Dependencies
- R1 (Database - AudibleASIN column)
- R2 (Configuration - AudnexusEnabled)
- R4 (Health Tracking)
- R8 (Narrator Management)

### Estimated Complexity
**Medium** - API integration, matching logic

---

## R10: Duration-Based Audiobook Matching
**Priority**: P2 (Medium - Improves audiobook identification)

### Description
Implement duration-based matching for audiobook editions to improve identification accuracy.

### Components

#### 10.1: Duration Storage
**Database Change**:
```sql
ALTER TABLE Editions ADD COLUMN DurationMinutes INTEGER;
CREATE INDEX IX_Editions_DurationMinutes ON Editions(DurationMinutes);
```

#### 10.2: Matching Service
**File**: `src/NzbDrone.Core/IndexerSearch/AudibleMatchingService.cs`

**Matching Logic**:
```
Duration Tolerance: ±5 minutes for matches > 60 min
Duration Tolerance: ±2 minutes for matches < 60 min
```

**Match Confidence**:
- Exact duration + narrator: 100%
- Duration match ±2 min + narrator: 95%
- Duration match ±5 min + title: 85%
- Duration match only: 70%

#### 10.3: Search Criteria
**File**: `src/NzbDrone.Core.DecisionEngine.SearchCriteria/AudibleDurationMatchCriterion.cs`

Apply duration filter to search results before download decision.

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.IndexerSearch/AudibleMatchingService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.DecisionEngine.SearchCriteria/AudibleDurationMatchCriterion.cs`

### Acceptance Criteria
- [ ] DurationMinutes column added
- [ ] Duration extracted from metadata
- [ ] Matching service with tolerance logic
- [ ] Confidence scoring
- [ ] Integration with search decision engine
- [ ] UI displays duration for editions
- [ ] Unit tests for matching scenarios
- [ ] Integration tests

### Dependencies
- R1 (Database Schema)
- R9 (Audnexus - duration source)

### Estimated Complexity
**Low** - Simple matching logic

---

## R11: Import List Enhancements
**Priority**: P3 (Low - Nice to have)

### Description
Support importing book lists from additional sources including Chaptarr instances and enhanced Goodreads list imports.

### Components

#### 11.1: Chaptarr Import List
**File**: `src/NzbDrone.Core/ImportLists/Chaptarr/ChaptarrImport.cs`

Import from another Chaptarr/Readarr instance via API.

#### 11.2: Enhanced Goodreads Lists
**Directory**: `src/NzbDrone.Core/ImportLists/Goodreads/`

Improved Goodreads list parsing with better error handling.

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.ImportLists/Chaptarr/`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.ImportLists/Goodreads/`

### Acceptance Criteria
- [ ] Chaptarr import list provider
- [ ] API connection to remote instance
- [ ] List synchronization
- [ ] Goodreads list improvements
- [ ] Error handling for rate limits
- [ ] UI for import list configuration
- [ ] Unit tests
- [ ] Integration tests

### Dependencies
None (standalone feature)

### Estimated Complexity
**Low** - Standard import list pattern

---

## R12: Enhanced ISBN Validation and Lookup
**Priority**: P3 (Low - Data quality improvement)

### Description
Implement robust ISBN-10 and ISBN-13 validation, conversion, and search optimization.

### Components

#### 12.1: ISBN Utilities
**File**: `src/NzbDrone.Core/Books/IsbnUtilities.cs`

Functions:
- `ValidateIsbn10()` - Checksum validation
- `ValidateIsbn13()` - Checksum validation
- `ConvertIsbn10To13()` - 979/978 prefix handling
- `ConvertIsbn13To10()` - Strip prefix, recalculate checksum
- `NormalizeIsbn()` - Remove hyphens/spaces
- `GetIsbnChars()` - Extract digits and X

#### 12.2: Search Optimization
When searching by ISBN:
1. Normalize input
2. Validate checksum
3. Generate both ISBN-10 and ISBN-13 variants
4. Search all providers with both variants
5. Deduplicate results

### Chaptarr Reference Files
- Search strings output for ISBN validation methods

### Acceptance Criteria
- [ ] ISBN-10 validation with checksum
- [ ] ISBN-13 validation with checksum
- [ ] Bidirectional conversion
- [ ] Normalization (remove formatting)
- [ ] Search with both variants
- [ ] Unit tests for validation
- [ ] Unit tests for conversion
- [ ] Edge cases (X checksum, invalid formats)

### Dependencies
None (utility functions)

### Estimated Complexity
**Low** - Utility functions with standard algorithms

---

## R13: Provider URL Tracking
**Priority**: P3 (Low - Nice to have)

### Description
Store and display provider-specific URLs for authors, books, and series to allow users to view source data.

### Database Changes
```sql
ALTER TABLE Authors ADD COLUMN ProviderUrls TEXT DEFAULT '{}';
ALTER TABLE Books ADD COLUMN ProviderUrls TEXT DEFAULT '{}';
ALTER TABLE Series ADD COLUMN ProviderUrls TEXT DEFAULT '{}';
```

### URL Format (JSON)
```json
{
  "hardcover": "https://hardcover.app/authors/tolkien-j-r-r",
  "goodreads": "https://www.goodreads.com/author/show/656983",
  "openlibrary": "https://openlibrary.org/authors/OL26320A"
}
```

### UI Integration
- Display provider icons with links
- Open in new tab
- Show on author/book detail pages

### Chaptarr Reference Files
- Conversion methods in `BookInfoProxy.cs` that set ProviderUrls

### Acceptance Criteria
- [ ] ProviderUrls column added to tables
- [ ] JSON serialization/deserialization
- [ ] URL generation for each provider
- [ ] UI links on detail pages
- [ ] Icons for each provider
- [ ] Unit tests for URL generation

### Dependencies
- R1 (Database Schema - provider IDs)
- R3, R6, R7 (Provider implementations)

### Estimated Complexity
**Low** - Simple data storage and display

---

## R14: Full-Text Search Optimization
**Priority**: P3 (Low - Performance optimization)

### Description
Implement FTS (Full-Text Search) tables for faster title and author searches.

### Database Tables

**FTS Tables** (SQLite):
```sql
CREATE VIRTUAL TABLE Authors_FTS USING fts5(
    Name,
    Aliases,
    content='Authors',
    content_rowid='Id'
);

CREATE VIRTUAL TABLE Books_FTS USING fts5(
    Title,
    CleanTitle,
    content='Books',
    content_rowid='Id'
);
```

**PostgreSQL**: Use `tsvector` and GIN indexes.

### Chaptarr Reference Files
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Datastore.Migration/chaptarr_complete_schema.cs` (FTS creation)

### Acceptance Criteria
- [ ] FTS tables created
- [ ] Triggers to keep FTS in sync
- [ ] Search queries use FTS
- [ ] Performance benchmarks show improvement
- [ ] PostgreSQL tsvector alternative
- [ ] Migration script
- [ ] Unit tests

### Dependencies
None (optimization)

### Estimated Complexity
**Medium** - Database-specific implementations

---

## Summary Matrix

| ID | Requirement | Priority | Complexity | Dependencies | Estimated Days |
|----|-------------|----------|------------|--------------|----------------|
| R1 | Database Multi-Provider Schema | P0 | Medium | None | 3 |
| R2 | Configuration System | P0 | Low | R1 | 2 |
| R3 | Hardcover Direct API | P1 | High | R1, R2 | 5 |
| R4 | Health Tracking | P1 | Medium | R2 | 3 |
| R5 | Enhanced Fallback | P1 | Medium | R3, R4 | 3 |
| R6 | OpenLibrary Integration | P1 | Medium | R1, R2, R4 | 4 |
| R7 | GoogleBooks Integration | P2 | Medium | R1, R2, R4, R5 | 3 |
| R8 | Narrator Management | P2 | High | R1, R9 | 5 |
| R9 | Audnexus Integration | P2 | Medium | R1, R2, R4, R8 | 4 |
| R10 | Duration Matching | P2 | Low | R1, R9 | 2 |
| R11 | Import List Enhancements | P3 | Low | None | 2 |
| R12 | ISBN Validation | P3 | Low | None | 1 |
| R13 | Provider URL Tracking | P3 | Low | R1, R3, R6, R7 | 1 |
| R14 | Full-Text Search | P3 | Medium | None | 3 |

**Total Estimated: ~41 days** (single developer, includes testing)

---

## Implementation Phases

### Phase 1: Foundation (P0) - ~5 days
- R1: Database Schema
- R2: Configuration System

### Phase 2: Core Metadata (P1) - ~15 days
- R3: Hardcover API
- R4: Health Tracking
- R5: Enhanced Fallback
- R6: OpenLibrary

### Phase 3: Extended Metadata (P2) - ~14 days
- R7: GoogleBooks
- R9: Audnexus
- R8: Narrator Management
- R10: Duration Matching

### Phase 4: Polish (P3) - ~7 days
- R11: Import Lists
- R12: ISBN Validation
- R13: Provider URLs
- R14: FTS Optimization

---

## Testing Strategy

### Unit Tests
- All services with mocked dependencies
- Model serialization/deserialization
- Validation logic (ISBN, checksums)
- Health state transitions
- Retry logic

### Integration Tests
- Real API calls (with rate limiting)
- Database migrations
- Provider fallback scenarios
- End-to-end search flows

### Performance Tests
- FTS vs non-FTS search comparison
- Concurrent API requests
- Large dataset imports

### Manual Tests
- UI workflows
- Configuration changes
- Error handling UX
- Provider switching

---

## Risks and Mitigation

### Risk: API Rate Limiting
**Mitigation**: Health tracking, exponential backoff, respect Retry-After headers

### Risk: API Changes
**Mitigation**: Version-specific adapters, fallback to other providers

### Risk: Data Migration Issues
**Mitigation**: Reversible migrations, backup before upgrade, gradual rollout

### Risk: Performance Degradation
**Mitigation**: Indexes on all foreign keys, FTS for search, connection pooling

### Risk: Authentication Failures
**Mitigation**: Token validation UI, clear error messages, auto-fallback

---

## Success Metrics

- [ ] 90%+ search success rate across all providers
- [ ] < 3 second average search response time
- [ ] 95%+ uptime for metadata services
- [ ] Zero data loss during migrations
- [ ] 100% backward compatibility with existing data
- [ ] < 5% increase in database size
- [ ] User satisfaction: 4.5+ stars on feature feedback

---

**Document End**
