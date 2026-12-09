# Security Specification — Lost & Found Registry (`/lost_items/{itemId}`)

## 1. Data Invariants
1. Every `/lost_items/{itemId}` document belongs strictly to the authenticated, email-verified user (`ownerId == request.auth.uid`).
2. Newly created items must start in `status == "보관중"`, must not include `returnedAt`, and must set `createdAt` and `updatedAt` to `request.time`.
3. Only the owner may read (`get` / `list`), update, or delete their own items. List queries are enforced server-side via `resource.data.ownerId == request.auth.uid`.
4. Items can transition only from `"보관중"` to `"반환완료"` via the `markReturned` action (`affectedKeys().hasOnly(['status', 'updatedAt', 'returnedAt'])`).
5. Once `status == "반환완료"` (terminal state), no further updates are permitted.
6. All string fields enforce strict `.size()` bounds matching `firebase-blueprint.json` (`itemName <= 100`, `category <= 50`, `foundLocation <= 120`, `itemId <= 128` matching `^[a-zA-Z0-9_\-]+$`).

## 2. Dirty Dozen Payloads (Expected: `PERMISSION_DENIED`)
1. **Unauthenticated Create**: Create `/lost_items/item1` with `auth == null`.
2. **Unverified Email Create**: Create `/lost_items/item1` with `email_verified: false`.
3. **Identity Spoofing on Create**: Create with `ownerId: "other-user-uid"`.
4. **Ghost / Shadow Field on Create**: Create with extra field `isAdmin: true`.
5. **Invalid Initial Status**: Create with `status: "반환완료"` instead of `"보관중"`.
6. **Client-Forged Timestamp**: Create with `createdAt: Timestamp(2020-01-01)`.
7. **Oversized Item Name (Resource Poisoning)**: Create with `itemName` of length 101+ characters.
8. **Invalid Document ID**: Create at `/lost_items/bad$id!with*chars`.
9. **Unauthorized List Query**: `list` `/lost_items` without filtering by `ownerId == request.auth.uid`.
10. **Cross-User Update**: User B attempts `markReturned` on User A's item.
11. **Terminal State Bypass / Reversal**: Update an item whose existing `status` is `"반환완료"` back to `"보관중"`.
12. **Shadow Update / Immutable Field Tampering**: Update `itemName`, `ownerId`, or `createdAt` during `markReturned`.
