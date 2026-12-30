# M1-S3 History and push notifications

Milestone: M1 gateway
Sprint: M1-S3
Depends on: M1-S2
Requirements: ENC 16-25; PSH 10-22, 24-39, 41-44; OPS 7-8; SEC 9, 17
Specifications: docs/specs/encryption/end-to-end-encryption.md, docs/specs/push/push-notifications.md, docs/specs/operations/service-operations.md, docs/specs/security/security-controls.md
Tasks: 11
New dependencies: web-push (Web Push encryption and VAPID signing), @types/web-push (type declarations for web-push)

## Goal

A topic with history keeps its messages for the devices that register later.
A device of the account hands the keys to a new device.
The gateway sends push notifications through the adapters of APNs, FCM and Web Push.

## Prerequisites

The sprint M1-S2 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0.

## Deliveries

- D1: A device that registers later reads the history of a topic and receives a wrapped key from another device (M1-S3-T01, M1-S3-T02)
- D2: The gateway sends a push notification through the adapter of the platform of the device, with the `web-push` package for Web Push (M1-S3-T03, M1-S3-T04, M1-S3-T05, M1-S3-T06, M1-S3-T06b, M1-S3-T06c)
- D3: A failed push notification is tried again, and an invalid device token is removed (M1-S3-T07)
- D4: The metrics path answers, the audit events are complete, and the demonstration script shows a push notification (M1-S3-T08, M1-S3-T09)

## Tasks

### M1-S3-T01 Keep the history copies of a topic

- Size: medium
- Depends on: M1-S1-T04, M1-S1-T05, M1-S1-T06, M1-S1-T07, M1-S2-T01, M1-S2-T02, M1-S2-T09
- Implements: ENC-16, ENC-17, ENC-18, ENC-19, ENC-20
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.5 "History copies and key handover"
- Files: create `src/messaging/history.ts`; create `src/messaging/history-routes.ts`; change `src/messaging/publish.ts`; change `src/devices/registry.ts`; change `src/app.ts`; create `tests/history.test.ts`
- Gives:
  - `HistoryCopy` in `src/messaging/history.ts`: `interface HistoryCopy { messageId: string; sender: string; topic: string; sequence: number; envelope: string; expiresAt: number }`
  - `History` in `src/messaging/history.ts`: `interface History { add(copy: HistoryCopy): void; removeExpired(now: number): void; read(account: string, topic: string, after: number, limit: number): HistoryCopy[]; count(): number }`
  - `createHistory` in `src/messaging/history.ts`: `createHistory(store: Store): History`
  - `historyRoutes` in `src/messaging/history-routes.ts`: `historyRoutes(history: History, verifier: TokenVerifier): Route[]`
  - `readDevice` in `src/devices/registry.ts`: `readDevice(store: Store, dataKey: CryptoKey, account: string, deviceId: string): Promise<Outcome<{ platform: string; token: string }>>`
  - `PublisherDeps` in `src/messaging/publish.ts`: `interface PublisherDeps { queue: Queue; topics: TopicSettingsStore; devices: DeviceRegistry; idempotency: IdempotencyStore; sessions: Sessions; pushRequests: PushRequests; limiter: MessageLimiter; history: History; clock: Clock; logger: Logger }`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)
  - `TokenVerifier` in `src/auth/tokens.ts`: `interface TokenVerifier { verify(token: string): Promise<Outcome<Claims>> }` (M1-S1-T06)
  - `readBearerToken` in `src/auth/routes.ts`: `readBearerToken(req: Request): string | null` (M1-S1-T07)
  - `decryptToken` in `src/devices/crypto.ts`: `decryptToken(key: CryptoKey, stored: string): Promise<Outcome<string>>` (M1-S2-T01)

**Goal.** A topic with history keeps a copy of each message. A device of the account reads the copies through the history path.

**Steps**
1. Create `src/messaging/history.ts` with `HistoryCopy`, `History` and `createHistory`. `add` writes the copy into `history` with `insert or replace`. A copy holds no display text.
2. `removeExpired(now)` deletes the copies with `expires_at` below `now`. `count()` gives the number of copies.
3. `read(account, topic, after, limit)` gives the copies of the account and the topic with a sequence above `after`, in the order of the sequence, at most `limit` copies.
4. Create `src/messaging/history-routes.ts` with `historyRoutes`. The route is `GET /v1/history` with the query parameters `topic`, `after` and `limit`.
5. The route reads the connection token with `readBearerToken(req)` and verifies it with the verifier. A token that is null or not valid gets status 401 with `{"error":"unauthorized"}`. It reads the history of the account of the token, and no parameter names an account.
6. The answer is status 200 with the key `messages` and the list of copies. Each copy has the keys `id`, `from`, `topic`, `sequence`, `envelope` and `expires_at`. A `limit` above 100 is cut to 100.
7. Change `src/messaging/publish.ts`: `PublisherDeps` gets `history`, and `submit` adds a history copy when `topics.get(to, topic).history` is true. Change `src/app.ts`: pass the history, add the route, and call `history.removeExpired` in the sweep.
8. Change `src/devices/registry.ts`: add `readDevice`. It reads the row of the device, decrypts its token with `decryptToken` and gives the platform and the token, or `failure("not_found", "The device is not registered.")`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-16: a topic with history keeps a copy` | `tests/history.test.ts` | With history on for `alerts` of `a1`, a publish on `alerts` gives one copy in `history`, and a publish on `chat` gives none. |
| `ENC-17: an expired copy is removed` | same | A copy with `expires_at` 1000 is gone after `removeExpired(2000)`. |
| `ENC-18: the history holds only the account of the token` | same | A `GET` request to `/v1/history?topic=alerts` with `Authorization: Bearer <token>` of `a2` gives the list `[]` when only `a1` has copies. |
| `ENC-19: the history needs a token` | same | A `GET` request to `/v1/history` without an `Authorization` header gets status 401. |
| `ENC-20: at most 100 copies are returned in sequence order` | same | With 150 copies on `alerts`, a `GET` request to `/v1/history?topic=alerts` with `Authorization: Bearer <token>` gives 100 copies with the sequences 1 to 100, and the request with `after=100` gives the sequences 101 to 150. |

**Acceptance**

```sh
bun test tests/history.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/history.ts` stores no display text.
- [ ] The history route reads no account from the request.

### M1-S3-T02 Hand a wrapped key to a new device

- Size: medium
- Depends on: M1-S1-T07, M1-S2-T01, M1-S3-T01
- Implements: ENC-21, ENC-22, ENC-23, ENC-24, ENC-25
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.5 "History copies and key handover"
- Files: change `src/messaging/history.ts`; change `src/messaging/history-routes.ts`; create `tests/key-handover.test.ts`
- Gives:
  - `History` in `src/messaging/history.ts`: `interface History { add(copy: HistoryCopy): void; removeExpired(now: number): void; read(account: string, topic: string, after: number, limit: number): HistoryCopy[]; addKey(messageId: string, deviceId: string, enc: string, wrappedKey: string): Outcome<true>; count(): number }`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>` (M1-S1-T01)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)
  - `readJsonBody` in `src/http/respond.ts`: `readJsonBody(req: Request, limitBytes: number): Promise<Outcome<unknown>>` (M1-S1-T05)
  - `TokenVerifier` in `src/auth/tokens.ts`: `interface TokenVerifier { verify(token: string): Promise<Outcome<Claims>> }` (M1-S1-T06)
  - `readBearerToken` in `src/auth/routes.ts`: `readBearerToken(req: Request): string | null` (M1-S1-T07)
  - `DeviceRegistry` in `src/devices/registry.ts`: `interface DeviceRegistry { register(account: string, input: DeviceInput, address: string): Promise<Outcome<"created" | "updated">>; remove(account: string, deviceId: string): boolean; isRegistered(account: string, deviceId: string): boolean; keysOf(account: string): DeviceKey[] }` (M1-S2-T01)

