# M1-S2 Devices and messaging

Milestone: M1 gateway
Sprint: M1-S2
Depends on: M1-S1
Requirements: PSH 7-9, 23; ENC 3-15; MSG 1-5, 7-44; CON 27; SEC 12
Specifications: docs/specs/messaging/messaging.md, docs/specs/push/push-notifications.md, docs/specs/encryption/end-to-end-encryption.md, docs/specs/connection/connection.md, docs/specs/security/security-controls.md
Tasks: 11
New dependencies: none

## Goal

A publisher and a client send messages to an account, and the gateway queues each message for every device of that account.
The devices receive the messages on their sessions, and the envelope of a message stays opaque.

## Prerequisites

The sprint M1-S1 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0.

## Deliveries

- D1: A device is removed with its pending messages, its token is encrypted at rest, and the key directory answers (M1-S2-T01)
- D2: A publisher sends a message with a publish request, and the devices receive it on their sessions (M1-S2-T02, M1-S2-T03, M1-S2-T04, M1-S2-T05, M1-S2-T06)
- D3: A client sends a message with a publish frame and receives a published frame (M1-S2-T08)
- D4: The gateway rejects a message for its topic settings, its rate limit or its envelope (M1-S2-T02, M1-S2-T09, M1-S2-T10)
- D5: The demonstration script sends a message from a publisher to a device (M1-S2-T11)

## Tasks

### M1-S2-T01 Remove devices and serve the key directory

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T07, M1-S1-T08
- Implements: PSH-7, PSH-8, PSH-9, PSH-23, ENC-3, ENC-4, ENC-5, ENC-6
- Read: docs/specs/push/push-notifications.md section 4.2 "The device token"; docs/specs/encryption/end-to-end-encryption.md section 4.1 "Device public keys"
- Files: change `src/devices/registry.ts`; change `src/devices/routes.ts`; create `src/devices/crypto.ts`; change `src/app.ts`; create `tests/device-keys.test.ts`
- Gives:
  - `DeviceKey` in `src/devices/registry.ts`: `interface DeviceKey { deviceId: string; publicKey: string }`
  - `DeviceRegistry` in `src/devices/registry.ts`: `interface DeviceRegistry { register(account: string, input: DeviceInput, address: string): Promise<Outcome<"created" | "updated">>; remove(account: string, deviceId: string): boolean; isRegistered(account: string, deviceId: string): boolean; keysOf(account: string): DeviceKey[] }`
  - `createDeviceRegistry` in `src/devices/registry.ts`: `createDeviceRegistry(store: Store, logger: Logger, platforms: string[], dataKey: CryptoKey): DeviceRegistry`
  - `importDataKey` in `src/devices/crypto.ts`: `importDataKey(hex: string): Promise<CryptoKey>`
  - `encryptToken` in `src/devices/crypto.ts`: `encryptToken(key: CryptoKey, token: string): Promise<string>`
  - `decryptToken` in `src/devices/crypto.ts`: `decryptToken(key: CryptoKey, stored: string): Promise<Outcome<string>>`
  - `keyRoutes` in `src/devices/routes.ts`: `keyRoutes(registry: DeviceRegistry, verifier: TokenVerifier): Route[]`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)
  - `TokenVerifier` in `src/auth/tokens.ts`: `interface TokenVerifier { verify(token: string): Promise<Outcome<Claims>> }` (M1-S1-T06)
  - `readBearerToken` in `src/auth/routes.ts`: `readBearerToken(req: Request): string | null` (M1-S1-T07)

**Goal.** A client removes a device with its pending messages. The device token is encrypted at rest, and the key directory gives the public keys.

