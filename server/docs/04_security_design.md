# Security Design

---

## 1. Threat Model

| Threat | Mitigation |
|--------|------------|
| Password theft | bcrypt hashing |
| Token hijacking | JWT expiration |
| Document tampering | SHA-256 hashing |
| Unauthorized access | Role-based access control |
| Replay attacks | Timestamped signatures |

---

## 2. Encryption Strategy

- Passwords → bcrypt hashing
- Documents → SHA-256 hash
- Sessions → JWT tokens
- Future upgrade → RSA digital signatures

---

## 3. Access Control Model

### User Role
- Upload documents
- Sign documents
- Verify signatures

### Admin Role
- View audit logs
- Manage users
- Monitor system activity

---

## 4. Security Principles
- Least privilege access
- Stateless authentication
- Data integrity validation
- Secure session handling