**Goal.** A device of an account adds a wrapped key for another device of the same account to a history copy. The new device can then decrypt the copy.

**Steps**
1. Change `src/messaging/history.ts`: `History` gets `addKey(messageId, deviceId, enc, wrappedKey)`. It reads the envelope of the copy, parses it and looks for a recipient entry with the device identifier.
2. An entry that is already there gives `failure("conflict", "The device already has a key for this message.")`. A copy that does not exist gives `failure("not_found", "The message is not in the history.")`.
3. Otherwise `addKey` appends the entry to the recipients of the envelope and writes the envelope back with `JSON.stringify`. The `enc` value must be 32 bytes and the `wrapped_key` value 48 bytes in base64url, otherwise the result is `failure("bad_request", "The wrapped key is not valid.")`.
4. Change `src/messaging/history-routes.ts`: add `POST /v1/history/:message_id/keys`. It reads the connection token with `readBearerToken(req)` and verifies it with the verifier, where a token that is null is not valid. It reads the body with `readJsonBody(req, 131072)` and takes the keys `device_id`, `enc` and `wrapped_key`.
5. The device of the body must be registered to the account of the token, otherwise the answer is status 403 with `{"error":"forbidden"}`. A copy of another account gives the same status 403.
6. The answers are status 201 with `{"added":true}`, and status 409, 404 and 400 for the other results of `addKey`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-21: a wrapped key is added to a history copy` | `tests/key-handover.test.ts` | After a `POST` request to `/v1/history/m1/keys` with `Authorization: Bearer <token>` for the device `d3`, the copy `m1` has a recipient entry for `d3` in its envelope. |
| `ENC-22: a key for a copy of another account gets 403` | same | A `POST` request for the copy of `a1` with `Authorization: Bearer <token>` of `a2` gets status 403. |
| `ENC-23: a key for a device of another account gets 403` | same | A `POST` request with `Authorization: Bearer <token>` of `a1` for the device `d9` of `a2` gets status 403. |
| `ENC-24: a second key for the same device gets 409` | same | A second `POST` request for `m1` and `d3` with `Authorization: Bearer <token>` gets status 409, and the copy has one entry for `d3`. |
| `ENC-25: a key for an unknown message gets 404` | same | A `POST` request to `/v1/history/00000000-0000-0000-0000-000000000000/keys` with `Authorization: Bearer <token>` gets status 404. |

**Acceptance**

```sh
bun test tests/key-handover.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `addKey` changes no other field of the envelope.
- [ ] The key route checks the account before it reads the copy.

### M1-S3-T03 Build the push payload and send it

- Size: medium
- Depends on: M1-S1-T04, M1-S2-T07, M1-S2-T09, M1-S3-T01
- Implements: PSH-10, PSH-11, PSH-12, PSH-13, PSH-24, PSH-25, PSH-26, PSH-27
- Read: docs/specs/push/push-notifications.md section 4.4 "The push payload"; docs/specs/push/push-notifications.md section 4.7 "Collapse"
- Files: create `src/push/payload.ts`; create `src/push/service.ts`; change `src/messaging/publish.ts`; change `src/app.ts`; create `tests/push-service.test.ts`
- Gives:
  - `PushPayload` in `src/push/payload.ts`: `interface PushPayload { messageId: string; topic: string; sequence: number; text: string }`
  - `buildPayload` in `src/push/payload.ts`: `buildPayload(message: QueuedMessage, genericText: string): PushPayload`
  - `PushResult` in `src/push/service.ts`: `type PushResult = { result: "sent" } | { result: "rejected"; reason: string; retryAfter: number | null } | { result: "unknown" }`
  - `PushAdapter` in `src/push/service.ts`: `interface PushAdapter { platform: string; send(deviceToken: string, payload: PushPayload, expiresAt: number): Promise<PushResult> }`
  - `PushServiceDeps` in `src/push/service.ts`: `interface PushServiceDeps { store: Store; dataKey: CryptoKey; clock: Clock; adapters: PushAdapter[]; pushRequests: PushRequests; logger: Logger }`
  - `PushService` in `src/push/service.ts`: `interface PushService { drain(): Promise<void>; sweep(): void }`
  - `createPushService` in `src/push/service.ts`: `createPushService(deps: PushServiceDeps): PushService`
- Uses:
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)
  - `QueuedMessage` in `src/messaging/queue.ts`: `interface QueuedMessage { messageId: string; deviceId: string; sender: string; account: string; topic: string; sequence: number; envelope: string; displayText: string | null; expiresAt: number }` (M1-S2-T03)
  - `PushRequests` in `src/messaging/push-requests.ts`: `interface PushRequests { request(deviceId: string, message: QueuedMessage): void; take(now: number): PushRequest[] }` (M1-S2-T07)
  - `readDevice` in `src/devices/registry.ts`: `readDevice(store: Store, dataKey: CryptoKey, account: string, deviceId: string): Promise<Outcome<{ platform: string; token: string }>>` (M1-S3-T01)

**Goal.** The gateway builds the push payload of a message. It sends one push notification for the newest message of each device and topic.

