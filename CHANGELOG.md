
## 0.15.1 - 2026-12-11

### Documentation
- Add the feature work checkpoint pointer



## 0.15.0 - 2026-11-22

### Added
- Count non-GM connections against the session member limit
- Share one seat across a member's devices and cap devices per member


### Fixed
- Match grace seats by user as well as client id, and cover the connect-limit gaps
- Hide base_revision and applied_revision from non-GM viewers
- Keep a member's in-flight first connect from shielding itself from the member limit



## 0.14.0 - 2026-11-21

### Added
- Bound revocation with a separate re-check interval and fail closed on a failing store
- Close every stream of a denied or role-stripped user


### Fixed
- State the revocation bounds honestly and give each re-check read its own timeout
- Run a due re-check before each event write and cover the slow-client cases
- Count the drained notices deterministically and share one membership read
- Close the notice worker's done channel under the lock
- Start the auth consumer only after the hub exists and refuse one with no evictor



## 0.13.0 - 2026-11-20

### Added
- Addressed notifications and per-session preferences
- Publish addressed notices to the bus per addressee
- User-level stream for addressed notifications


### Fixed
- Validate the session id before it reaches a preference query
- Deliver notices off the request path and cover the isolation cases
- Make closing the notice worker final and bound its store reads
- Share the mute lookup with the bus and publish only to current members



## 0.12.0 - 2026-11-20

### Added
- Publish encounter events to INITIATIVE_EVENTS on NATS
- Cut off in-flight requests when their credential ends


### Fixed
- Drain the publisher on close and test the observer envelope
- Run the reconciler CronJob under PodSecurity restricted

## 0.11.0 - 2026-11-20

### Added
- Report database health to the readiness probe


### Fixed
- Retry the API's database, index and NATS start-up
- Bound the database and every request with timeouts
- Fail closed on the credential path only, and harden the retry
- Keep the credential consumer alive and check retention on every reconnect
- Keep one startupProbe
- Guard reconnect before bind, recheck retention while catching up, pace consumer rebuilds
- Make Consumer.Stop idempotent
- Append driver timeouts to the raw URI and test the deadline through the middleware
- Keep the readiness probe on /status/ping and report health without driver detail
- Set ndots 2 on API and reconciler pods
- Close event streams with 1001 before the server shuts down
- Make Drain wait on live stream handlers



## 0.10.0 - 2026-11-19

### Added
- Add Open/Grant subscriptions and cross-pod fan-out
- Add stream tickets and the WebSocket endpoint
- Cap concurrent event streams per user and per pod


### Fixed
- Keep the fan-out resume position and end streams after a gap
- Drain evictions on stop and close pending subscriptions under the lock
- Apply the review of the stream endpoint
- Redact every ticket form and test the real middleware chain
- Apply the review of stream seats and caps
- Retry the database connection at startup
- Peek the ticket first and take the seat after authorizing
- Retry reads that fail to open a connection
- Retry transient failures with backoffLimit 2
- Request sweetrpg-dev-tls in the initiative namespace



## 0.9.0 - 2026-11-18

### Added
- Emit one event per committed encounter change
- Order non-GM events by view tag and drop changes they cannot see
- Enforce the session member limit when approving a member


### Fixed
- Clamp the member limit at zero and keep one default maximum
- Apply the review of the event emitter



## 0.8.0 - 2026-11-17

### Added
- Create an encounter in a session, with a GM-controlled co-GM setting


### Fixed
- Gate co-GM encounter creation on the GM's recorded entitlements
- Report a failed retract of an over-limit session encounter



## 0.7.0 - 2026-11-17

### Added
- Assign combatant controllers within a session
- Player change requests with approval
- Deleting a session makes its encounters the GM's private encounters


### Fixed
- Fail closed on pre-admission scrubs and page the scrub
- Fail closed when the pending-request lookup errors
- Make change request conditions a delta and harden approval
- Make approval resumable and validate only changed keys
- Validate the encounter id in change request queries
- Settle approval claims after a disconnect and cancel approving requests
- Report a failed end-session on delete and bound the request sweep



## 0.6.0 - 2026-11-17

### Added
- Role-aware encounter views and read routes (7.6, REST half of 7.14)
- REST routes for rosters and characters with list conventions and limits
- Keep the owner path to private encounters; typed health errors
- REST routes for encounters, combatants, turn actions, reset and roster transfers
- Record owner limits so integration credentials enforce them without a user bearer
- Strict body decoding, body cap, rendered projection, strict filters
- Bound sizes and names, check themes, exclude session encounters from counts, harden route tests
- Read-only game-systems resource
- Serve and test the game-systems resource


### Fixed
- Keep session encounters out of the ref lookup and refuse caller-set session ids
- Expire recorded owner limits and write each key atomically
- Fail closed on a gated get and cover the credential path



## 0.5.0 - 2026-11-15

### Added
- Back off exponentially after failed Auth0 token requests


### Fixed
- Keep the cached token during Auth0 backoff and record failures atomically



## 0.4.0 - 2026-11-14

### Added
- Remove live sessions that have no GM
- Cap GM-less removals at 10 per pass and document the reaper
- Authenticate as an Auth0 machine-to-machine client with a Redis token cache


