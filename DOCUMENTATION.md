
#          Functionality Documentation

## **System Overview**

This system is an online coding platform backend that:
- Authenticates users
- Fetches programming problems from Polygon
- Stores problems and test cases in a relational database
- Uploads large test case files to cloud storage (Azure Blob Storage)
- Links database metadata with cloud-stored files

Tech Stack:
- Backend: Django + Django REST Framework
- Database: PostgreSQL / MySQL
- Cloud Storage: Azure Blob Storage
- External API: Polygon API
- Authentication: JWT-based authentication

## **User Flows**

#### **User Login**
- **Trigger**: User accesses the login page and submits the login form
- **Data Sent**:
  - Email
  - Password
- **Processing**:
  1. System validates user credentials against the database
  2. Checks if the user has staff privileges
  3. If valid, creates a user session
  4. If invalid, shows an error message
- **Database Operations**:
  - Queries the User model for the provided email
  - Verifies the password hash
- **Result**:
  - Success: Redirects to the problems dashboard
  - Failure: Shows error message on the login form

#### **Fetch Problem from Polygon**
- **Trigger**: User submits a Polygon problem ID in the migration form
- **Data Sent**:
  - Polygon Problem ID
- **Processing**:
  1. Validates the Polygon ID format
  2. Makes API calls to Polygon to fetch problem metadata
  3. Downloads and parses the problem package
  4. Extracts problem statement, test cases, and other metadata
  5. Caches test cases in Redis for 30 minutes
- **External APIs**:
  - Polygon API (`problem.info`, `problem.package`, `problem.tests`)
- **Database Operations**:
  - Checks if problem exists in local database
  - Updates Redis cache with test cases
- **Result**:
  - Success: Displays problem details and available migration options
  - Failure: Shows error message with details

#### **Migrate Problem to Database**
- **Trigger**: User clicks "Migrate to Database" button
- **Data Sent**:
  - Problem metadata (title, statement, constraints, etc.)
  - Selected difficulty level
  - Tags (both selected and new)
- **Processing**:
  1. Validates all required fields
  2. Creates or updates the Problem record
  3. Handles tag associations
  4. Processes custom checker information if present
- **Database Operations**:
  - Creates/updates Problem record
  - Creates/updates ProblemTag records
  - Sets up many-to-many relationships
- **Result**:
  - Success: Problem is saved to database, success message shown
  - Failure: Error message displayed with details

#### **Migrate Test Cases to Database**
- **Trigger**: User selects "Migrate Test Cases to DB" option
- **Data Sent**:
  - Problem ID
  - Test case data (input, output, description)
- **Processing**:
  1. Fetches test cases from Redis cache or Polygon API
  2. Validates test case data
  3. Creates ProblemTestCase records
  4. Updates test case count on the Problem
- **Database Operations**:
  - Creates ProblemTestCase records
  - Updates Problem.test_case_count
- **Result**:
  - Success: Test cases are saved, success message shown
  - Failure: Error message with details

#### **Migrate Test Cases to Cloud Storage**
- **Trigger**: User selects "Migrate to Azure" option
- **Data Sent**:
  - Problem ID
  - Azure storage credentials (from environment)
- **Processing**:
  1. Validates Azure credentials
  2. Fetches test cases from Redis or Polygon
  3. Uploads test cases to Azure Blob Storage
  4. Handles custom checker compilation if present
  5. Updates problem metadata with storage references
- **External Services**:
  - Azure Blob Storage API
  - Polygon API (if cache miss)
- **Database Operations**:
  - Updates Problem record with storage references
- **Result**:
  - Success: Test cases uploaded, success message shown
  - Failure: Error message with details, partial cleanup attempted

## **Data Models**

#### **ProblemTag**
- **Table**: `problems_problemtag`
- **Description**: Stores tags that can be associated with problems
- **Fields**:
  - `id` (AutoField): Primary key
  - `tag_name` (CharField, max_length=100, unique=True): Name of the tag
- **Relationships**:
  - ManyToMany with `Problem` through `extra_tags` field

#### **Problem**
- **Table**: `problems_problem`
- **Description**: Core model representing a programming problem
- **Fields**:
  - `id` (AutoField): Primary key
  - `polygon_id` (CharField, max_length=100, unique=True, blank=True): Original Polygon problem ID
  - `title` (CharField, max_length=255): Problem title
  - `slug` (SlugField, max_length=255, unique): URL-friendly identifier
  - `difficulty` (CharField, max_length=10): Difficulty level (easy/medium/hard)
  - `avg_time_taken` (FloatField, default=30.0): Average time to solve
  - `total_submissions` (IntegerField, default=0): Total submission count
  - `problem_statement` (TextField): Main problem text
  - `input_format` (TextField): Input specification
  - `output_format` (TextField): Output specification
  - `constraints` (TextField): Problem constraints
  - `editorial` (TextField): Solution explanation
  - `time_limit` (FloatField, default=1000): Time limit in milliseconds
  - `memory_limit` (IntegerField, default=256): Memory limit in MB
  - `checker_type` (CharField, max_length=10): Type of checker used
  - `test_case_count` (IntegerField, default=0): Number of test cases
  - `is_locked` (BooleanField, default=False): If the problem is locked
  - `genie_assist` (BooleanField, default=False): Genie assist feature flag
  - `genie_plus` (BooleanField, default=False): Genie plus feature flag
  - `genie_chat` (BooleanField, default=False): Genie chat feature flag
  - `content_video_url` (URLField): Link to problem video
  - `voice_assistant` (CharField, max_length=128): Voice assistant data
  - `problem_statement_url` (URLField): External problem statement URL
  - `additional_info` (TextField): Additional problem information
  - `notes` (TextField): Internal notes
  - `created_at` (DateTimeField): Creation timestamp
  - `updated_at` (DateTimeField): Last update timestamp
