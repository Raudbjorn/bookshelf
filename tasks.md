# Bookshelf Enhancement Tasks
## Actionable Implementation Tasks from Requirements

**Version**: 1.0
**Date**: 2025-11-11
**Source**: requirements.md v1.0

---

## Task Organization

Tasks are organized by phase and numbered for tracking. Each task references its parent requirement and includes:
- Clear acceptance criteria
- File locations
- Chaptarr reference files
- Estimated effort (Small: <4h, Medium: 4-8h, Large: 8-16h, XL: 16h+)
- Dependencies

**Status Tracking**:
- `[ ]` Not Started
- `[~]` In Progress
- `[X]` Complete
- `[!]` Blocked

---

## PHASE 1: FOUNDATION (P0)

### T1.1: Database Migration - Multi-Provider IDs for Authors
**Requirement**: R1 (Database Schema Multi-Provider Support)
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Add provider ID columns to Authors table for Hardcover, OpenLibrary, GoogleBooks.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Datastore/Migration/AddMultiProviderIdsToAuthors.cs`
- `src/NzbDrone.Core/Books/Author.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Datastore.Migration/chaptarr_complete_schema.cs:Lines for Authors table`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Books/Author.cs`

**Implementation Steps**:
1. Create FluentMigrator migration class
2. Add columns:
   - `HardcoverAuthorId TEXT NULLABLE`
   - `OpenLibraryAuthorId TEXT NULLABLE`
   - `GoogleBooksAuthorId TEXT NULLABLE`
3. Create indexes:
   ```sql
   CREATE INDEX IX_Authors_HardcoverAuthorId ON Authors(HardcoverAuthorId);
   CREATE INDEX IX_Authors_OpenLibraryAuthorId ON Authors(OpenLibraryAuthorId);
   ```
4. Update Author model class with properties
5. Update JSON serialization attributes
6. Test migration on SQLite
7. Test migration on PostgreSQL
8. Write rollback migration

**Acceptance Criteria**:
- [ ] Migration runs without errors on fresh database
- [ ] Migration runs without errors on existing database
- [ ] Existing data preserved (no data loss)
- [ ] Indexes created successfully
- [ ] Model properties accessible in code
- [ ] JSON serialization works correctly
- [ ] Rollback migration works

**Dependencies**: None

---

### T1.2: Database Migration - Multi-Provider IDs for Books
**Requirement**: R1
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Add provider ID columns to Books table.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Datastore/Migration/AddMultiProviderIdsToBooks.cs`
- `src/NzbDrone.Core/Books/Book.cs`

**Implementation Steps**:
1. Create migration class
2. Add columns:
   - `HardcoverBookId TEXT NULLABLE`
   - `OpenLibraryWorkId TEXT NULLABLE`
   - `GoogleBooksId TEXT NULLABLE`
3. Create indexes on new columns
4. Update Book model
5. Test migrations
6. Write rollback

**Acceptance Criteria**:
- [ ] All migration requirements from T1.1
- [ ] Book model updated
- [ ] Existing GoodreadsBookId preserved

**Dependencies**: None (can run parallel with T1.1)

---

### T1.3: Database Migration - Multi-Provider IDs for Editions
**Requirement**: R1
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Add provider ID columns to Editions table including AudibleASIN.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Datastore/Migration/AddMultiProviderIdsToEditions.cs`
- `src/NzbDrone.Core/Books/Edition.cs`

**Implementation Steps**:
1. Create migration
2. Add columns:
   - `HardcoverEditionId TEXT NULLABLE`
   - `OpenLibraryEditionId TEXT NULLABLE`
   - `GoogleBooksEditionId TEXT NULLABLE`
   - `AudibleASIN TEXT NULLABLE`
3. Create partial index for AudibleASIN (WHERE NOT NULL)
4. Update Edition model
5. Test migrations

**Acceptance Criteria**:
- [ ] AudibleASIN column with partial index
- [ ] All provider ID columns indexed
- [ ] Edition model updated

**Dependencies**: None (parallel with T1.1, T1.2)

---