**Steps**
1. Create `src/devices/crypto.ts` with `importDataKey`, `encryptToken` and `decryptToken`. The key is 32 bytes from the hexadecimal setting, and the token is encrypted with AES-256-GCM and a random nonce of 12 bytes. The stored form is the base64url of the nonce and the ciphertext.
2. `decryptToken` gives the token or `failure("decrypt", "The device token cannot be decrypted.")`. Change `src/devices/registry.ts`: `createDeviceRegistry` takes the data key, and `register` stores the result of `encryptToken`.
3. `remove(account, deviceId)` deletes the row of the device and gives false when the row does not exist. It deletes the rows of the device from `pending` and writes the audit event `device_removed`.
4. `keysOf(account)` gives the device identifiers and the public keys of the account, in the order of the identifiers.
5. Change `src/devices/routes.ts`: add `DELETE /v1/devices/:device_id`. It reads the connection token with `readBearerToken(req)` and verifies it with the verifier, where a token that is null is not valid. It removes the device of the account of the token and answers status 200 with `{"removed":true}` or status 404 with `{"error":"not_found"}`.
6. Add `keyRoutes` with `GET /v1/accounts/:account/keys`. It reads the connection token with `readBearerToken(req)` and verifies it with the verifier. A token that is null or not valid gets status 401 with `{"error":"unauthorized"}`. Otherwise it answers the list of `keysOf` with the keys `devices`, `device_id` and `public_key`.
7. The answer of the key directory holds no platform, no device token and no web push subscription.
8. Change `src/app.ts`: pass the data key from `importDataKey` to `createDeviceRegistry`, and add both routes to the router.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-7: another method is not accepted` | `tests/device-keys.test.ts` | A `POST` request to `/v1/devices/d1` gets status 405. |
| `PSH-8: a removed device loses its pending messages` | same | With a row for `d1` in `pending`, a `DELETE` request for `d1` with `Authorization: Bearer <token>` leaves no row for `d1` in `pending`. |
| `PSH-9: the removal of an unknown device gets 404` | same | A `DELETE` request for `d9` with `Authorization: Bearer <token>` gets status 404. |
| `PSH-23: the stored token is not the device token` | same | After the registration of `d1` with `Authorization: Bearer <token>` and the token `token-marker-1`, the column `token` of `d1` does not contain `token-marker-1`, and `decryptToken` gives `token-marker-1`. |
| `ENC-3: the key directory lists the keys of the account` | same | With `d1` and `d2` for `a1`, a `GET` request to `/v1/accounts/a1/keys` with `Authorization: Bearer <token>` gives both identifiers and their public keys. |
| `ENC-4: the key directory needs a token` | same | A `GET` request to `/v1/accounts/a1/keys` without an `Authorization` header gets status 401. |
| `ENC-5: the key directory has no token and no platform` | same | The answer of `GET /v1/accounts/a1/keys` with `Authorization: Bearer <token>` does not contain `token-marker-1` or `fcm`. |
| `ENC-6: an account without devices has an empty list` | same | A `GET` request to `/v1/accounts/a3/keys` with `Authorization: Bearer <token>` gets status 200 and the body `{"devices":[]}`. |

**Acceptance**

```sh
bun test tests/device-keys.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/devices/registry.ts` reads no device token in clear text.
- [ ] `keyRoutes` knows no device token.

### M1-S2-T02 Set the lifetime and the history of a topic

- Size: medium
- Depends on: M1-S1-T04, M1-S1-T05, M1-S1-T06, M1-S1-T07
- Implements: MSG-31, MSG-32, MSG-33, MSG-34, MSG-35, MSG-36, MSG-37, MSG-44
- Read: docs/specs/messaging/messaging.md section 4.4 "Topic settings"
- Files: create `src/messaging/topics.ts`; create `src/messaging/topic-routes.ts`; change `src/app.ts`; create `tests/topics.test.ts`
- Gives:
  - `TopicSettings` in `src/messaging/topics.ts`: `interface TopicSettings { ttlSeconds: number; history: boolean }`
  - `TopicSettingsStore` in `src/messaging/topics.ts`: `interface TopicSettingsStore { set(account: string, topic: string, settings: TopicSettings): void; get(account: string, topic: string): TopicSettings; remove(account: string, topic: string): void }`
  - `createTopicSettings` in `src/messaging/topics.ts`: `createTopicSettings(store: Store): TopicSettingsStore`
  - `lifetimeSeconds` in `src/messaging/topics.ts`: `lifetimeSeconds(settings: TopicSettings, requested: number | null): number`
  - `topicRoutes` in `src/messaging/topic-routes.ts`: `topicRoutes(settings: TopicSettingsStore, verifier: TokenVerifier, config: Config, logger: Logger): Route[]`
- Uses:
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)
  - `readJsonBody` in `src/http/respond.ts`: `readJsonBody(req: Request, limitBytes: number): Promise<Outcome<unknown>>` (M1-S1-T05)
  - `TokenVerifier` in `src/auth/tokens.ts`: `interface TokenVerifier { verify(token: string): Promise<Outcome<Claims>> }` (M1-S1-T06)
  - `checkCredential` in `src/auth/credentials.ts`: `checkCredential(value: string, hashes: string[]): boolean` (M1-S1-T07)
  - `readBearerToken` in `src/auth/routes.ts`: `readBearerToken(req: Request): string | null` (M1-S1-T07)

**Goal.** An operator sets the lifetime and the history flag of each topic, and the settings decide how long a message lives.

**Steps**
1. Create `src/messaging/topics.ts` with `TopicSettings`, `TopicSettingsStore`, `createTopicSettings` and `lifetimeSeconds`. `get` gives the row of `topic_settings` or the defaults `ttlSeconds` 604800 and `history` false.
2. `set` writes the row with `insert or replace`, and `remove` deletes it. `lifetimeSeconds` gives `requested` when it is a number below `settings.ttlSeconds`, and otherwise `settings.ttlSeconds`.
3. Create `src/messaging/topic-routes.ts` with `topicRoutes`. The routes are `PUT /v1/accounts/:account/topics/:topic` and `GET /v1/accounts/:account/topics/:topic`.
4. `PUT` needs an operator credential: the header `Authorization: Bearer <value>` must pass `checkCredential` against `config.operatorCredentials`. Otherwise the answer is status 401 with `{"error":"unauthorized"}`.
5. `PUT` reads the body with `readJsonBody(req, 131072)`. `ttl_seconds` must be an integer from 1 to 2592000 and `history` must be a boolean. Otherwise the answer is status 400 with `{"error":"bad_request"}`.
6. A valid `PUT` stores the settings, writes the audit event `topic_settings_changed` and answers status 200 with the keys `account`, `topic`, `ttl_seconds` and `history`.
7. `GET` reads the header value with `readBearerToken(req)`. It needs a connection token for the account of the path that the verifier accepts, or an operator credential that passes `checkCredential`. Without a valid credential the answer is status 401. Otherwise the answer is status 200 with the settings of `get`.
8. Add the routes to the router in `src/app.ts`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-31: another method is not accepted` | `tests/topics.test.ts` | A `POST` request to `/v1/accounts/a1/topics/alerts` gets status 405. |
| `MSG-32: settings without an operator credential get 401` | same | A `PUT` request without an `Authorization` header gets status 401. |
| `MSG-33: a lifetime over 30 days gets 400` | same | A `PUT` request with `ttl_seconds` 2592001 gets status 400. |
| `MSG-34: a topic without settings has the defaults` | same | `get("a1", "chat")` gives `ttlSeconds` 604800 and `history` false. |
| `MSG-35: the lifetime of a message is the lifetime of the topic` | same | `lifetimeSeconds({ ttlSeconds: 3600, history: false }, null)` is 3600. |
| `MSG-36: a shorter time to live is kept` | same | `lifetimeSeconds({ ttlSeconds: 3600, history: false }, 60)` is 60, and with 7200 it is 3600. |
| `MSG-37: the settings of a topic are returned` | same | After a `PUT` with `ttl_seconds` 3600, a `GET` request with `Authorization: Bearer <token>` for `a1` gives the body `{"account":"a1","topic":"alerts","ttl_seconds":3600,"history":false}`. |
| `MSG-44: settings without a token get 401` | same | A `GET` request without an `Authorization` header gets status 401. |

**Acceptance**

```sh
bun test tests/topics.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/topics.ts` names no HTTP status.
- [ ] The default lifetime is one constant in `src/messaging/topics.ts`.

### M1-S2-T03 Create the queue and the sequence numbers

