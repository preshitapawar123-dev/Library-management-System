# Library-management-System
web based application
## 1. project overview
The Library Management System is a software application used to manage library activity 
such as book management user registration book searching issuing and returning book.
## 2. stakeholder
| Sr. No. | Stakeholder | Responsibility |
|---|---|---|
| 1 | Admin | Manages users and system settings. |
| 2 | Librarian | Adds, updates, issues and returns books. |
| 3 | Student | Searches, borrows and returns books. |
| 4 | Faculty | Searches and borrows books. |
| 5 | Library Manager | Monitors library activities and reports. |
| 6 | System | Calculates fines and manages notifications. |

## 3. User Stories and Acceptance Criteria 
### US01 - User Registration

**As a** Student,
**I want** to register in the library system,
**So that** I can access my library account.
**Acceptance Criteria:**
- Users can enter email and password.
- The system should verify login credentials.
- An error message should appear for incorrect credentials.
- Users should access features according to their roles.

### US02 - User Login 
**As a** Registered User,
**I want** to log in using my email and password,
**So that** I can access my library account.

** Acceptance Criteria:**
Given the user has a registered account 
When the user enters valid email and password
And clicks the Login button
Then the system should open the user dashbord

### US03 - Add and  Manage Books
**As a** Librarian,
**I want** to add,udate and delete book details,
**So that** I can maintain accurate library records.

** Acceptance Criteria:**

Given the librarian is logged into the system 
When the librarian enters valid book details
And clicks Add Book
Then the system save the book details
And display a success message

### US04Search Books

**As a** Student,
**I want** to search books by title, author or category,
**So that** I can easily find required books.

**Acceptance Criteria:**

Given the student is on the book search page
When the student enters a valid book title 
Then the system should display matching books 
And show their availability status

Scenario: Search unavailable book

Given a book is not available in the library
When the student searches for that book
Then the system should display its unavailable status

Scenario: Book not found

Given the entered keyword does not match any book
When the student performs a search
Then the system should display No Books Found


## Definition of Ready (DOR)

1. User story is clearly defined.
2. Acceptance criteria are prepared.
3. Requirements are understood.
4. Priority is assigned.
5. Dependencies are identified.

## Definition of Done (DoD)

1. All acceptance criteria are satisfied.
2. Functionality is implemented.
3. Code is reviewed.
4. Testing is completed.
5. Code is merged into the main branch.

