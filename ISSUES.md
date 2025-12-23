# Issues Analysis

## Summary

| Type | Critical | High | Medium | Low | Total |
|------|----------|------|--------|-----|-------|
| Product Issues | 0 | 1 | 2 | 1 | 4 |
| Code Issues | 2 | 3 | 4 | 3 | 12 |

---

## Product Issues

### [P1] Accidental Data Overwrite on Azure Migration

**Severity**: High

**Location**: `problems/templates/problems/index.html` (migrate buttons)

**Description**:  
Clicking the migrate buttons (Ex: "Migrate testcases to Azure" or "Migrate test)  button deletes existing blobs and uploads new test cases without any user confirmation.

**Impact**:
- Risk of accidental data loss
- No undo or rollback at UI level

**Suggested Fix**:
Add a confirmation dialog before triggering the migration.

---

### [P2] Infinite Loading Spinner on Backend Failure

**Severity**: Medium

**Location**: `problems/templates/problems/index.html:465` (Fetch Problem form)

**Description**:  
If a backend request fails or hangs during Polygon API calls, the loading spinner remains visible indefinitely.

**Impact**:
- UI appears frozen
- No feedback to user

**Suggested Fix**:
Add a client-side timeout fallback to hide the spinner.

---

### [P3] Mathematical Expressions Render Incorrectly

**Severity**: Medium

**Location**: `problems/templates/problems/index.html:366`

**Description**:  
Polygon problem statements contain LaTeX expressions (`$$$...$$$`, `\\le`, `\\gt`) which render as raw text or break lines unexpectedly.

**Impact**:
- Reduced readability
- Mathematical meaning unclear

**Suggested Fix**:
Normalize LaTeX to inline math and render using MathJax, or strip math delimiters as a fallback.

---

### [P4] Confusing Admin Display of Foreign Keys

**Severity**: Low

**Location**: Django Admin – `ProblemTestCase`

**Description**:  
The admin UI displays the related `Problem` title instead of the raw `problem_id`, which may confuse developers.

**Impact**:
- Misunderstanding of schema
- Debugging confusion

**Suggested Fix**:
Customize admin `list_display` to include `problem_id`.

---

## Code Issues

### [C1] Redis Client Can Hang Indefinitely

**Severity**: Critical

**Location**: `problems/polygon_api.py:957` (Redis helpers)

**Description**:  
Redis clients are created without socket or connection timeouts, causing the application to block indefinitely when Redis is unreachable.

**Impact**:
- Requests hang silently
- Application becomes unresponsive

**Suggested Fix**:
Add `socket_timeout`, `socket_connect_timeout`, and a `ping()` check.

---

### [C2] Incorrect Boolean Handling for Redis SSL

**Severity**: High

**Location**: `problems/polygon_api.py:956` Redis configuration

**Description**:  
The environment variable `REDIS_SSL=False` is read as a string and treated as truthy, causing Redis to attempt SSL unexpectedly.

**Impact**:
- Redis commands hang or fail
- Difficult debugging

**Suggested Fix**:
Explicitly cast environment variables to boolean.

---

### [C3] Azure Blob Storage Authentication Failure

**Severity**: Critical

**Location**: `problems/AzureTestcase.py:35` Azure Blob Storage integration

**Description**:  
Azure operations fail with authentication/authorization errors (e.g., `AuthorizationPermissionMismatch`) due to missing or incorrect credentials or insufficient role assignments.

**Impact**:
- Test cases fail to upload
- Partial migrations
- Manual cleanup required

**Suggested Fix**:
Ensure correct Azure credentials are configured (connection string or managed identity) and validate required permissions (`Blob Data Contributor`).

---

### [C4] Database Schema Mismatch Due to Missing Migrations

**Severity**: High

**Location**: `problems/models.py:9`

**Description**:  
New fields such as `notes` and `genie_chat` were added to models without applying migrations initially.

**Impact**:
- Runtime errors (`column does not exist`)
- Admin and view failures

**Suggested Fix**:
Enforce migration discipline and add CI checks for unapplied migrations.

---

### [C5] Truncated Test Case Data Stored in Database

**Severity**: Medium

**Location**: `problems/views.py:549` (input and ouput are truncating)

**Description**:  
Test case input and output are truncated before saving to the database.

**Impact**:
- Loss of complete test case data
- DB records unsuitable for judging

**Suggested Fix**:
Document truncation clearly and treat Azure Blob Storage as the source of truth.

---

### [C6] Unsafe JavaScript Handling of `all_tags_json`

**Severity**: Medium

**Location**: `problems/templates/problems/index.html:371`

**Description**:  
JavaScript assumes `all_tags_json` and `selected_tags_json` always exist and contain valid JSON. Missing or malformed data causes runtime errors.

**Impact**:
- Tag selection UI breaks
- JavaScript execution stops

**Suggested Fix**:
Provide safe defaults and wrap `JSON.parse` calls in try/catch blocks.

---

### [C7] Hard-coded External URLs

**Severity**: Low

**Location**: `problems/templates/problems/index.html:166`

**Description**:  
External URLs (e.g., Algopath links) are hard-coded.

**Impact**:
- Breaks across environments
- Reduced portability

**Suggested Fix**:
Move URLs to settings or generate dynamically.

---

### [C8] Overloaded Single View Function

**Severity**: Low

**Location**: `problems/views.py` (`index` view)

**Description**:  
The `index` view handles fetching from Polygon, caching, DB persistence, Azure uploads, and UI context building.

**Impact**:
- Difficult maintenance
- Harder testing

**Suggested Fix**:
Refactor logic into smaller services or helper functions.

---

### [C9] Potential XSS Risk Due to Unsafe `innerHTML` Usage

**Severity**: High

**Location**: `problems/templates/problems/index.html:598` (`updateSelectedTagsDisplay`)

**Problem**:  
User-provided tag names are interpolated directly into `innerHTML` when rendering selected tags. Since tag values originate from user input, this creates a risk of malformed DOM structure or script injection.

**Impact**:
- Potential cross-site scripting (XSS)
- DOM corruption if tag names contain special characters
- Security vulnerability in admin interface

**Fix**:  
Avoid using `innerHTML` with user-controlled values. Construct DOM nodes safely using text-only APIs and event listeners instead of inline HTML or inline event handlers.

---

### [C10] JavaScript Functions Lack Consistent Null Checks for DOM Elements

**Severity**: Medium

**Location**: `problems/templates/problems/index.html` (All JavaScript functions)

**Problem**:  
Multiple JavaScript functions in `index.html` directly access DOM elements (e.g., using `innerHTML`, `style`, or `children`) under the assumption that those elements are always present. While null guards were added to some functions, several others still operate without checking whether the required DOM elements exist.

This can occur in different page states where certain UI sections (such as tag dropdowns, selected tag containers, or hidden input containers) are conditionally rendered.

**Impact**:
- JavaScript runtime errors due to null references
- Partial or complete failure of UI interactions
- Reduced robustness and maintainability of frontend code

**Fix**:  
Ensure all JavaScript functions that interact with DOM elements include consistent null checks or early returns to safely handle cases where elements are not rendered.

---

### [C11] JavaScript Functions Lack Consistent Null Checks for DOM Elements

**Severity**: Medium

**Location**: `problems/templates/problems/index.html:537` (All JavaScript functions)

**Problem**:  
Multiple JavaScript functions in `index.html` directly access DOM elements (e.g., using `innerHTML`, `style`, or `children`) under the assumption that those elements are always present. While null guards were added to some functions, several others still operate without checking whether the required DOM elements exist.

This can occur in different page states where certain UI sections (such as tag dropdowns, selected tag containers, or hidden input containers) are conditionally rendered.

**Impact**:
- JavaScript runtime errors due to null references
- Partial or complete failure of UI interactions
- Reduced robustness and maintainability of frontend code

**Fix**:  
Ensure all JavaScript functions that interact with DOM elements include consistent null checks or early returns to safely handle cases where elements are not rendered.

---

### [C12] Bootstrap Tooltips Are Not Initialized

**Severity**: Low

**Location**: `problems/templates/problems/index.html`

**Problem**:  
The template uses Bootstrap tooltip attributes (such as `data-bs-toggle="tooltip"`), but the required JavaScript initialization for tooltips is missing. Without explicit initialization, Bootstrap tooltips do not activate by default.

**Impact**:
- Tooltips do not appear on hover or focus
- UI hints and contextual help are unavailable
- Reduced usability of the interface

**Fix**:  
Initialize all Bootstrap tooltips after the DOM content has loaded so that elements using tooltip attributes function as expected.

---

## Edge Case Analysis

### Question 1: Empty Sample Test Cases

**Analysis**:  
If a Polygon problem has zero sample test cases, the migration flow skips sample insertion without error. The database ends up with no sample records, and re-migration does not restore samples unless Polygon adds them later. This behavior is acceptable but should be documented.

**Code References**:
- `views.py` – sample test case insertion logic

---

### Question 2: Test Case Count Reduction

**Analysis**:  
If test cases are removed on Polygon and the problem is re-fetched, the UI and Redis cache reflect the updated test cases because the backend fetches fresh data from the Polygon API on every fetch action. However, the database and Azure Blob Storage are updated only when the corresponding migration buttons are explicitly triggered. As a result, old test case records in the database and previously uploaded files in Azure may persist, leading to inconsistency between Polygon, Redis/UI, and persistent storage.

**Code References**:
- `problems/views.py`
- `problems/polygon_api.py`

---

### Question 3: Duplicate Problem Titles

**Analysis**:  
Problems are uniquely identified by `polygon_id`, not by title. Two problems with the same title are stored as separate records without conflict even though they have same titles because the title column is not mentioned as unique in `models.py`.

**Code References**:
- `problems.models.py:57`
- `problems.views.py`
---

### Question 4: Data Truncation

**Analysis**:  
When migrating test cases to the database, input/output test_case data is truncated for storage efficiency. Full data is preserved only in Azure Blob Storage, making DB records unsuitable for judging.

**Code References**:
- `problems.views.py:549`

---

## Notes

- Redis is used strictly as a temporary cache, not a source of truth.
- PostgreSQL stores structured metadata only.
- Azure Blob Storage stores full test case data and compiled checkers.
- Math rendering and inline LaTeX handling are optional but improve readability.