**Steps**
1. Create `src/push/payload.ts` with `PushPayload` and `buildPayload`. The payload has the message identifier, the topic, the sequence number and the text: the display text of the message, or `genericText` when the message has none.
2. Create `src/push/service.ts` with `PushResult`, `PushAdapter`, `PushServiceDeps`, `PushService` and `createPushService`. An adapter has a platform and a `send` function that takes the device token, the payload and the expiry time.
3. `drain` takes the requests with `pushRequests.take(clock.now())` and groups them by device identifier and topic. For each group it keeps the newest message, the one with the highest sequence number, and drops the other requests.
4. For each device, `drain` calls `readDevice` for the account and the device. A device that is not registered is skipped. It builds the payload and calls the adapter of the platform with the token and the expiry time.
5. A platform without an adapter writes a line with the event `push_no_adapter` and sends nothing.
6. The result `sent` writes nothing. The results `rejected` and `unknown` write a row into `push_attempts` with the device, the message, the platform, the attempt 1 and the state.
7. `sweep` calls `drain`. Change `src/messaging/publish.ts`: `submit` rejects a display text above 128 characters with `failure("bad_request", "The message is not valid.")`.
8. Change `src/app.ts`: create the push service with an empty adapter list, and call `service.sweep()` in the sweep of the app.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-10: the adapter of the platform sends the notification` | `tests/push-service.test.ts` | With a fake adapter for `fcm` and a fake adapter for `apns`, a request for a device of the platform `fcm` gives one call of the FCM adapter and no call of the APNs adapter. |
| `PSH-11: the payload has the identifier, the topic, the sequence and the text` | same | The payload of the call has the message identifier `m1`, the topic `alerts`, the sequence number 1 and a text. |
| `PSH-12: the payload has no envelope` | same | The payload of the call does not contain `envelope-marker-1` and has no key `envelope`. |
| `PSH-13: only the newest message of a topic gives a notification` | same | With three requests for the same device and topic with the sequences 1, 2 and 3, the adapter receives one call with the sequence 3. |
| `PSH-24: the display text of the message is used` | same | A message with the display text `display-marker-3` gives a payload whose text is `display-marker-3`. |
| `PSH-25: a message without a display text gets the generic text` | same | A message without a display text gives a payload whose text is `New message`. |
| `PSH-26: a display text over 128 characters gets 400` | same | A publish request with a display text of 129 characters gets status 400. |
| `PSH-27: a history copy has no display text` | same | With history on for the topic, the copy in `history` has no display text, and the row in `pending` has it. |

**Acceptance**

```sh
bun test tests/push-service.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/push/payload.ts` imports nothing from the store.
- [ ] `src/push/service.ts` writes no device token to the logger.

### M1-S3-T04 Send push notifications through APNs

- Size: medium
- Depends on: M1-S3-T03
- Implements: PSH-22, SEC-17
- Read: docs/specs/push/push-notifications.md section 4.3 "The adapters"; docs/specs/security/security-controls.md section 5 "Requirements"
- Files: create `src/push/adapters/http2.ts`; create `src/push/adapters/apns.ts`; create `tests/provider.ts`; create `tests/fixtures/provider-cert.pem`; create `tests/fixtures/provider-key.pem`; change `src/app.ts`; create `tests/apns.test.ts`
- Gives:
  - `Http2Response` in `src/push/adapters/http2.ts`: `interface Http2Response { status: number; headers: Record<string, string>; body: string }`
  - `postJson` in `src/push/adapters/http2.ts`: `postJson(url: string, path: string, headers: Record<string, string>, body: string, ca: string | null): Promise<Outcome<Http2Response>>`
  - `ApnsSettings` in `src/push/adapters/apns.ts`: `interface ApnsSettings { keyId: string; teamId: string; bundleId: string; privateKey: string; host: string }`
  - `createApnsAdapter` in `src/push/adapters/apns.ts`: `createApnsAdapter(settings: ApnsSettings, clock: Clock, ca: string | null): PushAdapter`
  - `ProviderRequest` in `tests/provider.ts`: `interface ProviderRequest { path: string; headers: Record<string, string>; body: string; bytes: Buffer }`
  - `TestProvider` in `tests/provider.ts`: `interface TestProvider { apnsUrl: string; fcmUrl: string; webpushUrl: string; tokenUrl: string; ca: string; agent: Agent; requests: ProviderRequest[]; reply(path: string, status: number, body: string, headers?: Record<string, string>): void; hang(path: string): void; stop(): Promise<void> }`
  - `startTestProvider` in `tests/provider.ts`: `startTestProvider(): Promise<TestProvider>`
- Uses:
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)
  - `PushAdapter` in `src/push/service.ts`: `interface PushAdapter { platform: string; send(deviceToken: string, payload: PushPayload, expiresAt: number): Promise<PushResult> }` (M1-S3-T03)

**Goal.** The gateway sends a push notification to APNs over HTTP/2 with a verified certificate, a signed token and the topic as the collapse identifier.

**Steps**
1. Create `src/push/adapters/http2.ts` with `Http2Response` and `postJson`. It opens a session with `node:http2` to the URL, sends one POST request with the headers and the body, and closes the session. The `ca` value is an extra certificate authority or null. The result is the response, or `unknown("provider", "The provider did not answer.")` when the connection or the request fails.
2. Create the certificate and the key of the test provider for the name `localhost` with `openssl req -x509 -newkey rsa:2048 -nodes -keyout tests/fixtures/provider-key.pem -out tests/fixtures/provider-cert.pem -days 3650 -subj /CN=localhost -addext subjectAltName=DNS:localhost,IP:127.0.0.1 -addext basicConstraints=critical,CA:TRUE`.
3. Create `tests/provider.ts` with `ProviderRequest`, `TestProvider` and `startTestProvider`. It starts an HTTP/2 server with TLS for the paths `/3/device/`, `/v1/projects/` and `/token`, and an `https` server with the same certificate for the path `/push/`. It records each request with its body as text and as bytes.
4. `reply(path, status, body, headers)` sets the answer of a path prefix, `hang(path)` accepts a request and sends no answer, and `agent` is an `https` `Agent` that trusts the certificate and resolves every host to `127.0.0.1`.
5. Create `src/push/adapters/apns.ts` with `ApnsSettings` and `createApnsAdapter`. The adapter has the platform `apns` and signs a new JWT for the `authorization` header every 50 minutes of the clock.
6. `send` posts to the path `/3/device/` and the token of the device. The headers are `authorization`, `apns-topic` with the bundle identifier, `apns-push-type` `alert`, `apns-priority` `10`, `apns-expiration` with the expiry time in seconds and `apns-collapse-id` with the topic of the payload.
7. The body is a JSON object with the keys `aps`, `message_id`, `topic` and `sequence`. The `aps` object has the alert with the title `New message` and the text of the payload, the sound `default` and the thread identifier of the topic. The JWT has the algorithm ES256, the key identifier and the team identifier as the issuer.
8. Status 200 is `sent`, status 410 is `rejected` with `unregistered`, status 429 is `rejected` with `rate_limited`, status 400, 403 and 413 are `rejected` with `rejected`, and status 500 and above is `rejected` with `error`. A failure of `postJson` is `unknown`. Change `src/app.ts` to add the adapter when the APNs settings are complete.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-22: the topic is the collapse identifier` | `tests/apns.test.ts` | The recorded APNs request for a payload of the topic `alerts` has the header `apns-collapse-id` with the value `alerts`. |
| `PSH-22: the APNs request has its headers and body` | same | The recorded request has the headers `apns-topic`, `apns-push-type` `alert` and `apns-priority` `10`, and its body has the keys `aps`, `message_id`, `topic` and `sequence`. |
| `SEC-17: a certificate that is not trusted gives unknown` | same | With `ca` null against the test provider, `send` gives the result `unknown` and the provider records no request. |

