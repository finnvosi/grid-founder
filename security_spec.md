# Security Specification - FounderOS

## Data Invariants
1. **Relational Sync**: A note cannot exist without a valid project/course ID that belongs to the user.
2. **Identity Integrity**: All documents must have an `ownerId` that strictly matches the `request.auth.uid`.
3. **Temporal Integrity**: `createdAt` must be set via `request.time` on create, and `updatedAt` must be set via `request.time` on update.
4. **Immutability**: `ownerId` and `createdAt` cannot be modified after creation. `courseId` for notes and flashcards is also immutable.
5. **Privacy Isolation**: User PII (email, displayName) is strictly accessible only by the owner.

## The Dirty Dozen Payloads (Targeting Rejection)
1. **Identity Spoofing**: `create course { name: "Bio 101", ownerId: "ATTACKER_UID" }` as user "VICTIM_UID".
2. **Orphaned Write**: `create note { topic: "AI", courseId: "NON_EXISTENT_ID", ownerId: "USER_ID" }`.
3. **Update Gap**: `update user { onboardingComplete: true, isAdmin: true }` attempting to self-promote.
4. **Ghost Field Injection**: `create idea { title: "App", ownerId: "UID", extraField: "malicious" }`.
5. **Denial of Wallet**: `create note { topic: "A".repeat(1000000) }` (1MB topic string).
6. **Resource Poisoning**: `get course/../../illegal/path`.
7. **Bypassing Invariants**: `update note { content: "new", ownerId: "NEW_OWNER" }`.
8. **Stale Data Attack**: `update note { content: "old", updatedAt: "2020-01-01T00:00:00Z" }` (not using request.time).
9. **Query Scraping**: `list ideas where status == 'validated'` without filtering by `ownerId`.
10. **Terminal State Break**: `update idea { status: 'draft' }` when current status is `'active'` (assuming 'active' is terminal/locked).
11. **Path Variable Poisoning**: `get courses/VERY_LONG_ID_OR_ILLEGAL_CHARS`.
12. **PII Leak**: `get users/VICTIM_UID` as an authenticated but different user.

## Conflict Report Logic
| Feature | Identity Spoofing | State Shortcutting | Resource Poisoning |
| :--- | :--- | :--- | :--- |
| User Profile | blocked by ownerId == request.auth.uid | onboardingComplete requires fields | size() checks on major/university |
| Courses | blocked by ownerId verify | N/A | size() checks on name |
| Notes | blocked by ownerId verify | N/A | size() checks on topic/content |
| Ideas | blocked by ownerId verify | status transition checks | size() checks on title/problem |
| Flashcards | blocked by ownerId verify | N/A | size() checks on front/back |
| Reminders | blocked by ownerId verify | N/A | size() checks on title |