### Fixed
- Drop membership records before soft-deleting a GM-less session
- Use the partial members index, cap removals exactly, and skip young sessions
- Filter SessionsWithGM on live so it uses the partial index
- Bound Auth0 token use on a persistent 401 and harden the token client
- Fail closed before Auth0 when Redis cannot take writes



## 0.3.0 - 2026-11-14

### Added
- Require an OpenFGA decision for session data
- Mint IDs and write membership tuples through auth-api
- Read tuples before members, collect orphan mints, alert on stall


### Fixed
- Enforce each call's relation and gate joins on a resolved invite
- Stop promoting the owner-scoped repository
- End the session first on delete, keep Open retry-safe, finish revocations
- Validate mint ids, bound paging, fail on lookup errors, reserve GC time
- Answer 500 when auth-api rejects a request as malformed
- Stop the tuple pass once its time is spent



## 0.2.1 - 2026-11-13

### Fixed
- Omit empty $and from unfiltered queries



## 0.2.0 - 2026-11-13

### Added
- Administrator list and permanent delete with audit
- Add Pathfinder 2e, Shadow of the Demon Lord, Shadow of the Weird Wizard, Twilight 2000 4e
- Add the tor2e Foundry alias to The One Ring
- Sessions, membership, invites, join requests, blocks and roles
- Session count limit, inactive sessions, and recorded owner limits
- Per-client rate limiting with each integration credential as its own client
- English strings for every tracker field label
- Check-relation client with a short positive decision cache
- Rebuild OpenFGA session tuples from memberships
- Enable the OpenFGA tuple reconciler in dev


### Changed
- Admin list uses the owner-scoped query for one owner


### Fixed
- Validate the admin owner filter as a plain user id
- Return stored audit entry on retry, page deletions, flag incomplete deletes
- Default newest-first sort for an owner's admin list
- Bound Twilight 2000 stress by a capacity, rename the pf2e family
- Keep null timestamps null in the HTTP error fixture
- Let a user re-request after an approval that never added them
- Soft-delete membership, invite, request and block records
- Data layer takes the caller and hides removed members from List
- Do not record a stale entitlement as a fresh owner read
- Key the rate limiter on a verified credential or the IP, never a caller header
- Validate owner and actor ids in every Owned method
- Answer shared-middleware errors in the typed error shape
- Per-system labels for Shadowrun 5e and Genesys damage tracks
- Point the reconciler ExternalSecret at /sweetrpg/initiative/api/reconciler



## 0.1.0 - 2026-11-12


## 0.1.0 - 2026-11-12

### Added
- Add Go service skeleton with config, logging, tracing and status
- Add bearer-token auth middleware on a protected route group
- Add collections, models and indexes for rosters, themes, systems, credentials
- Add owner-scoped repository with audit fields and revision compare-and-set
- Push filter, sort, projection, limit and cursor into the query layer
- Add idempotent game-system seed loader with the six tracker families
- Add encounters collection with owner-scoped access
- Add roster and character rules with roster/encounter transfer
- Add encounter and combatant rules, status transitions, and reset
- Add ordering and tie-break engine, turn advance, and condition expiry
- Bind flag fields to 0/1, fall back to No System, check only changed health
- Replace the template manifests with the dev deployment
- Add entitlement client with TTL cache and fail-closed/open policy
- Add theme CRUD with entitlement slot limit and read-only packaged themes
- Add read-only entitlements endpoint with usage counts
- Integration credentials with scoped auth and external_refs lookup
- Revoke an owner's integration credentials on auth deny or role removal
- Admin endpoint to reopen credentials after a retention-gap close
- Inactive state for items beyond a reduced limit
- Lock encounters that use a gated system without the entitlement
- Set NATS_URL for dev overlay
- Wire initiative-api NATS user


### Documentation
- Add coverage badge


### Fixed
- Use ClusterIP instead of LoadBalancer for api Service (#1)
- Restrict updatable fields, version soft deletes, and close race and test gaps
- Map unique-index rejections to ErrConflict and retry concurrent system inserts
- Scope ErrConflict to the theme slot and surface non-not-found read errors
- Validate encounters and keep combat state out of Update
- Create encounters as fresh drafts and reject duplicate combatant IDs
- Return 403 for other owners' roster edits and test map aliasing
- Classify reset misses, validate combatant health, clear queue on reset
- Validate combat state in SetState and merge partial health patches
- Start the next round when the removed current combatant was last
- Check health on a settings-only game system switch
- Require a defined game system when choosing one
- Order No System encounters by initiative only
- Bound stale values served under FailOpen
- Satisfy errcheck and staticcheck
- Accept only ObjectID-form record IDs in query filters
- Look up external_refs by a derived key
- Revoke on a deny only when it names initiative-api
- Build with Go 1.26.10 base image


# Changelog

## [Unreleased]

- Replace the Python scaffold with a Go service skeleton: config validation, logging with
  correlation IDs, tracing, `/status/ping` and `/status/health`.
- Add CI, release, dependabot, community docs, and ADR scaffolding per `repo-setup-standard`.