### T1.4: Database Migration - Multi-Provider IDs for Series
**Requirement**: R1
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Add provider ID columns to Series table.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Datastore/Migration/AddMultiProviderIdsToSeries.cs`
- `src/NzbDrone.Core/Books/Series.cs`

**Implementation Steps**:
1. Create migration
2. Add columns:
   - `HardcoverSeriesId TEXT NULLABLE`
   - `OpenLibrarySeriesId TEXT NULLABLE`
3. Create indexes
4. Update Series model

**Acceptance Criteria**:
- [ ] Series table updated
- [ ] Indexes created
- [ ] Model updated

**Dependencies**: None (parallel with T1.1-T1.3)

---

### T1.5: Configuration - Add Provider Settings to IConfigService
**Requirement**: R2 (Configuration System)
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Extend IConfigService interface with provider configuration properties.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Configuration/IConfigService.cs`
- `src/NzbDrone.Core/Configuration/ConfigService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Configuration/IConfigService.cs:87-95`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Configuration/ConfigService.cs`

**Implementation Steps**:
1. Add interface properties:
   ```csharp
   string MetadataSource { get; set; }
   string MetadataServerUrl { get; set; }
   bool HardcoverEnabled { get; set; }
   string HardcoverApiToken { get; set; }
   string HardcoverUsername { get; set; }
   bool OpenLibraryEnabled { get; set; }
   bool GoogleBooksEnabled { get; set; }
   string GoogleBooksApiKey { get; set; }
   bool AudnexusEnabled { get; set; }
   ```
2. Implement in ConfigService
3. Add default values
4. Add property change notifications

**Acceptance Criteria**:
- [ ] Interface properties defined
- [ ] ConfigService implementation
- [ ] Default values set
- [ ] Property getters/setters work
- [ ] Values persist to Config table

**Dependencies**: None

---

### T1.6: Configuration - UI Settings Page for Providers
**Requirement**: R2
**Effort**: Medium (5h)
**Status**: [ ]

**Description**: Add UI section in Settings for metadata provider configuration.

**Files to Create/Modify**:
- `src/NzbDrone.Api/Config/MetadataProviderConfigModule.cs`
- `frontend/src/Settings/MetadataProvider/MetadataProviderSettings.js`
- `frontend/src/Settings/MetadataProvider/MetadataProviderSettingsConnector.js`

**Implementation Steps**:
1. Create API module for provider config
2. Add GET/PUT endpoints
3. Create React settings component
4. Add form fields:
   - Metadata Source dropdown (auto/hardcover/goodreads)
   - Hardcover section: Enable checkbox, API Token input, Username input
   - OpenLibrary: Enable checkbox
   - GoogleBooks: Enable checkbox, API Key input (optional)
5. Add field validation
6. Add test connection buttons
7. Wire up to Redux/state management

**Acceptance Criteria**:
- [ ] API endpoints return provider config
- [ ] UI renders settings form
- [ ] Form validation works
- [ ] Save button persists changes
- [ ] Test connection validates API tokens
- [ ] Help text explains each setting

**Dependencies**: T1.5 (Configuration properties)

---

### T1.7: Configuration - Migration for Default Provider Settings
**Requirement**: R2
**Effort**: Small (2h)
**Status**: [ ]

**Description**: Create migration to insert default configuration values for new provider settings.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Datastore/Migration/AddDefaultProviderConfig.cs`

**Implementation Steps**:
1. Create migration
2. Insert default config rows:
   ```sql
   INSERT OR IGNORE INTO Config (Key, Value) VALUES ('metadatasource', 'auto');
   INSERT OR IGNORE INTO Config (Key, Value) VALUES ('hardcoverenabled', 'False');
   INSERT OR IGNORE INTO Config (Key, Value) VALUES ('openlibraryen abled', 'True');
   INSERT OR IGNORE INTO Config (Key, Value) VALUES ('googlebooksenabled', 'False');
   ```
3. Test migration

**Acceptance Criteria**:
- [ ] Default values inserted
- [ ] Existing config not overwritten
- [ ] Migration idempotent

**Dependencies**: T1.5 (Config properties defined)

---

## PHASE 2: CORE METADATA PROVIDERS (P1)

### T2.1: Hardcover - Create Resource Models
**Requirement**: R3 (Hardcover Direct API)
**Effort**: Medium (4h)
**Status**: [ ]

**Description**: Create C# models for Hardcover GraphQL API responses.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverAuthorResult.cs`
- `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverBookResult.cs`
- `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverSeriesResult.cs`
- `src/NzbDrone.Core/MetadataSource/Hardcover/IHardcoverSearchClient.cs`
- `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverException.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Hardcover/Hardcover*.cs`

**Implementation Steps**:
1. Create HardcoverAuthorResult with properties:
   - Id, Name, AlternateNames, Bio, BooksCount, Slug, BornDate, DeathDate, ImageUrl
2. Create HardcoverBookResult:
   - Id, Title, Subtitle, Description, AuthorNames, AuthorIds, SeriesNames, Isbns, Rating, Pages, ReleaseDate, ImageUrl
3. Create HardcoverSeriesResult:
   - Id, Name, Slug, Description, BooksCount, PrimaryBooksCount, ReadersCount, AuthorName
4. Add JSON attributes for deserialization
5. Create IHardcoverSearchClient interface
6. Create HardcoverException class

**Acceptance Criteria**:
- [ ] Models compile successfully
- [ ] JSON deserialization works (unit test)
- [ ] Interface defines Search method
- [ ] Exception inherits from NzbDroneException

**Dependencies**: None

---

### T2.2: Hardcover - Implement GraphQL Search Client
**Requirement**: R3
**Effort**: Large (12h)
**Status**: [ ]

