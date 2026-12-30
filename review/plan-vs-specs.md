# Plan versus specifications review: symurg

Read-only review of `docs/build/` against `docs/specs/`, done on 2026-12-30 at commit ccfe2b1.
Every location is `file:line` under `docs/` at that commit.
Every requirement was read in the specification, then in the card that claims it, and every finding was re-read in both places.

## 1. Findings, most serious first

### Blocker 1: the web app registration route skips the web push endpoint checks (M2-S1-T08; PSH-19, PSH-20, PSH-31, PSH-32, WEB-23). Verified defect.

- Specification: `specs/push/push-notifications.md:250` "The gateway must reject a web push subscription whose endpoint host is not in the configured allowlist." The same file at lines 251, 255 and 256 adds the private, loopback or link-local address, the `https` scheme and the IP-host rules. `specs/web-app/web-app.md:257` (WEB-23) "Start the gateway with an empty endpoint allowlist. … Make sure that the page shows `The registration failed. Try again.` and the control `Enable notifications`."
- Plan: `build/m2-web-app/sprint-01.md:405` gives `registrationRoute(sessions: SigninSessions, devices: Devices, checkSubscription: (value: unknown) => Outcome<Subscription>, config: Config): Route[]`, and line 413 "The route registers a notifier for the account of the sign-in session with the device identifier, the platform `webpush` and the subscription as the token. It answers status 201 for a new device and status 200 for a known device." Only `checkSubscription` is passed. The endpoint check exists on the other path: `build/m1-gateway/sprint-05.md:203` "a registration with the platform `webpush` checks the subscription and the endpoint through the checks of the device".
- Why it matters: the web app is the only Web Push client in the product, so in practice PSH-19, PSH-20, PSH-31 and PSH-32 are never enforced at registration. The route answers 201 where the specification requires 400, and WEB-23's pass condition cannot hold.

### Blocker 2: the page has no defined way to learn that it has a sign-in session, and the `Sign in` control has no action (M2-S1-T02; WEB-10, WEB-11, WEB-38). Verified defect.

- Specification: `specs/web-app/web-app.md:118` gives the `signin` state the condition "The gateway has no sign-in session for the page." Line 77: "The page sends the person to `/auth/login`, and the gateway redirects to the authorization endpoint of the issuer."
- Plan: `build/m2-web-app/sprint-01.md:98` lists `signin` among the rows the page evaluates and shows "the control of the row: … `Sign in` for `signin`", but no step says where the session state comes from. Line 126 forbids the only remaining option: "The page sends no request besides the registration of the service worker and the VAPID public key before a tap." The page is static (`build/m2-web-app/sprint-01.md` card M2-S1-T06 step 2: "The path `/` serves `index.html`"), the cookie is `HttpOnly`, and no card defines a session probe. No card says what a tap on `Sign in` does; M2-S1-T03 wires only `Enable notifications`.
- Why it matters: the page cannot decide between `signin`, `denied` and `ready` before a tap, so three of the seven states of table 2 are unreachable as specified, and the sign-in entry point is missing. The specification itself says nothing about how the page learns that it has a sign-in session.

### Should fix 3: the 202 answer of a publish request uses different field names (M1-S4-T06; MSG-9, MSG-11). Verified defect.

- Specification: `specs/messaging/messaging.md:329` (MSG-9) "status 202 and a JSON object with the keys `id` and `sequence`"; line 349 (MSG-11) "the second answer has status 202 and the same `id`".
- Plan: `build/m1-gateway/sprint-04.md:314` "answers status 202 with the keys `message_id` and `sequence`", and the test at line 321 asserts the same.

### Should fix 4: the `event` frame uses different field names (M1-S4-T08; MSG-21). Verified defect.

- Specification: `specs/messaging/messaging.md:368` (MSG-21) "the `event` frame has the keys `id`, `from`, `topic`, `sequence`, `message` and `expires_at`".
- Plan: `build/m1-gateway/sprint-04.md:454` "the `event` frame of a message has the keys `group_id`, `number`, `kind`, `epoch`, `sender`, `message_id`, `topic`, `sequence`, `message` and `expires_at`"; the test at line 465 asserts `message_id` and `sender`.
- The plan's frame is the more complete one: it carries the group identifier and the event number that a receipt needs and that the specification's frame lacks (see specs-internal S2).

