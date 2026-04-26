# Security Specification for InvestAI

## 1. Data Invariants
- An investment must have a valid `userId` matching the authenticated user.
- A transaction must have a `userId` matching the authenticated user.
- Users cannot change their own `role` or `balance` directly.
- Admin access is strictly controlled via the `/admins` collection.
- Status fields (investment/transaction) can only be transitioned by admins.

## 2. The "Dirty Dozen" Payloads (Deny Test Cases)
1. **Identity Spoofing**: Create an investment with `userId` of another user.
2. **Privilege Escalation**: Update user document to set `role: 'admin'`.
3. **Balance Injection**: Update user document to increase `balance`.
4. **Shadow Field Attack**: Add `isVerified: true` to a transaction create payload.
5. **Orphaned Record**: Create an investment without a corresponding user (though difficult in rules, we check `exists`).
6. **Negative Investment**: Create an investment with `amount: -100`.
7. **Bypass Master Gate**: Attempt to `list` investments without a `userId` filter.
8. **PII Leak**: Attempt to `get` another user's profile document.
9. **State Shortcut**: Create an investment with `status: 'completed'`.
10. **ID Poisoning**: Use a 2KB string as a document ID for a transaction.
11. **Timestamp Spoofing**: Send a hardcoded `createdAt` string instead of server timestamp (Note: strict check needed).
12. **Admin Spoofing**: Authenticate and attempt to write to `/admins` collection.

## 3. Test Runner (Conceptual)
All the above payloads should return `PERMISSION_DENIED`.