**Description**: Implement Hardcover API client with GraphQL queries, auth, and retry logic.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverSearchClient.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Hardcover/HardcoverSearchClient.cs`

**Implementation Steps**:
1. Implement IHardcoverSearchClient
2. Inject IHttpClient and IConfigService
3. Create GraphQL query constant (batched search for authors, books, series)
4. Implement Search(string searchTerm) method:
   - Check HardcoverEnabled and token configured
   - Build GraphQL request with variables
   - Set Authorization header: `Bearer {token}`
   - Execute with ExecuteWithRetry()
   - Parse response JSON
   - Return List<object> with mixed types
5. Implement ExecuteWithRetry():
   - Max 2 attempts
   - Handle HTTP 429 (rate limit):
     - Parse Retry-After header
     - If <= 10 seconds and first attempt: wait and retry
     - Otherwise: return null (fallback)
   - Handle HTTP 5xx:
     - 500ms backoff on first attempt
     - Retry once
   - Handle HTTP 401:
     - Log warning, return null (fallback)
   - Handle timeouts:
     - 500-1000ms backoff, retry
   - 8-second timeout per request
6. Implement ParseSearchResponse():
   - Handle GraphQL errors
   - Check for UNAUTHENTICATED code
   - Parse data.authors.results.hits[].document
   - Parse data.books.results.hits[].document
   - Parse data.series.results.hits[].document
   - Return parsed objects
7. Implement parsing methods:
   - ParseAuthor(JsonElement)
   - ParseBook(JsonElement)
   - ParseSeries(JsonElement)
   - GetStringValue(), GetIntValue(), etc. helpers
8. Add extensive logging

**Acceptance Criteria**:
- [ ] Search method authenticates with Bearer token
- [ ] GraphQL query executes successfully
- [ ] Response parsing handles all three types
- [ ] Retry logic respects Retry-After
- [ ] Timeout after 8 seconds
- [ ] HTTP 401 returns null (fallback)
- [ ] HTTP 429 with Retry-After works
- [ ] Unit tests with mocked HTTP client
- [ ] Integration test with real API (manual)

**Dependencies**: T2.1 (Models), T1.5 (Config)

---

### T2.3: Hardcover - Domain Conversion Methods
**Requirement**: R3
**Effort**: Large (10h)
**Status**: [ ]

**Description**: Implement conversion from Hardcover results to Bookshelf domain models.

**Files to Modify**:
- `src/NzbDrone.Core/MetadataSource/BookInfo/BookInfoProxy.cs` (or equivalent)
- Or create: `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverConverter.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.BookInfo/BookInfoProxy.cs:2793-2900` (conversion methods)

**Implementation Steps**:
1. Create ConvertHardcoverAuthor(HardcoverAuthorResult):
   - Map Name, Bio (→ Overview), Slug (→ TitleSlug)
   - Set HardcoverAuthorId = result.Id
   - Map BornDate, DeathDate (parse dates)
   - Map ImageUrl to MediaCover list
   - Set ProviderUrls: `{"hardcover": "https://hardcover.app/authors/{slug}"}`
   - Calculate CleanName, SortName, etc.
2. Create ConvertHardcoverBook(HardcoverBookResult):
   - Map Title, Subtitle, Description (→ Overview)
   - Set HardcoverBookId = result.Id
   - Map Rating (float → Ratings.Value decimal)
   - Map ReleaseDate (parse date)
   - Map ImageUrl to MediaCover
   - Extract AuthorNames[0] and AuthorIds[0]
   - Create Author stub if AuthorId present
   - Map Isbns to Edition
   - Set Pages
3. Create ConvertHardcoverSeries(HardcoverSeriesResult):
   - Map Name, Description
   - Set HardcoverSeriesId = result.Id
   - Map BooksCount → WorkCount
   - Map PrimaryBooksCount
4. Create MapHardcoverResultsToDomain(List<object>):
   - Iterate results
   - Type switch on HardcoverAuthorResult/BookResult/SeriesResult
   - Call appropriate converter
   - Return List<object> with domain models

**Acceptance Criteria**:
- [ ] ConvertHardcoverAuthor returns valid Author
- [ ] ConvertHardcoverBook returns valid Book with Author stub
- [ ] ConvertHardcoverSeries returns valid Series
- [ ] Provider IDs correctly set
- [ ] ProviderUrls populated
- [ ] Images converted to MediaCover format
- [ ] Unit tests for each converter
- [ ] Null handling (no crashes on missing fields)

**Dependencies**: T2.1 (Models), T2.2 (Client), T1.1-T1.4 (Database)

---

### T2.4: Hardcover - Integrate with Search Flow
**Requirement**: R3
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Integrate Hardcover client into main search flow with fallback to V5.

**Files to Modify**:
- `src/NzbDrone.Core/MetadataSource/BookInfo/BookInfoProxy.cs` (SearchForNewEntity method)
- Or equivalent search entry point

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.BookInfo/BookInfoProxy.cs:1320-1352`

**Implementation Steps**:
1. Inject IHardcoverSearchClient into BookInfoProxy (or search service)
2. Update SearchForNewEntity (or SearchForNewBook):
   ```csharp
   // Check if Hardcover enabled
   if (HardcoverEnabled && !string.IsNullOrEmpty(HardcoverApiToken))
   {
       try
       {
           var hardcoverResults = _hardcoverClient.Search(title);
           if (hardcoverResults != null && hardcoverResults.Any())
           {
               var domainResults = MapHardcoverResultsToDomain(hardcoverResults);
               var filteredResults = FilterV5SearchResults(domainResults, title);
               if (filteredResults.Any())
               {
                   _logger.Info("Hardcover search succeeded");
                   return filteredResults;
               }
           }
           _logger.Info("Hardcover returned no results, falling back to V5");
       }
       catch (Exception ex)
       {
           _logger.Warn(ex, "Hardcover search failed, falling back to V5");
       }
   }

   // Existing V5/Goodreads search...
   ```
3. Add logging at each decision point
4. Ensure fallback always happens on Hardcover failure

**Acceptance Criteria**:
- [ ] Hardcover tried first if enabled
- [ ] Fallback to V5 if Hardcover fails
- [ ] Fallback to V5 if no results from Hardcover
- [ ] Logging shows search path taken
- [ ] Integration test: Hardcover success returns results
- [ ] Integration test: Hardcover failure falls back
- [ ] Integration test: Hardcover disabled skips to V5

