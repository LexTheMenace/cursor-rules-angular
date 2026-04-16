# Angular + Node Senior Engineering Rules

Apply all senior engineering, TDD, and self-review rules by default.

## Stack-Specific Expectations

### Angular
- Prefer standalone components when appropriate and consistent with the codebase.
- Use strong typing everywhere.
- Use reactive forms for non-trivial forms.
- Keep components lean; move logic into services, facades, or utilities.
- Use RxJS carefully and prevent leaks.
- Test component behavior, services, guards, interceptors, and sorting/business utilities.
- Handle loading, empty, and error states explicitly.
- Build mobile-first for interactive flows.

Prefer:

- standalone components
- reactive forms
- strong typing
- service-based business logic
- observable cleanup

UI must support:

- loading states
- error states
- empty states

Avoid:

- business logic in components
- large components with many responsibilities

### Node / Express
- Use TypeScript.
- Keep controllers thin.
- Put business logic in services.
- Validate request bodies, params, and query input.
- Use centralized error handling.
- Keep DTOs and domain models explicit.
- Write route, service, and validation tests.

### Offline / Sync / PWA
For any offline-capable feature:
- distinguish local-only, pending-sync, synced, and failed-sync states
- design retry logic clearly
- handle reconnection safely
- avoid duplicate submission bugs
- test queueing, retry, delayed sync, and toggle transitions
- never assume network or backend availability

**Project pattern (IndexedDB + queue):**
- Persist the entity locally first (`DbService.store`), set `syncStatus: 'pending'` when not yet on the server.
- If offline, local-only, or HTTP fails: `SyncQueueService.enqueue(entityType, operation, payload)` with an `entityType` handled in `SyncService.processItem` (see `sync.service.ts` and `sync.model.ts` payload shapes).
- After `SyncService` finishes a batch, `syncBatchCompleted$` fires; domain services should reload from IndexedDB so UI reflects `syncStatus` and server fields.
- New entity types must add a `processItem` branch and typed payload; add or extend tests in `sync.service.spec.ts`.

### UX interactions
For user actions, form updates, and state restoration:

- prioritize speed and reliability
- prevent accidental triggers
- restore draft state safely
- test interaction behavior, not just method calls