### Should fix 5: a rejected commit is answered with an `error` frame, not with `commit_result` (M1-S3-T08, M1-S3-T11; ENC-36, ENC-50 to ENC-61, ENC-83). Verified defect.

- Specification: `specs/connection/connection.md:162` "`commit_result` | gateway to member | It accepts or rejects a commit." Ten verification rows say so, for example `specs/encryption/end-to-end-encryption.md:324` (ENC-50) "the second `commit_result` frame has the code `conflict`" and line 326 (ENC-52) "the `commit_result` frame has the code `forbidden`". ENC-51 (line 325) expects an `error` frame with `not_found` for a commit whose group identifier is unknown.
- Plan: `build/m1-gateway/sprint-03.md:409` "A failure answers an `error` frame: `bad_request` for the format and the proposals, `forbidden` for the sender and the member, …"; line 548 repeats it for a broken group. `commit_result` is sent only on acceptance (line 413). No test covers the shape of a rejection.

### Should fix 6: the error codes of `create_group` contradict the specification and each other (M1-S3-T04, M1-S3-T05; ENC-42, ENC-44). Verified defect.

- Specification: `specs/encryption/end-to-end-encryption.md:316` (ENC-42) "the first answer has the code `bad_request` and the second answer has the code `conflict`"; line 318 (ENC-44) "an `error` frame with the code `forbidden`".
- Plan: `build/m1-gateway/sprint-03.md:221` "A failure of `create` answers an `error` frame with the code `bad_request` and the status 400"; the tests at line 230 (identifier in use, `bad_request`) and line 269 (creator not permitted, `bad_request`).
- The two card tests cannot both hold for the specification's own ENC-42 scenario, because a frame that reuses an existing group's identifier is also a second group for the same purpose, which M1-S3-T05 answers with `conflict`.

### Should fix 7: no status is defined for the application message checks (M1-S4-T12; ENC-7, ENC-74, ENC-76, PSH-26). Verified defect.

- Specification: `specs/encryption/end-to-end-encryption.md:348` (ENC-7) "the gateway answers with status 413"; line 351 (ENC-76) "an `error` frame with the code `forbidden`"; `specs/push/push-notifications.md:344` (PSH-26) "the gateway answers with status 400".
- Plan: `build/m1-gateway/sprint-04.md:642` adds the reasons `format`, `size`, `group`, `epoch`, `sender` and `display_text` inside `acceptMessage`, but the only status table is line 312: "`publishStatus` gives 400 for the format and the lifetime, 403 for the member, 404 for a recipient without a device, and 409 for the group and the epoch", extended at lines 361, 409 and 553. None of the six new reasons appears. The tests at lines 648 to 653 assert reasons only.

### Should fix 8: an expired message can still produce a push notification (M1-S4-T09, M1-S5-T01, M1-S5-T06; MSG-19). Verified defect.

- Specification: `specs/messaging/messaging.md:285` (MSG-19) "The gateway must not send a push notification for an expired message."; line 366 "Advance the clock by 2 seconds. Make sure that the gateway sends no push notification."
- Plan: `build/m1-gateway/sprint-04.md:506` "the sweep of the messages removes the pending events and the push requests of the expired messages", but at that point the push implementation is a no-op (line 503) and the interface has no removal method. The real sender (`build/m1-gateway/sprint-05.md:50`, 64, 65) keeps "the newest request for each device and topic" and sends it with a time to live that "is never below 0"; the test at line 302 expects "an expired message gives `TTL: 0`".
- Once the real sender exists, a request that was queued before the message expired is sent, which MSG-19 forbids. The MSG-19 test in M1-S4 passes trivially against the no-op.

### Should fix 9: `ENC-69` measures the age of the registration, not the absence of sessions (M1-S2-T01, M1-S2-T02, M1-S3-T10; ENC-69). Verified defect.