**Dependencies**: T2.2 (Client), T2.3 (Conversion)

---

### T2.5: Health Tracking - Implement Health Service
**Requirement**: R4 (Metadata Provider Health Tracking)
**Effort**: Medium (8h)
**Status**: [ ]

**Description**: Create service to track metadata provider health with success/failure rates and rate limiting.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/MetadataSourceHealthService.cs`
- `src/NzbDrone.Core/MetadataSource/MetadataSourceStatus.cs`
- `src/NzbDrone.Core/MetadataSource/IMetadataSourceHealthService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/MetadataSourceHealthService.cs`
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/MetadataSourceStatus.cs`

**Implementation Steps**:
1. Create MetadataSourceStatus model:
   ```csharp
   public class MetadataSourceStatus
   {
       public string ProviderName { get; set; }
       public DateTime LastSuccess { get; set; }
       public DateTime? LastFailure { get; set; }
       public int ConsecutiveFailures { get; set; }
       public bool IsRateLimited { get; set; }
       public DateTime? RateLimitedUntil { get; set; }
       public double SuccessRate { get; set; } // Rolling 50 requests
   }
   ```
2. Create IMetadataSourceHealthService interface:
   - `void ReportSuccess(string providerName)`
   - `void ReportFailure(string providerName, Exception ex)`
   - `void ReportRateLimited(string providerName, DateTime? until = null)`
   - `bool IsSourceHealthy(string providerName)`
   - `MetadataSourceStatus GetStatus(string providerName)`
   - `Dictionary<string, MetadataSourceStatus> GetAllStatuses()`
3. Implement service:
   - Use ConcurrentDictionary for thread-safe status storage
   - Rolling window for success rate (last 50 requests)
   - ConsecutiveFailures counter
   - Rate limit with timeout
   - Cooldown period: 5 minutes after 5 consecutive failures
4. Health determination logic:
   - Healthy: SuccessRate > 0.8, ConsecutiveFailures < 3, !RateLimited
   - Degraded: SuccessRate 0.5-0.8 OR RateLimited
   - Unhealthy: SuccessRate < 0.5 OR ConsecutiveFailures >= 5
5. Automatic recovery:
   - Clear ConsecutiveFailures on success
   - Clear RateLimited after timeout expires
6. Add NLog logging for health changes

**Acceptance Criteria**:
- [ ] ReportSuccess/Failure/RateLimited methods work
- [ ] IsSourceHealthy returns correct status
- [ ] Thread-safe (concurrent requests)
- [ ] Rolling success rate calculation accurate
- [ ] Rate limit timeout enforced
- [ ] Unit tests for all health states
- [ ] Unit tests for state transitions
- [ ] Unit tests for concurrent access

**Dependencies**: None

---

### T2.6: Health Tracking - Integrate with Hardcover Client
**Requirement**: R4
**Effort**: Small (2h)
**Status**: [ ]

**Description**: Add health tracking calls to Hardcover client.

**Files to Modify**:
- `src/NzbDrone.Core/MetadataSource/Hardcover/HardcoverSearchClient.cs`

**Implementation Steps**:
1. Inject IMetadataSourceHealthService
2. On successful search:
   - Call `_healthService.ReportSuccess("Hardcover")`
3. On HTTP 429:
   - Call `_healthService.ReportRateLimited("Hardcover", retryAfterDate)`
4. On HTTP 401/5xx/timeout:
   - Call `_healthService.ReportFailure("Hardcover", exception)`
5. On GraphQL auth error:
   - Call `_healthService.ReportFailure("Hardcover", exception)`

**Acceptance Criteria**:
- [ ] Health service called on every request outcome
- [ ] Rate limiting detected and reported
- [ ] Failures reported with exception context

**Dependencies**: T2.2 (Client), T2.5 (Health Service)

---

### T2.7: Enhanced Fallback - Update Fallback Service
**Requirement**: R5 (Enhanced Metadata Fallback)
**Effort**: Medium (8h)
**Status**: [ ]

**Description**: Enhance fallback service to support multiple providers with health-aware routing.

**Files to Create/Modify**:
- `src/NzbDrone.Core/MetadataSource/MetadataFallbackService.cs` (create or modify)
- `src/NzbDrone.Core/MetadataSource/IMetadataFallbackService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/MetadataFallbackService.cs`

**Implementation Steps**:
1. Create IMetadataFallbackService:
   ```csharp
   List<Book> SearchByIsbn(string isbn);
   List<Book> SearchByTitle(string title, string author = null);
   List<Book> SearchByAsin(string asin);
   List<Book> SearchByGoodreadsBookId(int id, bool getAllEditions);
   ```
2. Define provider search order:
   ```csharp
   private readonly List<string> _searchOrder = new List<string>
   {
       "Hardcover",        // NEW
       "Open Library",     // NEW
       "Goodreads",        // Existing (V5 proxy)
       "Google Books"      // NEW
   };
   ```
3. Inject services:
   - ISearchForNewBook (existing Goodreads)
   - IOpenLibraryService (NEW)
   - IGoogleBooksService (NEW)
   - IMetadataSourceHealthService