- Size: medium
- Depends on: M1-S1-T04
- Implements: MSG-14, MSG-15, MSG-16, MSG-17, MSG-18
- Read: docs/specs/messaging/messaging.md section 4.5 "The states of a pending message"; docs/specs/messaging/messaging.md section 4.6 "The queue"
- Files: create `src/messaging/queue.ts`; create `tests/queue.test.ts`
- Gives:
  - `QueuedMessage` in `src/messaging/queue.ts`: `interface QueuedMessage { messageId: string; deviceId: string; sender: string; account: string; topic: string; sequence: number; envelope: string; displayText: string | null; expiresAt: number }`
  - `Queue` in `src/messaging/queue.ts`: `interface Queue { nextSequence(account: string, topic: string): number; enqueue(message: NewMessage, deviceIds: string[]): void; pendingFor(deviceId: string): QueuedMessage[]; remove(messageId: string, deviceId: string): boolean; expire(now: number): QueuedMessage[]; count(): number }`
  - `NewMessage` in `src/messaging/queue.ts`: `type NewMessage = Omit<QueuedMessage, "deviceId">`
  - `createQueue` in `src/messaging/queue.ts`: `createQueue(store: Store): Queue`
- Uses:
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)

**Goal.** The gateway numbers the messages of each account and topic and keeps one list of pending messages for each device.

**Steps**
1. Create `src/messaging/queue.ts` with `QueuedMessage`, `Queue` and `createQueue`. `nextSequence` reads `last_value` from `sequences`, adds 1 and writes the new value back with `insert or replace`, in one transaction.
2. `enqueue` writes one row into `pending` for each device identifier, with the same message identifier, sender, account, topic, sequence, envelope, display text and expiry time.
3. `pendingFor(deviceId)` gives the rows of the device in the order of `sequence`. The `displayText` value is null when the column is empty.
4. `remove(messageId, deviceId)` deletes the row and gives false when the row does not exist.
5. `expire(now)` deletes the rows with `expires_at` below `now` and gives the deleted rows in the order of `sequence`.
6. `count()` gives the number of rows in `pending`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-14: the sequence numbers of a topic increase by one` | `tests/queue.test.ts` | Two calls of `nextSequence("a1", "alerts")` give 1 and 2, and a call for `chat` gives 1. |
| `MSG-15: a message is queued for each device` | same | After `enqueue` with the devices `d1` and `d2`, `pendingFor("d1")` and `pendingFor("d2")` each have one row with the message identifier `m1`. |
| `MSG-16: a device that registers later gets no pending message` | same | After `enqueue` for `d1`, `pendingFor("d3")` is empty. |
| `MSG-17: a pending message stays until a receipt or the expiry` | same | After `enqueue` with `expiresAt` 61000, `remove("m1", "d1")` is true and `pendingFor("d1")` is empty, and `pendingFor("d2")` still has the row. |
| `MSG-18: an expired message leaves the queue` | same | After `enqueue` with `expiresAt` 61000, `expire(62000)` gives the two rows and `count()` is 0. |

**Acceptance**

```sh
bun test tests/queue.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/queue.ts` has no SQL statement outside its functions.
- [ ] `nextSequence` uses one transaction.

### M1-S2-T04 Accept publish requests

- Size: medium
- Depends on: M1-S1-T05, M1-S1-T06, M1-S1-T07, M1-S2-T01, M1-S2-T02, M1-S2-T03
- Implements: MSG-1, MSG-2, MSG-3, MSG-4, MSG-5, MSG-7, MSG-8, MSG-9
- Read: docs/specs/messaging/messaging.md section 4.2 "Two ways to send a message"; docs/specs/messaging/messaging.md section 4.3 "The publish policy"
- Files: create `src/auth/policy.ts`; create `src/messaging/publish.ts`; create `src/messaging/publish-routes.ts`; change `src/app.ts`; create `tests/publish.test.ts`
- Gives:
  - `PublishPolicy` in `src/auth/policy.ts`: `interface PublishPolicy { allows(credentialHash: string, account: string, topic: string): boolean }`
  - `parsePolicy` in `src/auth/policy.ts`: `parsePolicy(text: string): Outcome<PublishPolicy>`
  - `PublishInput` in `src/messaging/publish.ts`: `interface PublishInput { sender: string; to: string; topic: string; envelope: unknown; idempotencyKey: string; ttlSeconds: number | null; displayText: string | null }`
  - `PublishResult` in `src/messaging/publish.ts`: `interface PublishResult { id: string; sequence: number }`
  - `Publisher` in `src/messaging/publish.ts`: `interface Publisher { submit(input: PublishInput): Outcome<PublishResult> }`
  - `PublisherDeps` in `src/messaging/publish.ts`: `interface PublisherDeps { queue: Queue; topics: TopicSettingsStore; devices: DeviceRegistry; clock: Clock; logger: Logger }`
  - `createPublisher` in `src/messaging/publish.ts`: `createPublisher(deps: PublisherDeps): Publisher`
  - `publishRoutes` in `src/messaging/publish-routes.ts`: `publishRoutes(publisher: Publisher, policy: PublishPolicy, config: Config, logger: Logger): Route[]`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>` (M1-S1-T01)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)
  - `readJsonBody` in `src/http/respond.ts`: `readJsonBody(req: Request, limitBytes: number): Promise<Outcome<unknown>>` (M1-S1-T05)
  - `checkCredential` in `src/auth/credentials.ts`: `checkCredential(value: string, hashes: string[]): boolean` (M1-S1-T07)
  - `DeviceRegistry` in `src/devices/registry.ts`: `interface DeviceRegistry { register(account: string, input: DeviceInput, address: string): Promise<Outcome<"created" | "updated">>; remove(account: string, deviceId: string): boolean; isRegistered(account: string, deviceId: string): boolean; keysOf(account: string): DeviceKey[] }` (M1-S2-T01)
  - `TopicSettingsStore` in `src/messaging/topics.ts`: `interface TopicSettingsStore { set(account: string, topic: string, settings: TopicSettings): void; get(account: string, topic: string): TopicSettings; remove(account: string, topic: string): void }` (M1-S2-T02)
  - `lifetimeSeconds` in `src/messaging/topics.ts`: `lifetimeSeconds(settings: TopicSettings, requested: number | null): number` (M1-S2-T02)
  - `Queue` in `src/messaging/queue.ts`: `interface Queue { nextSequence(account: string, topic: string): number; enqueue(message: NewMessage, deviceIds: string[]): void; pendingFor(deviceId: string): QueuedMessage[]; remove(messageId: string, deviceId: string): boolean; expire(now: number): QueuedMessage[]; count(): number }` (M1-S2-T03)