**Acceptance**

```sh
bun test tests/apns.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/push/adapters/apns.ts` logs no device token.
- [ ] `postJson` sets no option `rejectUnauthorized`.

### M1-S3-T05 Send push notifications through FCM

- Size: medium
- Depends on: M1-S3-T04
- Implements: none
- Secondary: PSH-10
- Read: docs/specs/push/push-notifications.md section 4.3 "The adapters"
- Files: create `src/push/adapters/fcm.ts`; change `src/app.ts`; create `tests/fcm.test.ts`
- Gives:
  - `FcmSettings` in `src/push/adapters/fcm.ts`: `interface FcmSettings { projectId: string; clientEmail: string; privateKey: string; host: string; tokenUrl: string }`
  - `createFcmAdapter` in `src/push/adapters/fcm.ts`: `createFcmAdapter(settings: FcmSettings, clock: Clock, ca: string | null): PushAdapter`
- Uses:
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)
  - `PushAdapter` in `src/push/service.ts`: `interface PushAdapter { platform: string; send(deviceToken: string, payload: PushPayload, expiresAt: number): Promise<PushResult> }` (M1-S3-T03)
  - `postJson` in `src/push/adapters/http2.ts`: `postJson(url: string, path: string, headers: Record<string, string>, body: string, ca: string | null): Promise<Outcome<Http2Response>>` (M1-S3-T04)

**Goal.** The gateway sends a push notification to FCM with an access token that the service account of the project signs.

**Steps**
1. Create `src/push/adapters/fcm.ts` with `FcmSettings` and `createFcmAdapter`. The adapter has the platform `fcm`.
2. `send` first gets an access token: it posts a JWT assertion to `tokenUrl` with the grant type `urn:ietf:params:oauth:grant-type:jwt-bearer`. The assertion is signed with the private key with the algorithm RS256, and it has the client email as the issuer and the scope `https://www.googleapis.com/auth/firebase.messaging`.
3. The adapter keeps the access token for 50 minutes of the clock.
4. `send` posts to the path `/v1/projects/` and the project identifier and `/messages:send` of the host, with the header `authorization`. The body has the key `message` with the keys `token`, `notification` and `data`.
5. The `notification` has the title `New message` and the text of the payload. The `data` has the keys `message_id`, `topic` and `sequence`, each as a string.
6. Status 200 is `sent`, status 404 with `UNREGISTERED` in the body is `rejected` with `unregistered`, status 429 is `rejected` with `rate_limited`, status 400 and 403 are `rejected` with `rejected`, and status 500 and above is `rejected` with `error`. A failure of `postJson` is `unknown`. Change `src/app.ts` to add the adapter when the FCM settings are complete.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-10: the FCM adapter sends the notification and the data` | `tests/fcm.test.ts` | The recorded FCM request has the path `/v1/projects/demo/messages:send`, and its body has the token, the title `New message` and the data keys `message_id`, `topic` and `sequence`. |
| `PSH-10: the FCM adapter maps the status to a result` | same | With the reply status 404 and the body `UNREGISTERED`, the result is `rejected` with the reason `unregistered`. |

**Acceptance**

```sh
bun test tests/fcm.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/push/adapters/fcm.ts` logs no access token.
- [ ] The adapter asks for a new access token when the old one is 50 minutes old.

### M1-S3-T06 Check a web push subscription at registration

- Size: medium
- Depends on: M1-S1-T01, M1-S1-T02, M1-S1-T05, M1-S1-T10, M1-S2-T01, M1-S3-T01
- Implements: PSH-19, PSH-20, PSH-28, PSH-29, PSH-30, PSH-31, PSH-32
- Read: docs/specs/push/push-notifications.md section 4.1 "Device registration"; docs/specs/push/push-notifications.md section 4.8 "The checks of a web push endpoint"
- Files: create `src/push/adapters/webpush.ts`; change `src/devices/registry.ts`; change `src/app.ts`; change `tests/harness.ts`; create `tests/webpush-endpoint.test.ts`
- Gives:
  - `HostResolver` in `src/push/adapters/webpush.ts`: `type HostResolver = (host: string) => Promise<string[]>`
  - `isPublicAddress` in `src/push/adapters/webpush.ts`: `isPublicAddress(address: string): boolean`
  - `checkEndpointHost` in `src/push/adapters/webpush.ts`: `checkEndpointHost(endpoint: string, hostAllowlist: string[]): Outcome<true>`
  - `checkEndpoint` in `src/push/adapters/webpush.ts`: `checkEndpoint(endpoint: string, hostAllowlist: string[], resolve: HostResolver): Promise<Outcome<true>>`
  - `parseSubscription` in `src/push/adapters/webpush.ts`: `parseSubscription(token: string): Outcome<{ endpoint: string; keys: { p256dh: string; auth: string } }>`
  - `WebPushTransport` in `src/push/adapters/webpush.ts`: `interface WebPushTransport { ca: string | null; resolve: HostResolver; agent: Agent | null }`
  - `createDeviceRegistry` in `src/devices/registry.ts`: `createDeviceRegistry(store: Store, logger: Logger, platforms: string[], dataKey: CryptoKey, checkEndpoint: (endpoint: string) => Promise<Outcome<true>>): DeviceRegistry`
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[], transport?: WebPushTransport): Promise<Outcome<App>>`
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[], transport?: WebPushTransport): Promise<TestGateway>`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>` (M1-S1-T01)
  - `readDevice` in `src/devices/registry.ts`: `readDevice(store: Store, dataKey: CryptoKey, account: string, deviceId: string): Promise<Outcome<{ platform: string; token: string }>>` (M1-S3-T01)

**Goal.** The gateway accepts a web push subscription only with the standard shape, a permitted host and a public address. The token it stores is the endpoint and the keys of the subscription.

