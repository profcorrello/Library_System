# Non-functional Requirements

## NFR-1: Performance

### NFR-1.1 API Response Times
- All API endpoints should respond within acceptable latency bounds
- Pagination support (skip/limit) enables efficient retrieval of large datasets

### NFR-1.2 Database Query Optimization
- Database queries use indexed fields for fast lookups:
  - Patron name and email indexed
  - Book title, author, and ISBN indexed
  - Patron type indexed for fine calculations

### NFR-1.3 Hold Queue Performance
- Hold queue ordering by creation timestamp enables efficient FIFO processing
- Expiry processing can handle bulk operations on multiple expired holds

## NFR-2: Security

### NFR-2.1 Data Persistence
- All patron, book, and transaction data is persisted in a SQL-based database (SQLAlchemy ORM)
- Unique constraints on email and ISBN prevent data duplication
- Foreign key relationships maintain referential integrity

### NFR-2.2 Input Validation
- System validates patron type against allowed values (Student, Staff, General)
- System validates fine amounts are non-negative
- System validates payment amounts do not exceed fine totals
- System validates ILL status transitions against defined state machine
- HTTPException is raised with appropriate status codes for validation failures

### NFR-2.3 State Machine Integrity
- ILL request status transitions are restricted to valid state paths
- Hold promotion and expiry operations maintain consistency of hold state
- Partner library validation prevents incomplete ILL requests

### NFR-2.4 Authentication Limitations
- Current implementation uses basic email identification (noted as out of scope for advanced auth)
- System relies on simple email uniqueness for patron identification

## NFR-3: Reliability

### NFR-3.1 Data Consistency
- Database transactions ensure atomic operations:
  - Fine payments update amount_paid and is_paid status consistently
  - Hold promotions update both is_active and available_since atomically
  - ILL status updates enforce state machine consistency

### NFR-3.2 Cascade Operations
- Patron deletion cascades to remove associated holds and fines
- Book deletion cascades to remove associated holds
- Referential integrity is maintained through ORM relationships

### NFR-3.3 Error Handling
- System provides descriptive error messages for invalid operations:
  - "Book not found" for non-existent book IDs
  - "Fine not found" for non-existent fine IDs
  - "Fine is already paid" for duplicate payment attempts
  - "Invalid patron type" for unsupported patron classifications
  - "Invalid status transition" for disallowed ILL state changes

### NFR-3.4 Hold Expiry Reliability
- Expiry process only affects promoted holds (available_since != NULL)
- Unpromoted holds are never expired (robustness against early expiration)
- Expiry process automatically promotes next hold in queue

## NFR-4: Maintainability

### NFR-4.1 Code Organization
- Separation of concerns with dedicated service modules:
  - `patron_service.py` - Patron operations
  - `fines_service.py` - Fine calculations and payments
  - `holds_service.py` - Hold queue management
  - `ill_service.py` - Inter-library loan management
  - `models.py` - SQLAlchemy ORM definitions
  - `schemas.py` - Pydantic request/response schemas
  - `main.py` - FastAPI application and endpoints

### NFR-4.2 Configuration Management
- Fine calculation parameters centralized in FINE_CONFIG dictionary
- Easy modification of rates, grace periods, and maximum fines
- Patron types and valid transitions are defined as constants

### NFR-4.3 Database Abstraction
- SQLAlchemy ORM provides database abstraction
- Configuration through `database.py` module
- Automatic table creation on application startup

## NFR-5: Scalability

### NFR-5.1 Local Deployment
- System is designed for local execution environment
- Can be extended to support production deployment with proper scaling considerations

### NFR-5.2 Pagination Support
- All list endpoints support skip/limit parameters
- Default limit of 100 items prevents data overload
- Enables efficient retrieval of large datasets

## NFR-6: Out-of-Scope Considerations

### NFR-6.1 Payment Processing
- Direct payment gateway integration (Stripe, PayPal) is not included
- System tracks payment amounts and status for manual processing

### NFR-6.2 User Authentication
- Advanced authentication mechanisms (OAuth, SSO, password hashing) are not implemented
- System uses basic email identification
- Suitable for internal/institutional use with trusted access controls

### NFR-6.3 Frontend Interface
- Project focuses exclusively on backend API
- No graphical user interface is provided
- API is designed for consumption by external frontend applications or clients

### NFR-6.4 Notification Delivery
- System identifies when notifications should be sent (hold promotions, fine accruals)
- Actual delivery mechanism (Email/SMS) is not implemented
- Placeholder notification logic present for future integration