**Goal.** A publisher with a credential and a rule of the policy sends a message. The gateway queues it for each device of the account.

**Steps**
1. Create `src/auth/policy.ts` with `PublishPolicy` and `parsePolicy`. The text is a JSON array of rules with the keys `credential`, `account` and `topics`. `allows` is true when a rule has the same credential hash, an account of `*` or the account, and a topic list with `*` or the topic.
2. An empty array is a policy that permits nothing. A text that is not an array of rules gives `failure("policy", "The publish policy is not valid.")`.
3. Create `src/messaging/publish.ts` with `PublishInput`, `PublishResult`, `Publisher`, `PublisherDeps` and `createPublisher`. The account of `to` must match `[A-Za-z0-9_-]{1,64}` and the topic must match `[a-z0-9][a-z0-9._-]{0,63}`. Otherwise the result is `failure("bad_request", "The message is not valid.")`.
4. `submit` gives `failure("not_found", "The account has no device.")` when `devices.keysOf(to)` is empty. Otherwise it takes the next sequence number, computes the expiry time with `lifetimeSeconds` and `clock.now()`, and enqueues one row for each device with a new UUID as the message identifier.
5. A `ttlSeconds` above the lifetime of the topic gives `failure("bad_request", "The message is not valid.")`. A valid message gives `success` with the identifier and the sequence number.
6. Create `src/messaging/publish-routes.ts` with `publishRoutes`. The route is `POST /v1/messages`. It reads the body with `readJsonBody(req, 131072)`: the keys `to`, `topic`, `envelope` and `idempotency_key`, and the optional keys `ttl_seconds` and `display_text`.
7. The route checks the credential of the `Authorization` header with `checkCredential` against `config.publishCredentials`. Without a valid credential the answer is status 401 with `{"error":"unauthorized"}`. Without a rule of the policy the answer is status 403 with `{"error":"forbidden"}`.
8. Otherwise the route calls `submit` and answers status 202 with the keys `id` and `sequence`. A failure answers with its reason as the value of `error`: `bad_request` 400, `not_found` 404, `too_large` 413, `conflict` 409, `rate_limited` 429. Each rejected request writes the audit event `publish_rejected`. Add the route to the router in `src/app.ts`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-1: another method is not accepted` | `tests/publish.test.ts` | A `GET` request to `/v1/messages` gets status 405. |
| `MSG-2: a request without a publish credential gets 401` | same | A `POST` request without an `Authorization` header gets status 401. |
| `MSG-3: a credential without a rule gets 403` | same | With a rule for `a1` only, a publish request to `a2` gets status 403. |
| `MSG-4: an empty policy rejects every request` | same | With `PUBLISH_POLICY=[]`, a publish request with a valid credential gets status 403. |
| `MSG-5: an invalid topic gets 400` | same | A publish request with the topic `Alerts!` gets status 400. |
| `MSG-7: a time to live above the topic lifetime gets 400` | same | With the lifetime of `alerts` at 3600 seconds, a publish request with `ttl_seconds` 7200 gets status 400. |
| `MSG-8: an account without a device gets 404` | same | A publish request to `a3` gets status 404. |
| `MSG-9: a valid request gets 202 with the identifier and the sequence` | same | A valid publish request gets status 202 and a body with the keys `id` and `sequence` 1. |

**Acceptance**

```sh
bun test tests/publish.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/publish.ts` names no HTTP status.
- [ ] `src/auth/policy.ts` compares the hash of a credential and never the credential.

### M1-S2-T05 Keep the idempotency keys

- Size: small
- Depends on: M1-S1-T04, M1-S2-T04
- Implements: MSG-10, MSG-11, MSG-12, MSG-13
- Read: docs/specs/messaging/messaging.md section 4.10 "Idempotency"
- Files: create `src/messaging/idempotency.ts`; change `src/messaging/publish.ts`; change `src/app.ts`; create `tests/idempotency.test.ts`
- Gives:
  - `IdempotencyStore` in `src/messaging/idempotency.ts`: `interface IdempotencyStore { find(sender: string, key: string): { messageId: string; sequence: number; envelopeHash: string } | null; save(sender: string, key: string, messageId: string, sequence: number, envelopeHash: string): void; purge(olderThan: number): void }`
  - `createIdempotencyStore` in `src/messaging/idempotency.ts`: `createIdempotencyStore(store: Store): IdempotencyStore`
  - `PublisherDeps` in `src/messaging/publish.ts`: `interface PublisherDeps { queue: Queue; topics: TopicSettingsStore; devices: DeviceRegistry; idempotency: IdempotencyStore; clock: Clock; logger: Logger }`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)

**Goal.** A sender that repeats a message with the same idempotency key gets the first message. A key that the sender used with another envelope is a conflict.

**Steps**
1. Create `src/messaging/idempotency.ts` with `IdempotencyStore` and `createIdempotencyStore`. The envelope hash is the SHA-256 of `JSON.stringify(envelope)` in hexadecimal.
2. `find` gives the row of the sender and the key or null. `save` writes the row with `insert or replace` and the time of the clock. `purge(olderThan)` deletes the rows with `created_at` below the value.
3. Change `src/messaging/publish.ts`: `PublisherDeps` gets `idempotency`. `submit` calls `find` before it assigns the identifier.
4. A key that the sender used with the same envelope hash gives the identifier and the sequence number of the first message, and it queues nothing.
5. A key that the sender used with another envelope hash gives `failure("conflict", "The idempotency key is already used.")`.
6. A new key is saved after the message is queued, and `submit` purges the keys that are older than 24 hours. Change `src/app.ts` to pass the store.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-10: two messages have different identifiers` | `tests/idempotency.test.ts` | Two publish requests with the keys `k1` and `k2` give two different `id` values. |
| `MSG-11: the same key and envelope give the same message` | same | A second publish request with the key `k1` and the same envelope gets status 202, the same `id`, and the queue has one row for `d1`. |
| `MSG-12: the same key with another envelope gets 409` | same | A second publish request with the key `k1` and another envelope gets status 409. |
| `MSG-13: a key older than 24 hours is not kept` | same | After the clock advances 24 hours, a publish request with the key `k1` and the same envelope gets a new `id`. |