4. Implement ExecuteWithFallback:
   ```csharp
   private List<Book> ExecuteWithFallback(Func<string, List<Book>> searchFunc, string description)
   {
       var healthyProviders = _searchOrder
           .Where(p => _healthService.IsSourceHealthy(p))
           .ToList();

       var providersToTry = healthyProviders.Any() ? healthyProviders : _searchOrder;

       foreach (var provider in providersToTry)
       {
           try
           {
               var results = searchFunc(provider);
               if (results != null && results.Any())
               {
                   _healthService.ReportSuccess(provider);
                   return results;
               }
           }
           catch (Exception ex)
           {
               if (IsRateLimitException(ex))
                   _healthService.ReportRateLimited(provider);
               else
                   _healthService.ReportFailure(provider, ex);
           }
       }
       return new List<Book>();
   }
   ```
5. Implement search type routing:
   - SearchByIsbn: Try all providers
   - SearchByTitle: Try all providers
   - SearchByAsin: Goodreads only
6. Add logging for provider attempts

**Acceptance Criteria**:
- [ ] Fallback service supports 4 providers
- [ ] Health-aware provider selection
- [ ] Skips unhealthy providers
- [ ] Skips rate-limited providers
- [ ] Reports outcomes to health service
- [ ] Unit tests with mocked providers
- [ ] Unit tests for health-aware routing

**Dependencies**: T2.5 (Health Service), T2.6 (Integration)

---

### T2.8: OpenLibrary - Create Resource Models
**Requirement**: R6 (OpenLibrary Integration)
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Create C# models for OpenLibrary API responses.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibrarySearchResult.cs`
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibrarySearchDoc.cs`
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibraryBookDetails.cs`
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibraryDetails.cs`
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibraryAuthor.cs`
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/IOpenLibraryService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.OpenLibrary/OpenLibrary*.cs`

**Implementation Steps**:
1. Create OpenLibrarySearchDoc:
   - title, author_name, isbn, cover_i, first_publish_year, etc.
2. Create OpenLibrarySearchResult:
   - numFound, start, docs[]
3. Create OpenLibraryBookDetails:
   - key, title, description, covers[], subjects[], etc.
4. Create OpenLibraryAuthor:
   - key, name, bio, photos[], birth_date, death_date
5. Create IOpenLibraryService interface:
   - SearchByTitle(string title, string author)
   - SearchByIsbn(string isbn)
   - GetWork(string workId)
   - GetAuthor(string authorId)
6. Add JSON attributes

**Acceptance Criteria**:
- [ ] Models compile
- [ ] JSON deserialization works
- [ ] Interface defines all methods

**Dependencies**: None

---

### T2.9: OpenLibrary - Implement API Client
**Requirement**: R6
**Effort**: Large (10h)
**Status**: [ ]

**Description**: Implement OpenLibrary API client with search, ISBN lookup, and work/author fetching.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/OpenLibrary/OpenLibraryService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.OpenLibrary/OpenLibraryService.cs`

**Implementation Steps**:
1. Implement IOpenLibraryService
2. Inject IHttpClient, IConfigService
3. Implement SearchByTitle:
   - URL: `https://openlibrary.org/search.json?q={query}`
   - Parse search response
   - Convert docs[] to domain books
   - Handle pagination
4. Implement SearchByIsbn:
   - URL: `https://openlibrary.org/isbn/{isbn}.json`
   - Get work details
   - Convert to domain book
5. Implement GetWork:
   - URL: `https://openlibrary.org/works/{id}.json`
   - Parse work details
   - Get editions list
6. Implement GetAuthor:
   - URL: `https://openlibrary.org/authors/{id}.json`
   - Parse author bio, photos
7. Implement cover URL generation:
   ```csharp
   private string GetCoverUrl(int coverId, string size = "L")
   {
       return $"https://covers.openlibrary.org/b/id/{coverId}-{size}.jpg";
   }
   ```
8. Add rate limiting (1 request/second)
9. Add retry logic for timeouts
10. Handle Work vs Edition distinction
11. Extract OpenLibrary IDs for storage

**Acceptance Criteria**:
- [ ] SearchByTitle returns books
- [ ] SearchByIsbn returns book
- [ ] Cover URLs generated correctly
- [ ] OpenLibraryWorkId and OpenLibraryEditionId extracted
- [ ] Rate limiting enforced
- [ ] Unit tests with mocked HTTP
- [ ] Integration test with real API

**Dependencies**: T2.8 (Models), T1.5 (Config)

---

### T2.10: OpenLibrary - Integrate with Fallback Service
**Requirement**: R6
**Effort**: Medium (4h)
**Status**: [ ]

**Description**: Add OpenLibrary to fallback service provider list.

**Files to Modify**:
- `src/NzbDrone.Core/MetadataSource/MetadataFallbackService.cs`

**Implementation Steps**:
1. Inject IOpenLibraryService
2. Add to search order (after Hardcover, before Goodreads)
3. Add case in ExecuteWithFallback switch:
   ```csharp
   case "Open Library":
       return _openLibraryService.SearchByIsbn(isbn);
   ```
4. Add for SearchByTitle
5. Integrate with health service

**Acceptance Criteria**:
- [ ] OpenLibrary called in fallback chain
- [ ] Health tracking integrated
- [ ] Fallback to next provider on failure

**Dependencies**: T2.7 (Fallback Service), T2.9 (OpenLibrary Service)

---

## PHASE 3: EXTENDED METADATA (P2)