**Steps**
1. Create `src/push/adapters/webpush.ts` with `HostResolver`, `isPublicAddress`, `checkEndpointHost`, `checkEndpoint`, `parseSubscription` and `WebPushTransport`.
2. `isPublicAddress` is false for an IPv4 address in `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `127.0.0.0/8` or `169.254.0.0/16`, for an IPv6 address in `::1`, `fc00::/7` or `fe80::/10`, and for an IPv4-mapped IPv6 address of such an address.
3. `checkEndpointHost` parses the endpoint with `new URL`. A value that is not a URL, a scheme other than `https`, a host that is an IP address or a host outside `hostAllowlist` gives `failure("endpoint", "The push endpoint is not permitted.")`. An allowlist entry that starts with `*.` matches every subdomain of the name after it.
4. `checkEndpoint` calls `checkEndpointHost`, then `resolve(host)`. An address for which `isPublicAddress` is false and a host that does not resolve give `failure("endpoint", "The push endpoint is not permitted.")`. Otherwise the result is `success(true)`.
5. `parseSubscription` parses the token as JSON and gives `failure("subscription", "The push subscription is not valid.")` unless it is an object with a string `endpoint` and a `keys` object whose `p256dh` decodes from base64url to 65 bytes and whose `auth` decodes to at least 16 bytes. It ignores `expirationTime` and gives `{ endpoint, keys: { p256dh, auth } }`.
6. Change `src/devices/registry.ts`: `createDeviceRegistry` takes the endpoint check. For the platform `webpush`, `register` calls `parseSubscription` and then the endpoint check. A failure of either gives `failure("invalid", "The device registration is not valid.")`, and a success stores `JSON.stringify` of the parsed subscription as the token.
7. Change `src/app.ts`: `startApp` takes an optional `transport` and builds the transport of the app from it, with `ca` `config.providerCa` and `agent` null. Without it the resolver maps a host to the addresses of `dns.promises.lookup(host, { all: true })`. It passes `(endpoint) => checkEndpoint(endpoint, config.webpushEndpointAllowlist, resolve)` to `createDeviceRegistry`.
8. The platform list of `src/app.ts` holds `webpush` only when the VAPID settings are complete. Change `tests/harness.ts`: `startTestGateway` takes an optional `transport` and passes it to `startApp`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-19: an endpoint outside the allowlist gets 400` | `tests/webpush-endpoint.test.ts` | With `Authorization: Bearer <token>` and the allowlist `fcm.googleapis.com`, a registration with the endpoint `https://example.com/push` gets status 400. |
| `PSH-20: an endpoint with a loopback address gets 400` | same | With `Authorization: Bearer <token>`, the allowlist `localhost` and no transport, a registration with the endpoint `https://localhost/push` gets status 400. |
| `PSH-28: a subscription with a wrong key length gets 400` | same | With `Authorization: Bearer <token>`, a token without `keys`, a `p256dh` of 64 bytes and an `auth` of 15 bytes each get status 400. |
| `PSH-29: a subscription with expirationTime gets 201` | same | With `Authorization: Bearer <token>`, a valid subscription with `expirationTime` 1 gets status 201. |
| `PSH-30: the stored token has the endpoint and the keys` | same | After a registration with `Authorization: Bearer <token>`, `readDevice` gives a token that parses to an object with `endpoint` and a `keys` object with `p256dh` and `auth`. |
| `PSH-31: an endpoint without https gets 400` | same | With `Authorization: Bearer <token>` and the allowlist `fcm.googleapis.com`, a registration with the endpoint `http://fcm.googleapis.com/push` gets status 400. |
| `PSH-32: an endpoint with an IP address gets 400` | same | With `Authorization: Bearer <token>` and the allowlist `127.0.0.1`, a registration with the endpoint `https://127.0.0.1/push` gets status 400. |

**Acceptance**

```sh
bun test tests/webpush-endpoint.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `checkEndpointHost` resolves no host.
- [ ] `parseSubscription` keeps no key of the subscription other than `endpoint`, `p256dh` and `auth`.

### M1-S3-T06b Send Web Push notifications with the web-push package

- Size: medium
- Depends on: M1-S3-T03, M1-S3-T04, M1-S3-T06
- Implements: PSH-21, PSH-33, PSH-34, PSH-35, PSH-36, PSH-37, PSH-38, PSH-39
- Read: docs/specs/push/push-notifications.md section 4.8 "The checks of a web push endpoint"; docs/specs/push/push-notifications.md section 4.9 "The Web Push request"
- Files: change `src/push/adapters/webpush.ts`; change `package.json`; change `src/app.ts`; create `tests/webpush-subscription.ts`; create `tests/webpush.test.ts`
- Gives:
  - `WebPushSettings` in `src/push/adapters/webpush.ts`: `interface WebPushSettings { publicKey: string; privateKey: string; subject: string; hostAllowlist: string[] }`
  - `createVettingLookup` in `src/push/adapters/webpush.ts`: `createVettingLookup(resolve: HostResolver): Lookup`
  - `createWebPushAdapter` in `src/push/adapters/webpush.ts`: `createWebPushAdapter(settings: WebPushSettings, clock: Clock, transport: WebPushTransport): PushAdapter`
  - `makeSubscription` in `tests/webpush-subscription.ts`: `makeSubscription(endpoint: string): { subscription: { endpoint: string; keys: { p256dh: string; auth: string } }; privateKey: Buffer; publicKey: Buffer; authSecret: Buffer }`
  - `decryptPayload` in `tests/webpush-subscription.ts`: `decryptPayload(body: Buffer, privateKey: Buffer, publicKey: Buffer, authSecret: Buffer): string`
- Uses:
  - `checkEndpointHost` in `src/push/adapters/webpush.ts`: `checkEndpointHost(endpoint: string, hostAllowlist: string[]): Outcome<true>` (M1-S3-T06)
  - `parseSubscription` in `src/push/adapters/webpush.ts`: `parseSubscription(token: string): Outcome<{ endpoint: string; keys: { p256dh: string; auth: string } }>` (M1-S3-T06)
  - `WebPushTransport` in `src/push/adapters/webpush.ts`: `interface WebPushTransport { ca: string | null; resolve: HostResolver; agent: Agent | null }` (M1-S3-T06)
  - `PushAdapter` in `src/push/service.ts`: `interface PushAdapter { platform: string; send(deviceToken: string, payload: PushPayload, expiresAt: number): Promise<PushResult> }` (M1-S3-T03)

**Goal.** The gateway sends a Web Push notification through the `web-push` package, which encrypts the payload and signs the request. The gateway checks the endpoint before the call and vets the address when the connection opens.

**Steps**
1. Add `web-push` 4.0.0 and `@types/web-push` to `package.json` and run `bun install`. In `src/push/adapters/webpush.ts` import `sendNotification` and `WebPushError` by name from `web-push`, never as a default import.
2. Add `WebPushSettings`, `createVettingLookup` and `createWebPushAdapter` to `src/push/adapters/webpush.ts`. The adapter has the platform `webpush`.
3. `createVettingLookup` returns a function for the `lookup` option of an `https` `Agent`. It calls `resolve(hostname)` and gives the callback the error `new Error("The push endpoint address is not permitted.")` when the resolution fails or an address is not public. Otherwise it gives `null` and the array of `{ address, family }`.
4. `createWebPushAdapter` uses `transport.agent` when it is not null, and otherwise builds `new Agent({ ca: transport.ca, lookup: createVettingLookup(transport.resolve) })` from `node:https`. Every call passes `vapidDetails` with the subject, the public key and the private key of the settings, and the module never calls `setVapidDetails`.
5. `send` calls `parseSubscription(deviceToken)` and then `checkEndpointHost(endpoint, settings.hostAllowlist)`. A failure of either gives `{ result: "unknown" }` and sends no request.
6. The body is `JSON.stringify({ message_id: payload.messageId, topic: payload.topic, sequence: payload.sequence, text: payload.text })`. A body above 3993 bytes gives `{ result: "rejected", reason: "rejected", retryAfter: null }` and sends no request.
7. The options are `TTL: Math.max(0, Math.floor((expiresAt - clock.now()) / 1000))`, `urgency: "high"`, `timeout: 10000`, `vapidDetails` and `agent`. The call is `sendNotification(subscription, body, options)`.
8. A resolved promise gives `{ result: "sent" }` and a rejected promise gives `{ result: "unknown" }`. Create `tests/webpush-subscription.ts` with `makeSubscription` and `decryptPayload`. Change `src/app.ts` to add the adapter when the VAPID settings are complete, with the transport of the app.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-21: the payload is encrypted for the subscription` | `tests/webpush.test.ts` | After a publish to a web push device, `decryptPayload` of the recorded bytes gives a JSON object whose `text` is `display-marker-3`. |
| `PSH-33: the endpoint is checked again before each send` | same | A gateway with the allowlist `localhost` records one request at the test push service, and a gateway with the allowlist `fcm.googleapis.com` records no request. |
| `PSH-33: the lookup refuses a private address` | same | An adapter with no agent and a `resolve` that gives `127.0.0.1` gives the result `unknown`, and the test push service records no request. |
| `PSH-34: a failed check gives unknown and keeps the device` | same | With an allowlist without the host, the table `push_attempts` has a row with the state `unknown` for the device, the table `devices` has the row of the device, and the test push service records no request. |
| `PSH-35: the request has the headers of the package` | same | The recorded request has the header `content-encoding` `aes128gcm` and an `authorization` header that starts with `vapid t=`. |
| `PSH-36: a payload over 3993 bytes is not sent` | same | A body of 3993 bytes is sent, and a body of 3994 bytes gives `rejected` with the reason `rejected` and no second request. |
| `PSH-37 PSH-38: the request has the TTL and the Urgency headers` | same | For an expiry 60 seconds after the clock, the recorded request has the header `ttl` `60` or `59` and the header `urgency` `high`. |
| `PSH-39: an inactive request ends after 10 seconds` | same | With a test push service that accepts the connection and sends no answer, `send` gives the result `unknown` after at least 9 seconds, in a test with a timeout of 20 seconds. |