**Acceptance**

```sh
bun test tests/idempotency.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/idempotency.ts` stores no envelope.
- [ ] The envelope hash uses the same serialization as the queue.

### M1-S2-T06 Deliver the pending messages on a session

- Size: medium
- Depends on: M1-S1-T12, M1-S2-T03
- Implements: MSG-20, MSG-21, MSG-22
- Read: docs/specs/messaging/messaging.md section 4.7 "Delivery and receipts"
- Files: create `src/messaging/delivery.ts`; change `src/session/sessions.ts`; change `src/app.ts`; create `tests/delivery.test.ts`
- Gives:
  - `Delivery` in `src/messaging/delivery.ts`: `interface Delivery { deliver(ws: Socket, deviceId: string): void; onReceipt(deviceId: string, messageId: string): void; onClose(deviceId: string): void; sweep(): void }`
  - `DeliveryDeps` in `src/messaging/delivery.ts`: `interface DeliveryDeps { queue: Queue; clock: Clock }`
  - `createDelivery` in `src/messaging/delivery.ts`: `createDelivery(deps: DeliveryDeps): Delivery`
  - `SessionDeps` in `src/session/sessions.ts`: `interface SessionDeps { config: Config; clock: Clock; verifier: TokenVerifier; devices: DeviceRegistry; logger: Logger; limiter: ConnectionLimiter; revocation: Revocation; delivery: Delivery }`
- Uses:
  - `createSessions` in `src/session/sessions.ts`: `createSessions(deps: SessionDeps): Sessions` (M1-S1-T10)
  - `sendFrame` in `src/session/sessions.ts`: `sendFrame(ws: Socket, frame: unknown, limitBytes: number): void` (M1-S1-T12)
  - `Queue` in `src/messaging/queue.ts`: `interface Queue { nextSequence(account: string, topic: string): number; enqueue(message: NewMessage, deviceIds: string[]): void; pendingFor(deviceId: string): QueuedMessage[]; remove(messageId: string, deviceId: string): boolean; expire(now: number): QueuedMessage[]; count(): number }` (M1-S2-T03)

**Goal.** An open session receives the pending messages of its device in sequence order. At most 32 messages without a receipt are in flight.

**Steps**
1. Create `src/messaging/delivery.ts` with `Delivery`, `DeliveryDeps` and `createDelivery`. The delivery keeps for each open device its socket and the identifiers of the messages in flight.
2. `deliver(ws, deviceId)` reads `queue.pendingFor(deviceId)` and sends the messages that are not in flight, in the order of the sequence numbers, until 32 messages are in flight.
3. Each message goes in a frame of the type `message` with the keys `id`, `from`, `topic`, `sequence`, `envelope` and `expires_at`. The `id` is the message identifier, `from` is the sender, `expires_at` is the expiry time in milliseconds and `envelope` is the parsed envelope.
4. `onReceipt(deviceId, messageId)` removes the message from the in-flight list and calls `deliver` again for the device. `onClose(deviceId)` forgets the socket and the in-flight list of the device.
5. `sweep` calls `queue.expire(clock.now())`, so that an expired message is not delivered.
6. Change `src/session/sessions.ts`: `SessionDeps` gets `delivery`. After a session becomes open, the registry calls `delivery.deliver(ws, deviceId)`, a `receipt` frame goes to `delivery.onReceipt`, and the close of a session calls `delivery.onClose`.
7. Change `src/app.ts`: create the delivery with the queue, pass it to `createSessions`, and call `delivery.sweep()` in the sweep of the app.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-20: the pending messages arrive in sequence order` | `tests/delivery.test.ts` | After three messages on `alerts` and `chat` are queued for `d1`, the session of `d1` receives three `message` frames with the sequences 1, 2 and 3. |
| `MSG-21: a message frame has its six keys` | same | The first `message` frame has the keys `id`, `from`, `topic`, `sequence`, `envelope` and `expires_at`, and the `envelope` value equals the published envelope. |
| `MSG-22: at most 32 messages are in flight` | same | With 40 queued messages and no receipt, the session receives 32 `message` frames, and after one receipt it receives one more. |

**Acceptance**

```sh
bun test tests/delivery.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/delivery.ts` sends every frame through `sendFrame`.
- [ ] The delivery keeps no copy of an envelope.

### M1-S2-T07 Handle receipts, repeated delivery and push requests

- Size: medium
- Depends on: M1-S2-T03, M1-S2-T04, M1-S2-T06
- Implements: MSG-19, MSG-23, MSG-24, MSG-25, MSG-26, MSG-27, MSG-28, CON-27
- Read: docs/specs/messaging/messaging.md section 4.7 "Delivery and receipts"; docs/specs/messaging/messaging.md section 4.9 "Push fallback"
- Files: create `src/messaging/push-requests.ts`; change `src/messaging/delivery.ts`; change `src/messaging/publish.ts`; change `src/session/sessions.ts`; change `src/app.ts`; create `tests/receipts.test.ts`
- Gives:
  - `PushRequest` in `src/messaging/push-requests.ts`: `interface PushRequest { deviceId: string; message: QueuedMessage; at: number }`
  - `PushRequests` in `src/messaging/push-requests.ts`: `interface PushRequests { request(deviceId: string, message: QueuedMessage): void; take(now: number): PushRequest[] }`
  - `createPushRequests` in `src/messaging/push-requests.ts`: `createPushRequests(clock: Clock): PushRequests`
  - `DeliveryDeps` in `src/messaging/delivery.ts`: `interface DeliveryDeps { queue: Queue; clock: Clock; pushRequests: PushRequests }`
  - `PublisherDeps` in `src/messaging/publish.ts`: `interface PublisherDeps { queue: Queue; topics: TopicSettingsStore; devices: DeviceRegistry; idempotency: IdempotencyStore; sessions: Sessions; pushRequests: PushRequests; clock: Clock; logger: Logger }`
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions { open(ws: Socket): void; message(ws: Socket, data: string | Uint8Array): Promise<void>; close(ws: Socket): void; sweep(): void; closeAccount(account: string, code: number): void; count(account: string): number; has(deviceId: string): boolean; closeAll(code: number): void }`
- Uses:
  - `createDelivery` in `src/messaging/delivery.ts`: `createDelivery(deps: DeliveryDeps): Delivery` (M1-S2-T06)
  - `createPublisher` in `src/messaging/publish.ts`: `createPublisher(deps: PublisherDeps): Publisher` (M1-S2-T04)
  - `QueuedMessage` in `src/messaging/queue.ts`: `interface QueuedMessage { messageId: string; deviceId: string; sender: string; account: string; topic: string; sequence: number; envelope: string; displayText: string | null; expiresAt: number }` (M1-S2-T03)
  - `Queue` in `src/messaging/queue.ts`: `interface Queue { nextSequence(account: string, topic: string): number; enqueue(message: NewMessage, deviceIds: string[]): void; pendingFor(deviceId: string): QueuedMessage[]; remove(messageId: string, deviceId: string): boolean; expire(now: number): QueuedMessage[]; count(): number }` (M1-S2-T03)

