# Firestore Security Specification - KHMER Program Portal Management

## Data Invariants
- The application data is stored in a single document at `portal/data`.
- All writes must be performed by an authenticated user.
- The `students` field must always be an array of objects.
- `attendance` must always be a map.
- The `updatedAt` field must be updated on every write to allow for conflict detection/history tracking.

## The "Dirty Dozen" Payloads (Attack Vectors)
1. **Unauthenticated Entry**: Attempting to read or write without any Firebase Authentication.
2. **Identity Spoofing**: Attempting to write to `portal/data` with a bogus `updatedAt` in the future.
3. **Malicious ID**: Attempting to create a document with an extremely long or invalid character document ID.
4. **Shadow Fields**: Inserting hidden administrative fields into the `portal/data` document that aren't in the schema.
5. **Array Poisoning**: Replacing the `students` list with a large string or a number to crash the frontend.
6. **PiI Leak**: Attempting to read `portal/data` if it contains private staff information by a user who isn't staff.
7. **Resource Exhaustion**: Sending a payload with a 1MB string in one of the student fields.
8. **State Shortcutting**: Modifying `systemLocked` or `moduleLocks` without being an Admin.
9. **Orphaned Writes**: Creating data at a random path like `malicious/payload`.
10. **Admin Escalation**: Attempting to write to an `admins/` collection to gain privileges.
11. **Type Mismatch**: Sending a string for the `fontSize` setting instead of a number.
12. **Collection Scraping**: Attempting to list all documents in `portal/` to find backups or hidden data.

## Test Runner (Conceptual)
The following behaviors are enforced by `firestore.rules`:
- `match /{document=**}` is locked by default.
- `portal/data` requires `isSignedIn()`.
- `portal/data` write uses `isValidAppData()` to check:
    - `students` is a list.
    - `attendance` is a map.
    - Fields like `systemLocked` are boolean.
    - `updatedAt` is updated.