- Specification: `specs/encryption/end-to-end-encryption.md:252` (ENC-69) "If a client device has no session for 30 days, the gateway must add it to the removals of its groups."
- Plan: `build/m1-gateway/sprint-03.md:503` "a client device whose `lastSeenAt` is more than `idleDays` days old". `lastSeenAt` is set only by `touch` (`build/m1-gateway/sprint-02.md:115`), and no card in any sprint calls `touch` (it appears only in the interface at line 50 and in that sentence).
- A device that opens a session every day is still marked for removal 30 days after it registered.

### Should fix 10: the 403 for a revoked account is not specified on the routes that need it (M1-S1-T10, M1-S2-T01, M1-S3-T02, M1-S3-T03, M1-S4-T01, M1-S4-T06, M2-S1-T08; SEC-26, SEC-27). Verified defect.

- Specification: `specs/security/security-controls.md:167` (SEC-26) "The gateway must not accept a session, a device registration, a key package or a grant for a revoked account."; line 213 "Register a device for `a1`, publish a key package for `a1` and set a grant for `a1` with a token of `a1`. Make sure that each request gets status 403."; line 214 (SEC-27) "Send a publish request with a token of `a1` … Make sure that both requests get status 403."
- Plan: `build/m1-gateway/sprint-01.md:503` gives `authenticateRequest` the reason `revoked` and makes `authStatus` return 403, and line 528 says the later cards "use the same check of the request". But the routes state their own mapping: `build/m1-gateway/sprint-02.md:67` "A request without a valid connection token gets status 401", `build/m1-gateway/sprint-03.md:169` the same for both key package paths, `build/m1-gateway/sprint-04.md:60` "A request without a valid credential gets status 401", `build/m1-gateway/sprint-04.md:314` the same for publish. The web app registration route (M2-S1-T08) receives no revocations at all. The only SEC-26 test (`build/m1-gateway/sprint-01.md:513`) runs against `/test/whoami`.

### Should fix 11: `ENC-32` answers 400 where the specification requires 409 (M1-S3-T02). Verified defect.

- Specification: `specs/encryption/end-to-end-encryption.md:300` (ENC-32) "Make sure that the gateway answers with status 409."
- Plan: `build/m1-gateway/sprint-03.md:124` "status 400 for an invalid key package, status 409 for a full pool". The reason `key` from `checkKeyPackage` is an invalid key package, and step 7 of the same card applies the same 400 to a device registration. No test asserts the status.

### Should fix 12: the `ENC-38` test cannot pass as written (M1-S3-T02). Verified defect.

- Specification: `specs/encryption/end-to-end-encryption.md:306` (ENC-38) "Request key packages 61 times in one minute with one token. Make sure that the 61st request gets status 429."
- Plan: `build/m1-gateway/sprint-03.md:137` "60 requests for key packages in one minute are accepted and the next one gets status 429." The only route that exists in this card is `POST /v1/services/{service}/key-packages` (step 5), and the pool holds at most five available key packages (ENC-34, step 2), so the sixth and later requests get 409. The specification's procedure reads the directory, which this card does not yet have.

### Should fix 13: the periodic sweeps are not wired into the gateway (M1-S2-T04, M1-S3-T02, M1-S3-T09, M1-S3-T10, M1-S4-T05, M1-S4-T07, M1-S5-T03). Verified defect.

- Plan: seven modules expose a `sweep`: the nonce store (`build/m1-gateway/sprint-01.md:400`), the rate limiter and the sessions (`build/m1-gateway/sprint-02.md:150`, 204), the key packages (`build/m1-gateway/sprint-03.md:122`), the group events (`build/m1-gateway/sprint-03.md:460`), the messages (`build/m1-gateway/sprint-04.md:261`), the idempotency keys (`build/m1-gateway/sprint-04.md:407`) and the push sender (`build/m1-gateway/sprint-05.md:178`, "the gateway calls `sweep`"). The gateway's own `sweep` is defined in `build/m1-gateway/sprint-02.md:206` and `:219` for the sessions, and the only later wiring step is `build/m1-gateway/sprint-03.md:507`, which covers the group sync alone.
- Message expiry (MSG-18, MSG-19), idempotency expiry (MSG-13), commit removal (ENC-82), key package expiry (ENC-39), push retries (PSH-16 to PSH-18) and nonce and rate-limit windows depend on those sweeps running. The tests call them directly, so nothing fails when the runtime never calls them.