**Goal.** A receipt removes a pending message, and a message without a receipt is sent again. A device without a session gets a push request.

**Steps**
1. Create `src/messaging/push-requests.ts` with `PushRequest`, `PushRequests` and `createPushRequests`. `request` ignores a message whose `expiresAt` is below `clock.now()` and otherwise appends the request with the time of the clock. `take(now)` gives the requests with `at` up to `now` and removes them.
2. Change `src/session/sessions.ts`: `Sessions` gets `has(deviceId)`, which is true when a session of the device is open.
3. Change `src/messaging/publish.ts`: `PublisherDeps` gets `sessions` and `pushRequests`. After the queue, `submit` calls `pushRequests.request(deviceId, message)` for each device where `sessions.has(deviceId)` is false.
4. Change `src/messaging/delivery.ts`: `DeliveryDeps` gets `pushRequests`, and each message in flight keeps the time of its first send and a flag for the push request.
5. `sweep` sends a message in flight again when 30 seconds have passed after its first send, and it calls `pushRequests.request(deviceId, message)` one time for that message.
6. `onReceipt` removes the message from the queue with `queue.remove(messageId, deviceId)` and from the in-flight list. A receipt for a message that is not in the queue for the device changes nothing.
7. `onClose(deviceId)` forgets the socket and the in-flight list. The pending messages stay in the queue.
8. Change `src/app.ts`: create the push requests and pass them and the sessions to `createPublisher` and `createDelivery`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-23: a client sends a receipt after it stores the message` | `tests/receipts.test.ts` | A test client that receives a `message` frame and stores it sends `{"type":"receipt","id":"<id>"}` with the same `id`. |
| `MSG-24: a receipt removes the pending message` | same | After the receipt for `m1`, `pendingFor("d1")` is empty and `pendingFor("d2")` has one row. |
| `MSG-25: a message without a receipt is sent again after 30 seconds` | same | After the clock advances 30 seconds and the app sweeps, the session receives the same `message` frame again. |
| `MSG-26: a receipt for an unknown message changes nothing` | same | A `receipt` frame for `m9` leaves the session open, and `pendingFor("d1")` has one row. |
| `MSG-27: a device without a session gets a push request` | same | After a publish to `a1` with no session for `d1`, `take(now)` gives one request for `d1`. |
| `MSG-28: a late receipt gives a push request` | same | With an open session for `d1` and no receipt, after 30 seconds of the clock and a sweep, `take(now)` gives one request for `d1`. |
| `MSG-19: an expired message gives no push request` | same | A publish with `ttl_seconds` 1 and no session gives no request after the clock advances 2 seconds. |
| `CON-27: a closed session keeps the pending messages` | same | After the session of `d1` closes without a receipt, `pendingFor("d1")` has one row, and a new session for `d1` receives the message. |

**Acceptance**

```sh
bun test tests/receipts.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/push-requests.ts` keeps no request for an expired message.
- [ ] A push request holds no device token.

### M1-S2-T08 Accept the publish frame of a client

- Size: medium
- Depends on: M1-S2-T04, M1-S2-T07
- Implements: MSG-38, MSG-39, MSG-40, MSG-41, MSG-42, MSG-43
- Read: docs/specs/messaging/messaging.md section 4.2 "Two ways to send a message"; docs/specs/messaging/messaging.md section 4.11 "The answers to a client"
- Files: change `src/session/sessions.ts`; change `src/app.ts`; create `tests/publish-frame.test.ts`
- Gives:
  - `FrameHandlers` in `src/session/sessions.ts`: `interface FrameHandlers { publish(account: string, frame: Frame): Outcome<PublishResult> }`
  - `SessionDeps` in `src/session/sessions.ts`: `interface SessionDeps { config: Config; clock: Clock; verifier: TokenVerifier; devices: DeviceRegistry; logger: Logger; limiter: ConnectionLimiter; revocation: Revocation; delivery: Delivery; handlers: FrameHandlers }`
- Uses:
  - `PublishInput` in `src/messaging/publish.ts`: `interface PublishInput { sender: string; to: string; topic: string; envelope: unknown; idempotencyKey: string; ttlSeconds: number | null; displayText: string | null }` (M1-S2-T04)
  - `Frame` in `src/session/frames.ts`: `interface Frame { type: string; [key: string]: unknown }` (M1-S1-T10)
  - `PublishResult` in `src/messaging/publish.ts`: `interface PublishResult { id: string; sequence: number }` (M1-S2-T04)

**Goal.** A client sends a message on its session with a publish frame. The gateway answers with a published frame or an error frame.

**Steps**
1. Change `src/session/sessions.ts`: `SessionDeps` gets `handlers`, and a `publish` frame in the state `open` goes to `handlers.publish(account, frame)`.
2. The session reads the keys `id`, `to`, `topic`, `envelope`, `idempotency_key`, `ttl_seconds` and `display_text` from the frame. The sender is the account of the session.
3. On a success the gateway sends a `published` frame with the keys `id`, `message_id` and `sequence`: the request identifier, the message identifier and the sequence number of the result.
4. On a failure the gateway sends an `error` frame with the keys `id`, `code` and `status`: the request identifier, the reason of the failure and its status. The session stays open.
5. The statuses are `bad_request` 400, `unauthorized` 401, `forbidden` 403, `not_found` 404, `conflict` 409, `too_large` 413 and `rate_limited` 429.
6. Change `src/app.ts`: the handler builds a `PublishInput` from the frame and calls `publisher.submit`. The credential check and the policy check do not run for a frame.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-38: the sender is the account of the session` | `tests/publish-frame.test.ts` | A `publish` frame from a session of `a1` to `a2` gives a `message` frame for the device of `a2` whose `from` value is `a1`. |
| `MSG-39: a publish frame gets the checks of a publish request` | same | A `publish` frame with the topic `Alerts!` gets an `error` frame with the code `bad_request`, and a frame to an account without a device gets the code `not_found`. |
| `MSG-40: an accepted publish frame gets a published frame` | same | A valid `publish` frame gets a frame with the type `published`. |
| `MSG-41: a rejected publish frame keeps the session open` | same | After an `error` frame for an invalid topic, a valid `publish` frame on the same session gets a `published` frame. |
| `MSG-42: the published frame has three keys` | same | The `published` frame for the request identifier `r1` has `id` `r1`, a `message_id` and a `sequence`. |
| `MSG-43: the error frame has three keys` | same | The `error` frame for the request identifier `r1` has `id` `r1`, the code `bad_request` and the status 400. |