**Acceptance**

```sh
bun test tests/webpush.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/push/adapters/webpush.ts` has no default import of `web-push`.
- [ ] `src/push/adapters/webpush.ts` gives no error object, no `endpoint` and no `input` to the logger.
- [ ] `src/app.ts` passes no agent in the transport of the adapter.

**Common mistakes.** Do not use `import webpush from "web-push"`: the package has no default export, and the import fails when the module runs. Do not call `setVapidDetails`: it writes state that every caller of the module shares. Do not add an option outside the ten options of the package: another key makes the call reject.

### M1-S3-T06c Map the Web Push answers and set the Topic header

- Size: medium
- Depends on: M1-S3-T04, M1-S3-T06b
- Implements: PSH-41, PSH-42, PSH-43
- Secondary: PSH-22
- Read: docs/specs/push/push-notifications.md section 4.7 "Collapse"; docs/specs/push/push-notifications.md section 4.10 "The results of a Web Push answer"
- Files: change `src/push/adapters/webpush.ts`; create `tests/webpush-results.test.ts`
- Gives: none
- Uses:
  - `createWebPushAdapter` in `src/push/adapters/webpush.ts`: `createWebPushAdapter(settings: WebPushSettings, clock: Clock, transport: WebPushTransport): PushAdapter` (M1-S3-T06b)
  - `makeSubscription` in `tests/webpush-subscription.ts`: `makeSubscription(endpoint: string): { subscription: { endpoint: string; keys: { p256dh: string; auth: string } }; privateKey: Buffer; publicKey: Buffer; authSecret: Buffer }` (M1-S3-T06b)

**Goal.** The gateway turns each answer of the package into a result and a reason. It sends the topic as the `Topic` header only when the topic fits it.

**Steps**
1. Change `send` in `src/push/adapters/webpush.ts`: the options get `topic: payload.topic` when the topic matches `/^[A-Za-z0-9_-]{1,32}$/`, and no `topic` key otherwise.
2. The header value is the topic itself, so two topics of one device never give the same value. No step shortens a topic or replaces a character of it.
3. Change `send`: a rejection with a `WebPushError` gives `rejected` with the reason of the status: `unregistered` for 404 and 410, `rate_limited` for 429, `rejected` for 400, 401, 403, 405 and 413, `error` for 500 to 599, and `rejected` for another status.
4. For the reason `rate_limited`, `retryAfter` is the number of seconds of `error.headers["retry-after"]` when that header is a decimal number, and `null` otherwise. For every other reason `retryAfter` is `null`.
5. A rejection that is not a `WebPushError` gives `{ result: "unknown" }`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-22: the Web Push request carries the topic as its Topic header` | `tests/webpush-results.test.ts` | A send with the topic `alerts` records the header `topic` with the value `alerts`. |
| `PSH-41: a topic with a dot gives no Topic header` | same | A send with the topic `team.alerts` records a request without the header `topic`. |
| `PSH-42: two topics give two different header values` | same | A send with the topic `team.alerts` records no `topic` header, and a send with the topic `team-alerts` records the header `topic` with the value `team-alerts`. |
| `PSH-43: each status gives the result and the reason of the table` | same | With the replies 201, 410, 429, 403, 503 and 301 in turn, the results are `sent`, `rejected` with `unregistered`, `rejected` with `rate_limited`, `rejected` with `rejected`, `rejected` with `error` and `rejected` with `rejected`. |
| `PSH-43: a rate limited answer carries the Retry-After header` | same | With the reply 429 and the header `Retry-After: 20`, the result is `rejected` with the reason `rate_limited` and `retryAfter` 20, and a reply 429 without the header gives `retryAfter` null. |
| `PSH-43: no answer gives unknown` | same | With the test push service stopped, `send` gives the result `unknown`. |

**Acceptance**

```sh
bun test tests/webpush-results.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/push/adapters/webpush.ts` reads no field of an error other than `name`, `statusCode` and `headers`.
- [ ] `src/push/adapters/webpush.ts` gives no error object to the logger.

### M1-S3-T07 Try a push notification again and remove invalid tokens

- Size: medium
- Depends on: M1-S2-T01, M1-S3-T03, M1-S3-T04, M1-S3-T06b, M1-S3-T06c
- Implements: PSH-14, PSH-15, PSH-16, PSH-17, PSH-18, PSH-44
- Read: docs/specs/push/push-notifications.md section 4.5 "The results of a push notification"; docs/specs/push/push-notifications.md section 4.6 "Retries"; docs/specs/push/push-notifications.md section 4.10 "The results of a Web Push answer"
- Files: change `src/push/service.ts`; change `src/app.ts`; create `tests/push-retries.test.ts`
- Gives:
  - `PushService` in `src/push/service.ts`: `interface PushService { drain(): Promise<void>; retry(): Promise<void>; sweep(): void }`
- Uses:
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)
  - `PushAdapter` in `src/push/service.ts`: `interface PushAdapter { platform: string; send(deviceToken: string, payload: PushPayload, expiresAt: number): Promise<PushResult> }` (M1-S3-T03)
  - `DeviceRegistry` in `src/devices/registry.ts`: `interface DeviceRegistry { register(account: string, input: DeviceInput, address: string): Promise<Outcome<"created" | "updated">>; remove(account: string, deviceId: string): boolean; isRegistered(account: string, deviceId: string): boolean; keysOf(account: string): DeviceKey[] }` (M1-S2-T01)
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[], transport?: WebPushTransport): Promise<TestGateway>` (M1-S3-T06)
  - `makeSubscription` in `tests/webpush-subscription.ts`: `makeSubscription(endpoint: string): { subscription: { endpoint: string; keys: { p256dh: string; auth: string } }; privateKey: Buffer; publicKey: Buffer; authSecret: Buffer }` (M1-S3-T06b)