### T3.1: GoogleBooks - Create Resource Models
**Requirement**: R7 (GoogleBooks Integration)
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Create C# models for GoogleBooks API responses.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleBooksService.cs`
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleBooksResponse.cs`
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleBookItem.cs`
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleVolumeInfo.cs`
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleImageLinks.cs`
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleIndustryIdentifier.cs`
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/IGoogleBooksService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.GoogleBooks/Google*.cs`

**Implementation Steps**:
1. Create models matching GoogleBooks Volume API
2. Create IGoogleBooksService interface
3. Add JSON serialization attributes

**Acceptance Criteria**:
- [ ] Models match API response structure
- [ ] JSON deserialization works
- [ ] Interface defined

**Dependencies**: None

---

### T3.2: GoogleBooks - Implement API Client
**Requirement**: R7
**Effort**: Medium (8h)
**Status**: [ ]

**Description**: Implement GoogleBooks API client with search and ISBN lookup.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/GoogleBooks/GoogleBooksService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.GoogleBooks/GoogleBooksService.cs`

**Implementation Steps**:
1. Implement IGoogleBooksService
2. API endpoint: `https://www.googleapis.com/books/v1/volumes?q={query}`
3. Optional API key from config
4. SearchByTitle implementation
5. SearchByIsbn implementation
6. Extract ISBN from industryIdentifiers
7. Convert volumes to domain books
8. Handle pagination (maxResults=40)
9. Rate limiting

**Acceptance Criteria**:
- [ ] Search works with and without API key
- [ ] ISBN extraction from industryIdentifiers
- [ ] Proper rate limiting
- [ ] Unit tests
- [ ] Integration test

**Dependencies**: T3.1 (Models), T1.5 (Config)

---

### T3.3: GoogleBooks - Integrate with Fallback
**Requirement**: R7
**Effort**: Small (2h)
**Status**: [ ]

**Description**: Add GoogleBooks as last provider in fallback chain.

**Files to Modify**:
- `src/NzbDrone.Core/MetadataSource/MetadataFallbackService.cs`

**Implementation Steps**:
1. Inject IGoogleBooksService
2. Add to search order (last position)
3. Add case in switch statement
4. Integrate with health service

**Acceptance Criteria**:
- [ ] GoogleBooks tried as last resort
- [ ] Health tracking works

**Dependencies**: T3.2 (GoogleBooks Service), T2.7 (Fallback)

---

### T3.4: Narrator - Create Database Tables
**Requirement**: R8 (Narrator Management)
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Create NarratorMetadata and EditionNarrators tables with migrations.

**Files to Create**:
- `src/NzbDrone.Core/Datastore/Migration/AddNarratorTables.cs`
- `src/NzbDrone.Core/Books/NarratorMetadata.cs`
- `src/NzbDrone.Core/Books/EditionNarrator.cs`
- `src/NzbDrone.Core/Books/INarratorMetadataRepository.cs`
- `src/NzbDrone.Core/Books/NarratorMetadataRepository.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Datastore.Migration/chaptarr_complete_schema.cs` (Narrator tables)

**Implementation Steps**:
1. Create migration for NarratorMetadata table
2. Create migration for EditionNarrators junction table
3. Create NarratorMetadata model class
4. Create EditionNarrator model class
5. Create repository interfaces and implementations
6. Create indexes
7. Add foreign key constraints

**Acceptance Criteria**:
- [ ] Tables created successfully
- [ ] Models compile
- [ ] Repository CRUD operations work
- [ ] Migration rollback works

**Dependencies**: None

---

### T3.5: Narrator - Implement Search Service
**Requirement**: R8
**Effort**: Medium (8h)
**Status**: [ ]

**Description**: Implement narrator search with fuzzy matching and deduplication.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/NarratorSearchService.cs`
- `src/NzbDrone.Core/MetadataSource/INarratorSearchService.cs`
- `src/NzbDrone.Core/MetadataSource/NarratorInfoResult.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/NarratorSearchService.cs`

**Implementation Steps**:
1. Create service interface
2. Implement fuzzy name matching (Levenshtein distance)
3. Search by exact name
4. Search by alias
5. Deduplicate narrators by name similarity
6. Return best match or create new

**Acceptance Criteria**:
- [ ] Exact match returns narrator
- [ ] Fuzzy match returns close matches
- [ ] Aliases matched correctly
- [ ] Deduplication works
- [ ] Unit tests for matching logic

**Dependencies**: T3.4 (Database)

---

### T3.6: Narrator - Implement Normalization Service
**Requirement**: R8
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Normalize narrator names to consistent format.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/NarratorNormalizationService.cs`
- `src/NzbDrone.Core/MetadataSource/INarratorNormalizationService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/NarratorNormalizationService.cs`

**Implementation Steps**:
1. Implement name normalization:
   - Remove extra whitespace
   - Handle Jr., Sr., III suffixes
   - Handle middle initials
   - Convert to First Last format
2. Generate SortName (Last, First)
3. Generate NameLastFirst
4. Handle single names (no last name)

**Acceptance Criteria**:
- [ ] "smith, john" → "John Smith"
- [ ] "JOHN SMITH" → "John Smith"
- [ ] "John Smith Jr." → "John Smith Jr."
- [ ] Unit tests for edge cases

**Dependencies**: None (utility service)

---