**Acceptance**

```sh
bun test tests/publish-frame.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/session/sessions.ts` reads no publish credential.
- [ ] An `error` frame holds no message text.

### M1-S2-T09 Limit the rate of sending

- Size: medium
- Depends on: M1-S1-T05, M1-S2-T07
- Implements: MSG-29, MSG-30, SEC-12
- Read: docs/specs/messaging/messaging.md section 5 "Requirements"; docs/specs/security/security-controls.md section 4.4 "Rate limits"
- Files: create `src/messaging/rate-limit.ts`; change `src/messaging/publish.ts`; change `src/http/respond.ts`; change `src/app.ts`; create `tests/publish-limits.test.ts`
- Gives:
  - `MessageLimiter` in `src/messaging/rate-limit.ts`: `interface MessageLimiter { allow(sender: string, account: string): Outcome<true> }`
  - `createMessageLimiter` in `src/messaging/rate-limit.ts`: `createMessageLimiter(clock: Clock, perSender: number, perAccount: number): MessageLimiter`
  - `PublisherDeps` in `src/messaging/publish.ts`: `interface PublisherDeps { queue: Queue; topics: TopicSettingsStore; devices: DeviceRegistry; idempotency: IdempotencyStore; sessions: Sessions; pushRequests: PushRequests; limiter: MessageLimiter; clock: Clock; logger: Logger }`
- Uses:
  - `createPublisher` in `src/messaging/publish.ts`: `createPublisher(deps: PublisherDeps): Publisher` (M1-S2-T04)
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)

**Goal.** The gateway rejects a message when its sender or its recipient account exceeds the rate limit. The answer tells the sender when to try again.

**Steps**
1. Create `src/messaging/rate-limit.ts` with `MessageLimiter` and `createMessageLimiter`. It counts the messages of each sender and of each account in the last minute of the clock.
2. `allow` gives `failure("rate_limited", "The sender sends too many messages.")` above `perSender` for the sender, and `failure("rate_limited", "The account receives too many messages.")` above `perAccount` for the account.
3. Change `src/messaging/publish.ts`: `PublisherDeps` gets `limiter`, and `submit` calls `limiter.allow(sender, to)` before it reads the idempotency key.
4. Change `src/http/respond.ts`: `jsonResponse` adds the header `Retry-After` with the value `60` when the status is 429.
5. Change `src/app.ts`: pass the limiter to `createPublisher`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-29: the 121st message of a sender in a minute gets 429` | `tests/publish-limits.test.ts` | After 120 publish requests with one credential in one minute, the next gets status 429. |
| `MSG-30: the 601st message of an account in a minute gets 429` | same | With 6 credentials in the policy, after 600 publish requests to `a1` in one minute, the next gets status 429. |
| `SEC-12: an answer with 429 has the Retry-After header` | same | The answer with status 429 has the header `Retry-After` with the value `60`. |

**Acceptance**

```sh
bun test tests/publish-limits.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/messaging/rate-limit.ts` counts only accepted messages.
- [ ] The value of `Retry-After` is one constant.

### M1-S2-T10 Check the envelope of a message

- Size: medium
- Depends on: M1-S2-T01, M1-S2-T09
- Implements: ENC-7, ENC-8, ENC-9, ENC-10, ENC-11, ENC-12
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.2 "The envelope"; docs/specs/encryption/end-to-end-encryption.md section 4.3 "The checks of the gateway"
- Files: create `src/encryption/envelope.ts`; create `tests/envelope.ts`; change `src/messaging/publish.ts`; create `tests/envelope-checks.test.ts`
- Gives:
  - `checkEnvelope` in `src/encryption/envelope.ts`: `checkEnvelope(envelope: unknown, sender: string, account: string, topic: string, deviceIds: string[]): Outcome<true>`
  - `makeEnvelope` in `tests/envelope.ts`: `makeEnvelope(from: string, to: string, topic: string, deviceIds: string[]): Record<string, unknown>`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>` (M1-S1-T01)

**Goal.** The gateway checks the fields, the sizes and the recipient list of an envelope before it queues the message.