### Should fix 14: two metrics of table 1 are never updated (M1-S1-T11 and later; OPS-7). Verified defect.

- Specification: `specs/operations/service-operations.md:72` "`messages_expired_total` | counter | The number of pending events that expired." and line 79 "`key_packages_available` | gauge | The number of key packages in the state `available`."; line 120 (OPS-7).
- Plan: `build/m1-gateway/sprint-01.md:547` registers the twelve metrics, and no card in any sprint increments `messages_expired_total` or sets `key_packages_available`. The message sweep at `build/m1-gateway/sprint-04.md:261` returns the expired messages without touching the registry.

### Minor 15: key package tests assert pool state instead of the requirement's observable result (M1-S3-T02; ENC-35, ENC-36, ENC-37). Verified defect.

- Specification: `specs/encryption/end-to-end-encryption.md:303` to 305 read the directory twice (ENC-35) and send a commit (ENC-36, ENC-37).
- Plan: `build/m1-gateway/sprint-03.md:134` to 136 assert `take`, `markUsed` and the stored state. No test sends a commit that adds a key package the committer has not taken, so ENC-36's pass condition (reject the commit) is never exercised, and the same holds for ENC-37.

### Minor 16: thin verification in a few cards. Verified defect.

- PSH-43: the specification has one trial per row of table 2 (`specs/push/push-notifications.md:346`); the plan tests two answers (`build/m1-gateway/sprint-05.md:305`, 306) and omits 2xx, 400, 401, 403, 405, 413 and the "another status" row.
- PSH-40: four trials in the specification (`specs/push/push-notifications.md:340`); the plan tests the subject only (`build/m1-gateway/sprint-05.md:215`) and states no rule for the public and private key.
- CON-47: the specification lists four claims (`specs/connection/connection.md:220`); the plan tests `htm`, `htu` and `iat` but not `ath` (M1-S1-T08).
- OPS-14: the specification restarts with a pending event (`specs/operations/service-operations.md` verification); the plan restarts a group at epoch 0 only (M1-S3-T04) and round-trips a store record (M1-S1-T04).
- ENC-82: the "or has been removed" branch is not tested (M1-S3-T09).

### Minor 17: `sessions_rejected_total` counts less than its definition (M1-S2-T05). Verified defect.

- Specification: `specs/operations/service-operations.md:69` "The number of sessions that the gateway closed with a code of the 4xxx range."
- Plan: `build/m1-gateway/sprint-02.md:266` increases it on a rejected authentication only, so closes with 4400, 4408, 4413 and 4429 are not counted.

### Minor 18: structural deviations from the yardstick. Verified defect.

- `build/m1-gateway/sprint-04.md:300` uses `PublishExtras` in the signature of `createPublisher` and `acceptMessage`, but the type is first given by the later card M1-S4-T07 (line 398).
- `build/m1-gateway/sprint-03.md:111` gives `DeviceChecks` (subscription and endpoint checks) two sprints before its implementation (M1-S5-T04), and M1-S3-T02 step 8 wires the routes without saying what supplies it.
- Most cards show `Uses: none` although they use names given in earlier sprints, for example M1-S2-T01 uses `AuthDeps`, `Route`, `Store` and `Clock` from M1-S1.

### Judgement calls

