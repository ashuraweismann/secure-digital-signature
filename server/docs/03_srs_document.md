# Software Requirements Specification (SRS)

---

## 1. Functional Requirements

### 1.1 User Management
- User registration
- User login/logout
- Role-based access (User / Admin)

---

### 1.2 Document Management
- Upload documents (PDF, DOCX)
- Download documents
- Track document versions

---

### 1.3 Digital Signature System
- Generate digital signatures
- Verify signatures
- Detect document tampering

---

### 1.4 Audit System
- Log all system activities
- Track timestamps and user actions
- Optional IP logging

---

## 2. Non-Functional Requirements

### Security
- Password hashing using bcrypt
- JWT-based authentication
- Encrypted sensitive data

### Performance
- API response time < 300ms (basic operations)
- Support multiple concurrent users

### Scalability
- Stateless backend design
- Cloud-ready architecture

### Reliability
- Data integrity verification using hashing
- Backup-ready database structure

---

## 3. Constraints
- Must use free-tier services only
- No paid APIs allowed
- Must be deployable locally and in cloud environments