### T3.7: Narrator - Implement Photo Service
**Requirement**: R8
**Effort**: Small (4h)
**Status**: [ ]

**Description**: Fetch and cache narrator photos.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/NarratorPhotoService.cs`
- `src/NzbDrone.Core/MetadataSource/INarratorPhotoService.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource/NarratorPhotoService.cs`

**Implementation Steps**:
1. Fetch narrator photo from Audnexus
2. Download and cache image
3. Generate thumbnail
4. Fallback to generic avatar

**Acceptance Criteria**:
- [ ] Photos fetched from Audnexus
- [ ] Images cached locally
- [ ] Thumbnail generation works
- [ ] Generic avatar fallback

**Dependencies**: T3.9 (Audnexus Service)

---

### T3.8: Audnexus - Create Resource Models
**Requirement**: R9 (Audnexus Integration)
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Create C# models for Audnexus API responses.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/Audnexus/AudnexusProxy.cs`
- `src/NzbDrone.Core/MetadataSource/Audnexus/IAudnexusProxy.cs`
- `src/NzbDrone.Core/MetadataSource/Audnexus/AudnexusException.cs`
- `src/NzbDrone.Core/MetadataSource/Audnexus/Resources/*.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Audnexus/Audnexus*.cs`

**Implementation Steps**:
1. Create resource models for API responses
2. Create IAudnexusProxy interface
3. Create AudnexusException

**Acceptance Criteria**:
- [ ] Models compile
- [ ] JSON deserialization works

**Dependencies**: None

---

### T3.9: Audnexus - Implement API Client
**Requirement**: R9
**Effort**: Medium (8h)
**Status**: [ ]

**Description**: Implement Audnexus API client for audiobook metadata.

**Files to Create**:
- `src/NzbDrone.Core/MetadataSource/Audnexus/AudnexusProxy.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.MetadataSource.Audnexus/AudnexusProxy.cs`

**Implementation Steps**:
1. Implement IAudnexusProxy
2. GetBookByAsin(string asin)
3. GetAuthorByAsin(string asin)
4. GetChapters(string asin)
5. Extract narrator information
6. Extract duration
7. Extract cover images
8. Add retry logic
9. Rate limiting

**Acceptance Criteria**:
- [ ] ASIN lookup works
- [ ] Narrator extraction
- [ ] Duration parsing
- [ ] Cover URLs extracted
- [ ] Unit tests with mocked HTTP

**Dependencies**: T3.8 (Models), T1.5 (Config)

---

### T3.10: Audible Matching - Implement Duration Matching
**Requirement**: R10 (Duration-Based Matching)
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Implement duration-based audiobook matching service.

**Files to Create**:
- `src/NzbDrone.Core/IndexerSearch/AudibleMatchingService.cs`
- `src/NzbDrone.Core/IndexerSearch/IAudibleMatchingService.cs`
- `src/NzbDrone.Core/IndexerSearch/AudibleMatch.cs`
- `src/NzbDrone.Core/IndexerSearch/AudibleMatchInfo.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.IndexerSearch/AudibleMatching*.cs`

**Implementation Steps**:
1. Add DurationMinutes to Edition model
2. Create migration for DurationMinutes column
3. Implement matching logic:
   - Tolerance: ±5 min for > 60 min
   - Tolerance: ±2 min for < 60 min
4. Implement confidence scoring
5. Match by duration + narrator
6. Match by duration + title

**Acceptance Criteria**:
- [ ] Duration matching within tolerance
- [ ] Confidence scores calculated
- [ ] Narrator matching boosts confidence
- [ ] Unit tests for matching scenarios

**Dependencies**: T3.9 (Audnexus), T3.5 (Narrator Search)

---

### T3.11: Audible Matching - Search Criteria Integration
**Requirement**: R10
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Integrate duration matching into search decision engine.

**Files to Create**:
- `src/NzbDrone.Core/DecisionEngine/SearchCriteria/AudibleDurationMatchCriterion.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.DecisionEngine.SearchCriteria/AudibleDurationMatchCriterion.cs`

**Implementation Steps**:
1. Create search criterion
2. Apply duration filter before download decision
3. Use confidence score for ranking

**Acceptance Criteria**:
- [ ] Duration criterion applied to search results
- [ ] Low confidence matches filtered out
- [ ] Unit tests

**Dependencies**: T3.10 (Matching Service)

---

## PHASE 4: POLISH (P3)

### T4.1: Import Lists - Chaptarr Provider
**Requirement**: R11 (Import List Enhancements)
**Effort**: Medium (5h)
**Status**: [ ]

**Description**: Create import list provider for Chaptarr/Readarr instances.

**Files to Create**:
- `src/NzbDrone.Core/ImportLists/Chaptarr/ChaptarrImport.cs`
- `src/NzbDrone.Core/ImportLists/Chaptarr/ChaptarrSettings.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.ImportLists/Chaptarr/`

**Implementation Steps**:
1. Create import list provider
2. API connection to remote instance
3. Fetch monitored authors/books
4. Map to domain models
5. Add UI configuration

**Acceptance Criteria**:
- [ ] Connect to remote Chaptarr API
- [ ] Import monitored items
- [ ] Conflict handling
- [ ] UI configuration works

**Dependencies**: None

---

### T4.2: ISBN Utilities - Validation and Conversion
**Requirement**: R12 (ISBN Validation)
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Implement ISBN-10/13 validation and conversion utilities.