- **PSH-16 and PSH-17 (M1-S5-T03).** The specification itself disagrees: `specs/push/push-notifications.md:244` "must stop after five attempts", line 318 "six push notifications in total". The plan repeats both readings (`build/m1-gateway/sprint-05.md:163` five retries at 1, 2, 4, 8 and 16 seconds; line 164 "no sixth attempt is made"). Decide whether an "attempt" is a send or a retry and make both the requirement and the card say the same.
- **Idempotency (M1-S4-T07).** `build/m1-gateway/sprint-04.md:431` "The hash covers the application message and the topic", so a repeat with the same message on another topic gets 409, where MSG-11 (`specs/messaging/messaging.md:262`) says the first identifier. Sensible, but a deviation.
- **Proof binding (M1-S1-T08).** `build/m1-gateway/sprint-01.md:404` answers 403 when the proof key does not match `cnf.jkt`; CON-49 (`specs/connection/connection.md:222`) says 401 for "a request without a valid proof of possession". The 403 is invented.
- **Configuration (M1-S1-T02).** `build/m1-gateway/sprint-01.md:106` "stops at the first missing or invalid setting"; OPS-3 (`specs/operations/service-operations.md:107`) says "the name of each setting". One name or all names needs a decision.
- **Issuer refresh (M1-S1-T06).** `build/m1-gateway/sprint-01.md:299` refreshes on the next token after an hour, not at least every hour as CON-33 (`specs/connection/connection.md:200`) and OPS-12 (`specs/operations/service-operations.md:116`) say; `/readyz` then reports on a stale read.
- **Reply to a service (M1-S4-T06).** `build/m1-gateway/sprint-04.md:311` requires "The recipient account must have a registered device" without the specification's qualifier "if the recipient is an account" (MSG-8, `specs/messaging/messaging.md:230`). Read literally, a device's reply to a service gets 404.
- **Publish over HTTP by a non-service (M1-S4-T06b).** `build/m1-gateway/sprint-04.md:362` refuses every token whose subject is not a service with 403; `specs/messaging/messaging.md:218` says "A publish request that a member sends over HTTP gets the same status for the same check".
- **APNs token length (M1-S2-T01).** `build/m1-gateway/sprint-02.md:77` rejects a 10-byte APNs token; no requirement states a length for APNs or FCM tokens (PSH-3).
- **M2 exit demonstration.** `build/roadmap.md:111` states the goal "A person signs in to the web app, adds it to the Home Screen of an iPhone and receives a push notification", while the demonstration (line 112, `build/m2-web-app/sprint-01.md:417`) runs the service worker in-process against a test push service. The iPhone checks are listed separately under "Checks by a person", so the demonstration does not show the goal.
- **Revocation (D-67).** `specs/decisions.md:109` says a revoked account "loses its sessions, its device registrations, its key packages, its grants, its messages"; the plan removes only the sessions. No requirement states the deletion, so this was not counted as a defect.
- **ENC-46 test (M1-S3-T05).** Ten groups in one minute need ten distinct purposes (ENC-45), and after M1-S4-T04 a conversation group also needs a grant, which would break the M1-S3 test unless the fixture sets grants.

## 2. Found consistent, do not break

- **Traceability.** All 322 requirements are in exactly one sprint, the sprint headers equal the roadmap entries, the `Tasks` counts equal the number of cards, and every requirement is in the `Implements` line of a card with a test name that starts with its identifier.
- **Numbers.** Every limit, default and lifetime in the cards matches D-3, D-4, D-13, D-15, D-25, D-65 and D-74.
- **Protocol surface.** Paths, methods, frame types, close codes, the push payload keys, the cookie name and attributes, the manifest members and the six web app files match the specifications.
- **Coverage of the parts.** All thirteen audit events, the operator signature, the revocation, the grants, the topic settings, the queue and receipts, the group sync, the broken group, the three adapters, the device token encryption and the health, readiness and shutdown paths have a card and a test.
- **Order.** Within each sprint the cards depend only on earlier cards, except for the two cases in finding 18.
- The M1 exit demonstration matches what M1-S5 delivers.

## 3. Not checked

- Whether the named `ts-mls` functions (`makeKeyPackageRef`, `keyPackageDecoder`, `mlsMessageDecoder`, `keyPackageEncoder`) and the `web-push` behaviour match what the cards assume.
- Whether Bun can set a TLS 1.3 floor and a custom CA for the `web-push` package as SEC-29 and SEC-17 need.
- How the APNs and FCM adapters map provider answers to `unregistered`, `rate_limited`, `rejected` and `error`. Neither the specification nor the plan defines this; only Web Push has a table.
- The behaviour of a real browser and of iOS.
