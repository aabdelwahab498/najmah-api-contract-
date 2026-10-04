# Production Runtime Exceptions & Architectural Invariants

This document outlines constraints and exceptions related to the Najmah AI Story Platform API contract.

## PRODUCTION RUNTIME CONTRACT

- story-images is PRIVATE.
- story-audio is PRIVATE.
- story-music remains PUBLIC.
- video-thumbnails remains PUBLIC.
- Owner story images are delivered through signed URLs.
- Owner story audio is delivered through signed URLs.
- Audio signed URL TTL is 3600 seconds.
- Cross-user access to another user's narration is denied.
- Existing PDF / ZIP / MP3 export flows use authorized/signed media delivery where applicable.
- The production VPS runtime contains tested hotfixes that may be ahead of the local TypeScript source repository.

## Worker Authentication

Production worker request context/JWT propagation is used for authenticated operations.