**Steps**
1. Create `src/encryption/envelope.ts` with `checkEnvelope`. It works on the parsed envelope and gives `success(true)`, `failure("bad_request", "The envelope is not valid.")` or `failure("too_large", "The envelope is too large.")`.
2. The size of `JSON.stringify(envelope)` is at most 49152 bytes.
3. The fields `v` 1, `alg` `hpke-x25519-hkdf-sha256-aes256gcm`, `from`, `to` and `topic` must be present, and `from`, `to` and `topic` must equal the sender, the account and the topic of the message.
4. The `ciphertext` value must be base64url and at least 17 bytes after decoding.
5. The `recipients` value must be an array with one entry for each device identifier of the account, in the order of the identifiers, and with no other entry.
6. Each entry must have `device_id` equal to the identifier, `enc` of 32 bytes in base64url and `wrapped_key` of 48 bytes in base64url.
7. Change `src/messaging/publish.ts`: `submit` calls `checkEnvelope` with the devices of the account before it queues the message. The reason `too_large` gives status 413.
8. Create `tests/envelope.ts` with `makeEnvelope`. It builds an envelope with `v` 1, the algorithm `hpke-x25519-hkdf-sha256-aes256gcm`, `from`, `to`, `topic`, a `ciphertext` of 32 random bytes in base64url and one recipient for each device with a random `enc` of 32 bytes and a random `wrapped_key` of 48 bytes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-7: an envelope over 48 KiB gets 413` | `tests/envelope-checks.test.ts` | A publish request with an envelope of 49153 bytes gets status 413. |
| `ENC-8: an envelope without the algorithm gets 400` | same | A publish request with an envelope without `alg` gets status 400. |
| `ENC-9: an envelope of another sender gets 400` | same | A `publish` frame from a session of `a1` with the `from` value `a2` gets an `error` frame with the code `bad_request`. |
| `ENC-10: an envelope with a missing device gets 400` | same | With the devices `d1` and `d2`, a publish request with a recipient for `d1` only gets status 400. |
| `ENC-11: an enc value of 31 bytes gets 400` | same | A publish request with an `enc` value of 31 bytes gets status 400. |
| `ENC-12: a ciphertext that is not base64url gets 400` | same | A publish request with the `ciphertext` value `***` gets status 400. |

**Acceptance**

```sh
bun test tests/envelope-checks.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/encryption/envelope.ts` decodes no ciphertext.
- [ ] `src/encryption/envelope.ts` imports nothing from the messaging module.

### M1-S2-T11 Keep the envelope opaque and add the demonstration

- Size: medium
- Depends on: M1-S1-T01, M1-S1-T05, M1-S1-T06, M1-S2-T04, M1-S2-T10
- Implements: ENC-13, ENC-14, ENC-15
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.4 "Opacity of the gateway"
- Files: create `tests/opacity.test.ts`; create `scripts/demo-s2.ts`
- Gives: none
- Uses:
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }` (M1-S1-T01)
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[]): Promise<Outcome<App>>` (M1-S1-T05)
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(): Promise<TestIssuer>` (M1-S1-T06)
  - `makeEnvelope` in `tests/envelope.ts`: `makeEnvelope(from: string, to: string, topic: string, deviceIds: string[]): Record<string, unknown>` (M1-S2-T10)

**Goal.** The tests show that the gateway stores and sends the envelope without a change. A script shows a message from a publisher to a device.

**Steps**
1. Create `tests/opacity.test.ts` with the three tests of the table. Each test uses the harness and `makeEnvelope`.
2. Create `scripts/demo-s2.ts`. The script starts a test issuer and the app with a temporary data directory, a publish credential, an operator credential and a manual clock.
3. It registers the device `a2-device-1` for the account `a2` with an HTTP request and the header `Authorization: Bearer <token>` of `a2`, and it opens a session for that device.
4. It sends a publish request to `a2` with an envelope from `makeEnvelope`, and prints `message published for account a2`.
5. It advances the clock until the session receives the `message` frame, prints `message received with sequence 1` and sends a receipt.
6. It prints `receipt sent`, stops the app and exits with code 0.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-13: the stored envelope equals the published envelope` | `tests/opacity.test.ts` | After a publish request with `makeEnvelope`, the column `envelope` of `pending` equals `JSON.stringify` of the envelope of the request. |
| `ENC-14: the sent envelope equals the published envelope` | same | The `envelope` value of the `message` frame equals the envelope of the request. |
| `ENC-15: no key of the gateway decrypts the content` | same | The stored envelope does not contain `secret-marker-1`, and an attempt to decrypt the `ciphertext` with the data key of the configuration fails. |

**Acceptance**

```sh
bun test tests/opacity.test.ts
bun run scripts/demo-s2.ts
bun run check
```

Expected: `3 pass`, `0 fail`; `receipt sent`; exit code 0.

**Done when**
- [ ] `scripts/demo-s2.ts` writes no token and no secret.
- [ ] No source file of `src/` imports `tests/envelope.ts`.

## Carried

None.

## Not by test

None.

## Sprint check

```sh
bun run check
bun test tests/device-keys.test.ts tests/topics.test.ts tests/queue.test.ts tests/publish.test.ts tests/idempotency.test.ts tests/delivery.test.ts tests/receipts.test.ts tests/publish-frame.test.ts tests/publish-limits.test.ts tests/envelope-checks.test.ts tests/opacity.test.ts
```

Expected: exit code 0; `0 fail`.

## Demonstration

A person runs the script of the sprint and watches a message go from a publisher to a device.

```sh
bun run scripts/demo-s2.ts
```

Expected: `message published for account a2`, `message received with sequence 1` and `receipt sent`.

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S2-T01 | none | The token encryption uses the built-in cryptography of the runtime. |
| M1-S2-T02 | none | The topic settings are a plain module over the store. |
| M1-S2-T03 | none | The queue is a plain module over the store. |
| M1-S2-T04 | none | The publish pipeline is a plain module over the queue and the settings. |
| M1-S2-T05 | none | The idempotency store is a plain module over the store. |
| M1-S2-T06 | none | The delivery is a plain module over the queue and the session registry. |
| M1-S2-T07 | none | The receipts and the push requests extend the delivery and the publisher. |
| M1-S2-T08 | none | The publish frame extends the session registry. |
| M1-S2-T09 | none | The rate limit is a plain module with counters of the clock. |
| M1-S2-T10 | none | The envelope check is a plain function over the parsed envelope. |
| M1-S2-T11 | none | The opacity tests and the demonstration script need no skill. |