**Goal.** A push notification that fails for a transient reason is tried again on a schedule. A device token that the provider does not know is removed.

**Steps**
1. Change `src/push/service.ts`: `PushService` gets `retry`. A row of `push_attempts` holds the device, the message, the platform, the attempt number, the time of the next attempt and the state.
2. `drain` writes the time of the next attempt from the wait list 1, 2, 4, 8 and 16 seconds. The state is the reason of a `rejected` result and `unknown` for the result `unknown`.
3. `retry` sends again the rows whose `next_at` is at or below `clock.now()`, in the order of `next_at`. It increases the attempt number and writes the new state and the new time of the next attempt.
4. A result `rejected` with the reason `rejected` deletes the row without a new attempt. A result `rejected` with the reason `unregistered` calls `devices.remove(account, deviceId)` and deletes the rows of that device. The Web Push statuses 404 and 410 give that reason.
5. A result `rejected` with the reason `rate_limited` uses the `retryAfter` value of the result as the wait in seconds when it is not null, and otherwise the wait list. The Web Push adapter fills `retryAfter` from the `Retry-After` header of the answer.
6. After the fifth attempt the service deletes the row and writes a line with the event `push_failed`. `sweep` calls `drain` and then `retry`. Change `src/app.ts` to call `service.sweep()`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-14: an unregistered token removes the device` | `tests/push-retries.test.ts` | With an adapter that answers `rejected` with `unregistered`, after a sweep the table `devices` has no row for `d1`. |
| `PSH-14: a Web Push answer with status 410 removes the device` | same | With a web push device and a test push service that answers 410, after a sweep the table `devices` has no row for the device. |
| `PSH-15: a rejected notification is not tried again` | same | With an adapter that answers `rejected` with `rejected`, the adapter receives one request after 60 seconds of the clock and two sweeps. |
| `PSH-16: a failed notification is tried again after 1, 2, 4, 8 and 16 seconds` | same | With an adapter that answers `rejected` with `error`, the adapter receives the second request when the clock advances 1 second and a sweep runs, and the third after 2 more seconds. |
| `PSH-17: the tries stop after five attempts` | same | With an adapter that answers `rejected` with `error`, the adapter receives six requests in 60 seconds of the clock, and no request after that. |
| `PSH-18: a rate limited notification waits for Retry-After` | same | With an adapter that answers `rejected` with `rate_limited` and `retryAfter` 20, the adapter receives the second request after 20 seconds of the clock and a sweep. |
| `PSH-44: a rate limited Web Push answer waits for Retry-After` | same | With a web push device and a test push service that answers 429 with the header `Retry-After: 20`, the test push service receives the second request after 20 seconds of the clock and a sweep. |

**Acceptance**

```sh
bun test tests/push-retries.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/push/service.ts` keeps no attempt in memory between two sweeps.
- [ ] The wait list is one constant in `src/push/service.ts`.

### M1-S3-T08 Report the metrics

- Size: small
- Depends on: M1-S1-T05, M1-S1-T10, M1-S2-T07, M1-S3-T07
- Implements: OPS-7, OPS-8
- Read: docs/specs/operations/service-operations.md section 4.3 "Metrics"
- Files: create `src/metrics.ts`; change `src/session/sessions.ts`; change `src/app.ts`; create `tests/metrics.test.ts`
- Gives:
  - `Metrics` in `src/metrics.ts`: `interface Metrics { inc(name: string, labels?: Record<string, string>): void; set(name: string, value: number): void; render(): string }`
  - `createMetrics` in `src/metrics.ts`: `createMetrics(): Metrics`
- Uses:
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)

**Goal.** The metrics path gives the counters and the gauges of the gateway in the Prometheus text format. No metric holds an account, a device or an address.

**Steps**
1. Create `src/metrics.ts` with `Metrics` and `createMetrics`. `inc` adds 1 to a counter, `set` sets a gauge, and `render` gives the Prometheus text format with one line for each metric and its labels.
2. The counters are `sessions_rejected_total`, `messages_published_total`, `messages_delivered_total`, `messages_expired_total`, `push_attempts_total` and `push_sent_total`. The gauges are `sessions_open`, `queue_pending` and `history_messages`.
3. The only labels are `platform` and `result`, and no label holds an account, a device or an address.
4. Change `src/session/sessions.ts`: a close with a code of the 4xxx range increases `sessions_rejected_total`.
5. Change `src/app.ts`: the route `GET /metrics` answers the text of `render()` with the content type `text/plain; version=0.0.4`.
6. The app increases `messages_published_total` for an accepted message, `messages_delivered_total` for a receipt, `messages_expired_total` for an expired message, `push_attempts_total` for each attempt and `push_sent_total` for a sent notification. It sets the three gauges at each sweep.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-7: the metrics path gives the counters and the gauges` | `tests/metrics.test.ts` | After a session is open and a message is published, the answer of `/metrics` has the lines `sessions_open 1`, `messages_published_total 1` and `queue_pending 1`. |
| `OPS-8: a metric has no account and no device` | same | With a session for the account `a1` and the device `d1`, the answer of `/metrics` does not contain `a1` or `d1`. |