- **Relationships**:
  - `extra_tags`: ManyToMany to `ProblemTag`
  - `sample_test_cases`: OneToMany to `SampleTestCase`
  - `problem_test_cases`: OneToMany to `ProblemTestCase`

#### **SampleTestCase**
- **Table**: `problems_sampletestcase`
- **Description**: Sample test cases shown in problem statements
- **Fields**:
  - `id` (AutoField): Primary key
  - `input` (TextField): Test input data
  - `output` (TextField): Expected output
  - `order` (IntegerField, default=0): Display order
  - `problem` (ForeignKey to Problem): Related problem
- **Relationships**:
  - `problem`: ManyToOne to `Problem`

#### **ProblemTestCase**
- **Table**: `problems_problemtestcase`
- **Description**: Regular test cases for problem evaluation
- **Fields**:
  - `id` (AutoField): Primary key
  - `is_sample` (BooleanField, default=False): If it's a sample case
  - `input` (TextField): Test input data
  - `output` (TextField): Expected output
  - `description` (TextField, optional): Test case description
  - `order` (IntegerField, default=0): Execution order
  - `created_at` (DateTimeField): Creation timestamp
  - `updated_at` (DateTimeField): Last update timestamp
  - `problem` (ForeignKey to Problem): Related problem
- **Relationships**:
  - `problem`: ManyToOne to `Problem`

#### **Key Constraints**
1. **Unique Constraints**:
   - `Problem.polygon_id`: Must be unique
   - `Problem.slug`: Must be unique
   - `ProblemTag.tag_name`: Must be unique

2. **Foreign Key Constraints**:
   - `SampleTestCase.problem` → `Problem.id` (CASCADE on delete)
   - `ProblemTestCase.problem` → `Problem.id` (CASCADE on delete)

3. **Indexes**:
   - Automatic indexes on all foreign keys
   - Ordering indexes on `order` fields in test case models

4. **Default Ordering**:
   - `SampleTestCase`: Ordered by `problem` then `order`
   - `ProblemTestCase`: Ordered by `problem` then `order`

## **External Integrations**

#### **Polygon API**
- **Authentication**:
  - API Key Authentication
  - Required Credentials:
    - `POLYGON_API_KEY`
    - `POLYGON_API_SECRET`
  - Each request includes:
    - API key
    - Timestamp
    - API signature (SHA-512 hash)

- **Endpoints Used**:
  1. `problem.info` - Fetches basic problem information
  2. `problem.package` - Downloads problem package
  3. `problem.tests` - Retrieves test cases
  4. `problem.updateWorkingCopy` - Updates working copy
  5. `problem.solutions` - Lists problem solutions
  6. `problem.viewSolution` - Views solution content
  7. `problem.checker` - Gets checker information

#### **Azure Blob Storage**
- **Authentication**:
  - Service Principal Authentication
  - Required Environment Variables:
    ```bash
    AZURE_STORAGE_ACCOUNT_URL=your_storage_account_url
    AZURE_TENANT_ID=your_tenant_id
    AZURE_CLIENT_ID=your_client_id
    AZURE_USERNAME=your_username
    AZURE_PASSWORD=your_password
    AZURE_CONTAINER_NAME=your_container_name
    ```

- **File Organization Structure**:
```bash
<container_name>/
├── test_cases/
   ├── <problem_id_1>/
   │   ├── 01.in           # Test case 1 input
   │   ├── 01.out          # Test case 1 output
   │   ├── 02.in           # Test case 2 input
   │   ├── 02.out          # Test case 2 output
   │   └── <checker_filename>.cpp
   └── <problem_id_2>/
       ├── 01.in
       ├── 01.out
       └── ...
```



- **Naming Conventions**:
- Test cases:
  - Input files: `{test_number}.in` (e.g., `01.in`, `02.in`)
  - Output files: `{test_number}.out` (e.g., `01.out`, `02.out`)
- Checker files:
  - `checker` (Linux) or `checker.exe` (Windows) - Compiled binary
  - `source.cpp` - Source code

- **Operations**:
1. **Test Case Management**:
   - Upload: `POST /api/problems/{problem_id}/test-cases`
   - Download: `GET /api/problems/{problem_id}/test-cases/{test_number}`
   - List: `GET /api/problems/{problem_id}/test-cases`
   - Delete: `DELETE /api/problems/{problem_id}/test-cases/{test_number}`

2. **Checker Management**:
   - Upload: `POST /api/problems/{problem_id}/checker`
   - Download: `GET /api/problems/{problem_id}/checker`
   - Compile: `POST /api/problems/{problem_id}/checker/compile`

- **Security**:
- All operations require authentication
- Container-level access control
- Data encrypted at rest and in transit
- SAS tokens for temporary access

#### **Redis Caching**
- **Purpose**:
- Cache test cases and problem data
- Reduce Polygon API calls
- Improve response times

- **Configuration**:
```bash
REDIS_HOST=your_redis_host
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password
REDIS_SSL=True