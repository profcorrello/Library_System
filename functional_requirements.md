# Functional Requirements

## FR-1: Patron Management

### FR-1.1 Patron Registration
- Users can create new patron profiles with name, email, and patron type
- Patron types include: Student, Staff, and General
- Email addresses must be unique in the system
- Endpoint: `POST /patrons/`

### FR-1.2 Patron Retrieval
- System supports retrieving individual patron information
- System supports listing all patrons with pagination (skip/limit parameters)
- Endpoint: `GET /patrons/`

### FR-1.3 Patron Type Privileges
- Different patron types have different fine rates:
  - Staff: No fines charged ($0.00 for all item types)
  - Student: Reduced fine rates
  - General: Standard fine rates

## FR-2: Book Inventory Management

### FR-2.1 Book Tracking
- Books are cataloged with title, author, and ISBN
- ISBN values must be unique in the system
- Endpoint for book creation and management available via database models

### FR-2.2 Status Tracking
- Books have dynamic status values: Available, Checked Out, or Lost
- Status updates reflect real-time availability of items

### FR-2.3 Item Type Categorization
- Books can be categorized as different item types: Books, DVDs, Reference Materials
- Item type affects fine calculation logic

## FR-3: Hold Queue Management

### FR-3.1 Hold Placement
- Patrons can place holds on books that are not available
- System prevents holds on available books (must checkout instead)
- System prevents duplicate active holds for the same patron on the same book
- Endpoint: `POST /holds/`

### FR-3.2 FIFO Queue System
- Holds are tracked in first-in-first-out (FIFO) order based on creation timestamp
- Endpoint: `GET /books/{book_id}/holds` returns holds ordered by creation date

### FR-3.3 Automatic Hold Expiry
- Unclaimed holds automatically expire after 5 days
- Expiry only applies to promoted holds (holds that have been made available)
- System deactivates expired holds and promotes the next patron in queue
- Implementation: `process_hold_expiry()` function with 5-day default threshold

### FR-3.4 Hold Promotion
- When a book becomes available, the system automatically promotes the next active hold in queue
- Promoted holds are marked with an `available_since` timestamp
- System triggers a placeholder notification mechanism when hold is promoted
- Endpoint: `/books/{book_id}/return` triggers promotion logic

### FR-3.5 Hold Information Retrieval
- Patrons and staff can view all active holds for a specific book
- Hold status includes: hold ID, patron ID, book ID, creation date, active status, and availability timestamp

## FR-4: Fine Management

### FR-4.1 Automated Fine Calculation
- System calculates fines based on:
  - Days overdue
  - Patron type (affects rate)
  - Item type (affects rate)
- Fine rates are configurable:
  - General patrons: Book ($0.50/day), DVD ($1.00/day), Reference ($5.00/day)
  - Student patrons: Book ($0.10/day), DVD ($0.50/day), Reference ($1.00/day)
  - Staff patrons: No fines ($0.00/day for all types)

### FR-4.2 Grace Period
- Default grace period of 1 day before fines accrue
- No fines charged if item is returned within grace period

### FR-4.3 Fine Caps
- Maximum fine per item is capped at $20.00
- Calculated fine cannot exceed this cap regardless of days overdue

### FR-4.4 Fine Creation
- Fines are created with patron ID, amount, and reason
- System tracks fine creation timestamp
- Endpoint: `POST /fines/`

### FR-4.5 Fine Payment Processing
- Patrons can make partial or full payments toward fines
- System tracks amount paid separately from total fine amount
- Full payment marks fine as paid and records payment date
- Payment cannot exceed the fine amount
- System prevents payment of already-paid fines
- Endpoint: `POST /fines/{fine_id}/pay`

### FR-4.6 Fine Tracking
- System tracks fine reason and payment status (Paid/Unpaid)
- Patrons can view all fines associated with their account
- Endpoint: `GET /patrons/{patron_id}/fines`

## FR-5: Inter-Library Loans (ILL)

### FR-5.1 ILL Request Creation
- Patrons can request books via inter-library loans with title, author, and patron ID
- Initial request status is set to "Draft"
- Endpoint: `POST /ill/requests/`

### FR-5.2 ILL Request Status Lifecycle
- Status transitions follow a defined workflow:
  - Draft → Submitted → In Transit → Received → Checked Out → Returned
- System validates status transitions and prevents invalid transitions
- Partner library must be assigned before submission
- Implementation: `update_ill_status()` function with validation

### FR-5.3 Partner Library Management
- Partner libraries are tracked with name, contact email, and shipping address
- Partner library assignment is required before ILL request submission
- Partner library ID can be associated with ILL requests

### FR-5.4 ILL Request Retrieval
- System supports retrieving all ILL requests with pagination
- Endpoint: `GET /ill/requests/` with skip/limit parameters

## FR-6: API Service Architecture

### FR-6.1 RESTful API Design
- All functionality is exposed through a RESTful API built with FastAPI
- Standard HTTP methods (GET, POST) are used for resource operations
- Responses include appropriate status codes and error details

### FR-6.2 Root Endpoint
- Welcome message available at `GET /` to verify API is running