**Acceptance**

```sh
bun test tests/metrics.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/metrics.ts` has no import from the session, the messaging or the push module.
- [ ] The list of metric names is one constant in `src/metrics.ts`.

### M1-S3-T09 Cover the audit events and add the demonstration

- Size: medium
- Depends on: M1-S1-T07, M1-S2-T01, M1-S3-T04, M1-S3-T06b, M1-S3-T06c, M1-S3-T08
- Implements: SEC-9
- Read: docs/specs/security/security-controls.md section 4.3 "Logs and audit events"
- Files: change `tests/harness.ts`; create `tests/audit.test.ts`; create `scripts/demo-s3.ts`
- Gives:
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[], lines?: string[], transport?: WebPushTransport): Promise<TestGateway>`
- Uses:
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }` (M1-S1-T01)
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[], transport?: WebPushTransport): Promise<Outcome<App>>` (M1-S3-T06)
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(): Promise<TestIssuer>` (M1-S1-T06)
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[], transport?: WebPushTransport): Promise<TestGateway>` (M1-S3-T06)
  - `makeEnvelope` in `tests/envelope.ts`: `makeEnvelope(from: string, to: string, topic: string, deviceIds: string[]): Record<string, unknown>` (M1-S2-T10)
  - `startTestProvider` in `tests/provider.ts`: `startTestProvider(): Promise<TestProvider>` (M1-S3-T04)
  - `makeSubscription` in `tests/webpush-subscription.ts`: `makeSubscription(endpoint: string): { subscription: { endpoint: string; keys: { p256dh: string; auth: string } }; privateKey: Buffer; publicKey: Buffer; authSecret: Buffer }` (M1-S3-T06b)
  - `decryptPayload` in `tests/webpush-subscription.ts`: `decryptPayload(body: Buffer, privateKey: Buffer, publicKey: Buffer, authSecret: Buffer): string` (M1-S3-T06b)

**Goal.** One test shows that each action of the audit table writes its event. A script shows a push notification from a publish request to the provider, for APNs and for Web Push.

**Steps**
1. Change `tests/harness.ts`: `startTestGateway` takes an optional list of lines and an optional transport. The logger of the app writes each line into that list as well as to the standard output.
2. Create `tests/audit.test.ts` with the test of the table. It does each action of Table 1 of Security controls one time: open a session, reject a session, revoke an account, register a device, change a key, remove a device, change topic settings, reject a publish request and exceed a rate limit.
3. Create `scripts/demo-s3.ts`. The script starts a test issuer, a test provider and the app with a temporary data directory, a publish credential, the provider URLs, a manual clock and the transport `{ ca: provider.ca, resolve: () => Promise.resolve(["93.184.216.34"]), agent: provider.agent }`.
4. The script generates a VAPID key pair with `generateVAPIDKeys` of the `web-push` package and writes the private key into a file of mode `0600`. It sets `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY_FILE`, `VAPID_SUBJECT` `mailto:ops@example.org` and `WEBPUSH_ENDPOINT_ALLOWLIST` `localhost`.
5. It registers the device `a2-device-1` for `a2` with the platform `apns`, a device token and the header `Authorization: Bearer <token>`, sends a publish request to `a2` on the topic `alerts` without a session, advances the clock until the test provider records the APNs request, and prints `push notification sent for topic alerts`.
6. It registers the device `a2-device-2` for `a2` with the platform `webpush`, the header `Authorization: Bearer <token>`, a device public key of 32 bytes and the subscription of `makeSubscription(provider.webpushUrl)`, and it sends a publish request to `a2` on the topic `alerts` with the display text `display-marker-4`.
7. It advances the clock until the test provider records the Web Push request, decrypts the recorded bytes with `decryptPayload`, and prints `web push notification sent for topic alerts` and `payload text display-marker-4`.
8. It reads `/metrics`, prints the lines that start with `push_sent_total`, stops the app and exits with code 0.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-9: each action of the table writes its audit event` | `tests/audit.test.ts` | After the nine actions, the collected lines have the audit events `session_opened`, `session_rejected`, `account_revoked`, `device_registered`, `device_key_changed`, `device_removed`, `topic_settings_changed`, `publish_rejected` and `rate_limited`. Each request of the actions that carries a token has the header `Authorization: Bearer <token>`. |

**Acceptance**

```sh
bun test tests/audit.test.ts
bun run scripts/demo-s3.ts
bun run check
```

Expected: `1 pass`, `0 fail`; `web push notification sent for topic alerts`; exit code 0.

**Done when**
- [ ] `scripts/demo-s3.ts` writes no token and no secret.
- [ ] `scripts/demo-s3.ts` prints no endpoint of a subscription.
- [ ] The audit test reads the events from the logger and not from the store.

## Carried

None.

## Not by test

None.

## Sprint check

```sh
bun run check
bun test tests/history.test.ts tests/key-handover.test.ts tests/push-service.test.ts tests/apns.test.ts tests/fcm.test.ts tests/webpush-endpoint.test.ts tests/webpush.test.ts tests/webpush-results.test.ts tests/push-retries.test.ts tests/metrics.test.ts tests/audit.test.ts
```

Expected: exit code 0; `0 fail`.

## Demonstration

A person runs the script of the sprint and watches a push notification reach the test provider for APNs and for Web Push.

```sh
bun run scripts/demo-s3.ts
```

Expected: `push notification sent for topic alerts`, `web push notification sent for topic alerts`, `push_sent_total{platform="apns"} 1` and `push_sent_total{platform="webpush"} 1`.

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S3-T01 | none | The history is a plain module over the store. |
| M1-S3-T02 | none | The key handover extends the history module. |
| M1-S3-T03 | none | The push payload and the push service are plain modules. |
| M1-S3-T04 | none | The APNs adapter uses the built-in HTTP/2 client and cryptography. |
| M1-S3-T05 | none | The FCM adapter uses the built-in HTTP/2 client and cryptography. |
| M1-S3-T06 | none | The endpoint check and the subscription check are plain functions. |
| M1-S3-T06b | none | The adapter sends through the `web-push` package and adds no other library. |
| M1-S3-T06c | none | The answer mapping and the Topic rule are plain code over the package. |
| M1-S3-T07 | none | The retries extend the push service. |
| M1-S3-T08 | none | The metrics are a plain module with counters and gauges. |
| M1-S3-T09 | none | The audit test and the demonstration script need no skill. |
