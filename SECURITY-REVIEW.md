# Security Review

## Scope and limitations

This was a read-only, repository-level review of the project. `.gitignore` files were excluded. No application files were changed as part of the review. Deployed Firebase/Google Cloud settings, live response headers, and the running site were not inspected, so deployment-dependent risks below require verification.

## Findings

| # | Severity | File | Lines | Finding | Confidence |
|---|----------|------|-------|---------|------------|
| 1 | HIGH | [firestore.rules](./firestore.rules) | 4-25 | The checked-in rules scope access by authenticated UID, but setup requires manual publication. If deployed rules are stale or permissive, users' profiles, meals, recipes, and plans could be exposed or modified across accounts. | 9/10 |
| 2 | HIGH | [index.html](./index.html) | 3341-3343, 3462-3466 | Profile names are interpolated into `innerHTML`. If attacker-controlled profile data can reach another user's browser, this could become stored cross-site scripting. Exploitability depends on data access and deployed Firestore rules. | 8/10 |
| 3 | MEDIUM | [index.html](./index.html) | 8, 14 | Third-party scripts load from CDNs without Subresource Integrity; the Lucide URL uses the mutable `latest` version. A compromised source or release could execute code with the app's origin privileges. | 9/10 |
| 4 | MEDIUM | [LOCAL_SERVER_GUIDE.md](./LOCAL_SERVER_GUIDE.md) | 39, 49, 56, 68 | Optional LAN hosting uses HTTP. On an untrusted network, authenticated or sensitive sessions could be intercepted or modified. Actual use of this mode was not verified. | 9/10 |
| 5 | LOW | [FireBase_Note.txt](./FireBase_Note.txt) | 10 | A Firebase web API key is present in a project note. A web API key is public client configuration and does not by itself bypass Firestore rules, but an active key without suitable API/referrer restrictions may be misused. | 9/10 |

## Existing controls observed

- The repository's Firestore rules require authentication and scope records to the matching UID.
- [FIREBASE_SETUP.md](./FIREBASE_SETUP.md) instructs operators to publish these rules and restrict or replace previously published API keys.
- The checked-in page uses a placeholder Firebase API key, so cloud initialization is disabled in this copy.
- The page includes an HTML-escaping helper and uses safer text rendering in several places, but the profile-card rendering path does not use it.

## Prioritized hardening plan

1. **Verify deployed access controls:** Compare active Firestore rules with `firestore.rules`; test unauthenticated access and cross-account reads, writes, and deletes. Review the API key's status and Google Cloud restrictions.
2. **Remove the unsafe HTML sink:** Render profile data as text using DOM APIs, avoid interpolating identifiers into inline event handlers, and add regression coverage using hostile profile names.
3. **Reduce script supply-chain exposure:** Prefer reviewed, self-hosted and version-pinned scripts; use integrity hashes where feasible.
4. **Use HTTPS for sensitive sessions:** Do not use LAN HTTP hosting for cloud-signed-in or sensitive activity.
5. **Add browser security policy in stages:** Reduce inline scripts and event handlers, then deploy a restrictive Content Security Policy and validate Firebase and UI behavior.

## Validation not performed

No live deployment or Firebase project was accessed. The deployed Firestore rules, API-key restrictions, HTTPS behavior, and response security headers remain unverified. No dynamic penetration testing was performed.