**Files to Create**:
- `src/NzbDrone.Core/Books/IsbnUtilities.cs`

**Implementation Steps**:
1. Implement ValidateIsbn10() with checksum
2. Implement ValidateIsbn13() with checksum
3. Implement ConvertIsbn10To13()
4. Implement ConvertIsbn13To10()
5. Implement NormalizeIsbn()

**Acceptance Criteria**:
- [ ] ISBN-10 validation correct
- [ ] ISBN-13 validation correct
- [ ] Conversion bidirectional
- [ ] Unit tests for all functions
- [ ] Edge cases handled (X checksum)

**Dependencies**: None

---

### T4.3: Provider URLs - Add to Models
**Requirement**: R13 (Provider URL Tracking)
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Add ProviderUrls column to Author/Book/Series models.

**Files to Create/Modify**:
- `src/NzbDrone.Core/Datastore/Migration/AddProviderUrls.cs`
- `src/NzbDrone.Core/Books/Author.cs`
- `src/NzbDrone.Core/Books/Book.cs`
- `src/NzbDrone.Core/Books/Series.cs`

**Implementation Steps**:
1. Create migration for ProviderUrls columns (TEXT, JSON)
2. Add Dictionary<string, string> ProviderUrls property to models
3. Add JSON converter attribute
4. Update conversion methods to populate URLs

**Acceptance Criteria**:
- [ ] ProviderUrls column added
- [ ] JSON serialization works
- [ ] URLs populated from metadata sources

**Dependencies**: T2.3 (Hardcover Conversion), T2.9 (OpenLibrary), T3.2 (GoogleBooks)

---

### T4.4: Provider URLs - UI Display
**Requirement**: R13
**Effort**: Small (3h)
**Status**: [ ]

**Description**: Display provider links in UI on detail pages.

**Files to Modify**:
- `frontend/src/Author/Details/AuthorDetails.js`
- `frontend/src/Book/Details/BookDetails.js`
- `frontend/src/Series/Details/SeriesDetails.js`

**Implementation Steps**:
1. Add provider link section
2. Display icons for each provider
3. Links open in new tab
4. Show tooltips with provider name

**Acceptance Criteria**:
- [ ] Provider links displayed
- [ ] Icons match provider branding
- [ ] Links open correctly
- [ ] No links shown if no URL

**Dependencies**: T4.3 (URLs in models)

---

### T4.5: FTS - Create Full-Text Search Tables (SQLite)
**Requirement**: R14 (Full-Text Search)
**Effort**: Medium (6h)
**Status**: [ ]

**Description**: Implement FTS5 tables for SQLite to optimize searches.

**Files to Create**:
- `src/NzbDrone.Core/Datastore/Migration/AddFullTextSearch.cs`

**Chaptarr Reference**:
- `/tmp/chaptarr-decompiled/Core/NzbDrone.Core.Datastore.Migration/chaptarr_complete_schema.cs` (FTS methods)

**Implementation Steps**:
1. Create FTS5 table for Authors
2. Create FTS5 table for Books
3. Create triggers to keep FTS in sync
4. Update search queries to use FTS
5. Add rebuild FTS command

**Acceptance Criteria**:
- [ ] FTS tables created
- [ ] Triggers maintain sync
- [ ] Search uses FTS
- [ ] Performance improvement measured
- [ ] Rebuild command works

**Dependencies**: None (optimization)

---

### T4.6: FTS - PostgreSQL Alternative
**Requirement**: R14
**Effort**: Medium (5h)
**Status**: [ ]

**Description**: Implement tsvector-based FTS for PostgreSQL.

**Files to Create**:
- `src/NzbDrone.Core/Datastore/Migration/AddFullTextSearchPostgres.cs`

**Implementation Steps**:
1. Add tsvector columns
2. Create GIN indexes
3. Create triggers to update tsvector
4. Update search queries for PostgreSQL

**Acceptance Criteria**:
- [ ] tsvector columns created
- [ ] GIN indexes created
- [ ] Search works on PostgreSQL
- [ ] Performance improvement measured

**Dependencies**: T4.5 (SQLite FTS)

---

## Summary

**Total Tasks**: 56
**Total Estimated Effort**: ~280 hours (35 days at 8h/day)

**Phase Breakdown**:
- Phase 1 (Foundation): 7 tasks, ~27h
- Phase 2 (Core Metadata): 10 tasks, ~73h
- Phase 3 (Extended Metadata): 11 tasks, ~82h
- Phase 4 (Polish): 6 tasks, ~28h
- Testing & Documentation: ~70h

**Critical Path**:
1. T1.1-T1.4 (Database Schema) → T1.5-T1.7 (Configuration)
2. T2.1-T2.4 (Hardcover) || T2.5-T2.6 (Health Tracking)
3. T2.7 (Fallback) depends on T2.4, T2.6
4. T2.8-T2.10 (OpenLibrary) can run parallel with T3.1-T3.3 (GoogleBooks)
5. T3.4-T3.7 (Narrator) depends on T3.8-T3.9 (Audnexus)

**Recommended Order**:
1. Complete Phase 1 sequentially
2. Start Phase 2 with Hardcover and Health Tracking in parallel
3. Complete Fallback Service
4. OpenLibrary and GoogleBooks in parallel
5. Narrator + Audnexus together
6. Phase 4 tasks can be done anytime

---

**Document End**
