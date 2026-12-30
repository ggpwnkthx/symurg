# M1-S5 Push notifications

Milestone: M1 gateway
Sprint: M1-S5
Depends on: M1-S4
Requirements: PSH 8, 10-22, 24-25, 28-44, 49; SEC 9, 17
Specifications: docs/specs/push/push-notifications.md, docs/specs/security/security-controls.md
Tasks: 7
New dependencies: web-push (Web Push requests)

## Goal

The gateway sends a push notification through the adapter of the platform of the device.
It tries again after a failure, checks a web push endpoint before each send and classifies the answer of the provider.
The audit events are complete, and a script shows a push notification from a publish request to the provider.

## Prerequisites

The sprint M1-S4 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0

## Deliveries

- D1: The gateway sends a push notification through the adapter of the platform of the device (M1-S5-T01, M1-S5-T02)
- D2: A failed push notification is tried again, and an invalid device token removes the device (M1-S5-T03)
- D3: A web push subscription is checked at registration and before each send (M1-S5-T04, M1-S5-T05)
- D4: The Web Push request is encrypted, signed and classified by the answer of the provider (M1-S5-T06)
- D5: The audit events are complete, and the demonstration script shows a push notification (M1-S5-T07)

## Tasks

### M1-S5-T01 Send a push notification through an adapter

- Size: medium
- Depends on: none
- Implements: PSH-10, PSH-11, PSH-12, PSH-13, SEC-17
- Secondary: MSG-19
- Read: docs/specs/push/push-notifications.md section 4.3 "The adapters"; docs/specs/push/push-notifications.md section 4.4 "The push payload"; docs/specs/push/push-notifications.md section 4.5 "The results of a push notification"
- Files: create `src/push/adapters.ts`; create `src/push/sender.ts`; change `src/server.ts`; create `tests/push-service.ts`; create `tests/push-send.test.ts`
- Gives:
  - `PushResult` in `src/push/adapters.ts`: `interface PushResult { result: "sent" | "rejected" | "unknown"; reason: "unregistered" | "rate_limited" | "rejected" | "error" | null; retryAfter: number | null }`
  - `PushAdapter` in `src/push/adapters.ts`: `interface PushAdapter { platform: string; send(device: Device, payload: PushPayload, ttlSeconds: number, collapse: string | null): Promise<PushResult> }`
  - `createAdapters` in `src/push/adapters.ts`: `createAdapters(config: Config, fetchFn: typeof fetch): Map<string, PushAdapter>`
  - `PushPayload` in `src/push/sender.ts`: `interface PushPayload { messageId: string; topic: string; sequence: number; text: string }`
  - `PushSender` in `src/push/sender.ts`: `interface PushSender extends PushRequests { pending(): number; sweep(): Promise<void> }`
  - `createPushSender` in `src/push/sender.ts`: `createPushSender(adapters: Map<string, PushAdapter>, revocations: Revocations, clock: Clock, config: Config, metrics: Metrics, onUnregistered: (device: Device) => Promise<void>): PushSender`
  - `TestPushService` in `tests/push-service.ts`: `interface TestPushService { url: string; requests(): TestPushRequest[]; answerWith(status: number, headers?: Record<string, string>): void; stop(): Promise<void> }`
  - `TestPushRequest` in `tests/push-service.ts`: `interface TestPushRequest { path: string; headers: Record<string, string>; body: string }`
  - `startTestPushService` in `tests/push-service.ts`: `startTestPushService(options?: { tls?: boolean; delayMs?: number }): Promise<TestPushService>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Device` in `src/devices/devices.ts`: `interface Device { account: string; deviceId: string; platform: "apns" | "fcm" | "webpush" | "none"; token: string; kind: "client" | "notifier"; registeredAt: number; lastSeenAt: number }` (M1-S2-T01)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `PushRequests` in `src/messaging/push-requests.ts`: `interface PushRequests { request(device: Device, message: MessageRecord): void; cancel(messageId: string): void }` (M1-S4-T09)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)

**Goal.** The gateway sends a push notification through the adapter of the platform of the device. The payload carries the display text and the position of the message, and never the content of the message.

**Steps**
1. Create `src/push/adapters.ts` with `PushResult`, `PushAdapter` and `createAdapters`. The map holds one adapter for each configured platform: APNs, FCM and Web Push. A platform without credentials has no adapter.
2. The APNs adapter sends a request to `APNS_HOST` with the bearer token of the key `APNS_KEY_FILE`, the header `apns-topic` with `APNS_BUNDLE_ID`, the header `apns-push-type: alert` and the header `apns-collapse-id` when the collapse identifier is set. The FCM adapter sends a request to the FCM endpoint with a token from `FCM_TOKEN_URL`.
3. Create `src/push/sender.ts` with `PushPayload`, `PushSender` and `createPushSender`. The payload is a JSON object with the keys `message_id`, `topic`, `sequence` and `text`. It holds no application message and no content of the message.
4. `request` keeps the newest request for each device and topic, so the gateway sends one push notification for the newest pending message of each device and topic. `cancel` removes the queued requests of a message.
5. `sweep` sends the queued requests through the adapter of the platform of the device. It reads the device again and drops a request whose message has expired. The time to live is the number of whole seconds until the expiry time of the message, and it is never below 0.
6. The connection to a provider verifies the certificate of the provider. A failure of the certificate gives the result `unknown`, and the provider receives nothing.
7. Create `tests/push-service.ts` with `TestPushRequest`, `TestPushService` and `startTestPushService`. The service records each request and answers with the status that the test sets.
8. Change `src/server.ts`: it creates the adapters and the sender, and it passes the sender as the push requests of the message publisher and of the events. Its sweep calls `sender.sweep()` after the sweep of the messages.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-10: a push notification goes through the adapter of the platform` | `tests/push-send.test.ts` | A message to a device with the platform `apns` makes one request to the test provider, and the path of the request ends with the device token. |
| `PSH-11: the payload has the four fields` | same | The body of the request is a JSON object with the keys `message_id`, `topic`, `sequence` and `text`. |
| `PSH-12: the payload has no application message` | same | The body of the request does not contain `message-marker-2`. |
| `PSH-13: one push notification for the newest message of a topic` | same | Two messages of the topic `alerts` for a device without a session make one request, and its `message_id` is the identifier of the second message. |
| `SEC-17: a provider with a self-signed certificate gets no request` | same | With a test provider that uses a self-signed certificate and a gateway without `PROVIDER_CA_FILE`, the result is `unknown` and the provider records no request. |
| `MSG-19: an expired message gets no push notification` | same | With a manual clock, a message with a time to live of 1 second to a device without a session makes no request to the test provider after the clock advances 2 seconds and the gateway sweeps. |

**Acceptance**

```sh
bun test tests/push-send.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] No adapter writes a device token or a provider credential to a log.
- [ ] The sender reads the device again before each attempt, so a removed device gets no push notification.

### M1-S5-T02 Build the payload and the collapse identifier

- Size: medium
- Depends on: M1-S5-T01
- Implements: PSH-22, PSH-24, PSH-25, PSH-41, PSH-42
- Read: docs/specs/push/push-notifications.md section 4.4 "The push payload"; docs/specs/push/push-notifications.md section 4.7 "Collapse"
- Files: change `src/push/sender.ts`; create `tests/push-payload.test.ts`
- Gives: none
- Uses: none

**Goal.** The push payload shows the display text of the message or a generic text. The topic is the collapse identifier when the provider supports one and the topic fits it.

**Steps**
1. Change `src/push/sender.ts`: the text of the payload is the display text of the message when it has one, and the generic text `New message` otherwise.
2. The display text is clear text for the lock screen. The gateway keeps it only in the record of the message, and that record goes with the last pending event.
3. The collapse identifier is the topic when the provider supports one and the topic fits it. APNs and FCM take the topic as it is, and Web Push takes at most 32 characters from `[A-Za-z0-9_-]`.
4. A topic that does not match `[A-Za-z0-9_-]{1,32}` gives no `Topic` header for Web Push, and the provider does not collapse the push notification.
5. The gateway shortens no topic, so two different topics of one device never share one `Topic` header value.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-24: the display text of the message is the text of the payload` | `tests/push-payload.test.ts` | A message with the display text `New build` gives a payload with the text `New build`. |
| `PSH-25: a message without a display text gets the generic text` | same | A message without a display text gives a payload with the text `New message`. |
| `PSH-22: the topic is the collapse identifier` | same | A message of the topic `alerts` for an APNs device gives the header `apns-collapse-id` with the value `alerts`. |
| `PSH-41: a topic that does not fit gives no Topic header` | same | A message of the topic `alerts.2026` for a Web Push device gives no `Topic` header, and a message of the topic `alerts` gives the header `Topic: alerts`. |
| `PSH-42: two topics of one device have different header values` | same | Two messages of the topics `alerts` and `news` for one Web Push device give the header values `alerts` and `news`. |

**Acceptance**

```sh
bun test tests/push-payload.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The display text of a message is never written to a log.
- [ ] The generic text is the same for every message and names no account.

### M1-S5-T03 Handle the results and the retries

- Size: medium
- Depends on: M1-S5-T01
- Implements: PSH-8, PSH-14, PSH-15, PSH-16, PSH-17, PSH-18, PSH-49
- Read: docs/specs/push/push-notifications.md section 4.5 "The results of a push notification"; docs/specs/push/push-notifications.md section 4.6 "Retries"
- Files: change `src/push/sender.ts`; change `src/server.ts`; create `tests/push-retry.test.ts`
- Gives: none
- Uses:
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)

**Goal.** The gateway tries a push notification again after an unknown result or a server error. It waits for the time of the provider after a rate limit, and it removes a device that the provider does not know.

**Steps**
1. Change `src/push/sender.ts`: a result `sent` ends the request. A `rejected` result with the reason `unregistered` removes the registration of the device and its pending events.
2. A `rejected` result with the reason `rejected` ends the request, and the gateway sends no push notification again for it.
3. A result `unknown`, and the reasons `error` and `rate_limited`, are tried again after 1, 2, 4, 8 and 16 seconds. For `rate_limited` the wait time is the time of the `Retry-After` header of the provider when it has one.
4. The first send is the first attempt, and each retry is one more attempt. After the fifth retry the gateway stops and records the failure. The metrics `push_attempts_total`, `push_sent_total` and `push_failed_total` count the attempts, the accepted push notifications and the failures by platform.
5. A device of a revoked account gets no push notification: the sender checks the revocation before each attempt.
6. Change `src/server.ts`: the function of a removed device also removes its pending events, and the sender receives the function of the reason `unregistered`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-14: the reason unregistered removes the device` | `tests/push-retry.test.ts` | A provider that answers with the reason `unregistered` removes the device, and `get` gives `undefined` for it. |
| `PSH-8: a removed device loses its pending events` | same | After the removal of a device, `pending` gives an empty list for it. |
| `PSH-15: the reason rejected ends the request` | same | A provider that answers with the reason `rejected` gets one attempt, and no second attempt after the clock advances 60 seconds. |
| `PSH-16: an unknown result is tried again five times` | same | With a manual clock, a provider that never answers gets the first attempt at once and one more attempt after 1, 2, 4, 8 and 16 seconds. |
| `PSH-17: the gateway stops after the sixth attempt` | same | With a manual clock, a provider that answers with the reason `error` gets six push notifications in total after the clock advances 60 seconds, the metric `push_failed_total` for the platform is 1, and no seventh attempt is made. |
| `PSH-18: the wait time comes from Retry-After` | same | A provider that answers 429 with `Retry-After: 5` gets the next attempt after 5 seconds and not after 1 second. |
| `PSH-49: a revoked account gets no push notification` | same | After the revocation of `a1`, a message to a device of `a1` makes no request to the provider. |

**Acceptance**

```sh
bun test tests/push-retry.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/push/sender.ts` uses no timer of the runtime: the gateway calls `sweep`.
- [ ] A retry sends nothing for a message that has expired.

### M1-S5-T04 Validate a web push subscription

- Size: medium
- Depends on: M1-S5-T01
- Implements: PSH-28, PSH-29, PSH-30, PSH-31, PSH-32, PSH-40
- Read: docs/specs/push/push-notifications.md section 4.1 "Device registration"; docs/specs/push/push-notifications.md section 4.3 "The adapters"; docs/specs/push/push-notifications.md section 4.8 "The checks of a web push endpoint"
- Files: create `src/push/webpush.ts`; change `src/devices/routes.ts`; change `src/server.ts`; create `tests/webpush-subscription.test.ts`
- Gives:
  - `Subscription` in `src/push/webpush.ts`: `interface Subscription { endpoint: string; keys: { p256dh: string; auth: string } }`
  - `checkSubscription` in `src/push/webpush.ts`: `checkSubscription(value: unknown): Outcome<Subscription>`
  - `checkEndpoint` in `src/push/webpush.ts`: `checkEndpoint(endpoint: string, config: Config, lookup: (host: string) => Promise<string[]>): Promise<Outcome<void>>`
  - `checkVapid` in `src/push/webpush.ts`: `checkVapid(config: Config): Outcome<void>`
  - `DeviceChecks` in `src/devices/routes.ts`: `interface DeviceChecks { subscription(value: unknown): Outcome<unknown>; endpoint(endpoint: string): Promise<Outcome<void>> }`
  - `deviceRoutes` in `src/devices/routes.ts`: `deviceRoutes(devices: Devices, deps: AuthDeps, keyPackages: KeyPackages, checks: DeviceChecks, onRemoved: (member: MemberRef) => Promise<void>): Route[]`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `KeyPackages` in `src/mls/key-packages.ts`: `interface KeyPackages extends KeyPackagePool, KeyPackageDirectory { available(member: MemberRef): Promise<StoredKeyPackage[]> }` (M1-S3-T02)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)

**Goal.** The gateway checks a web push subscription when a device registers: the keys, the scheme, the host and the addresses of the host. It checks its VAPID settings at start.

**Steps**
1. Create `src/push/webpush.ts` with `Subscription`, `checkSubscription`, `checkEndpoint` and `checkVapid`. `checkSubscription` refuses a value without `endpoint`, a `p256dh` that does not decode to 65 bytes, and an `auth` secret that decodes to fewer than 16 bytes: `failure("subscription", "The web push subscription is not valid.")`.
2. The subscription can carry the key `expirationTime`, and the gateway ignores it. The device token of a web push device is the `endpoint` and the `keys` object of the subscription.
3. The endpoint must have the scheme `https`, and its host must be a name and not an IP address. Otherwise the result is `failure("endpoint", "The endpoint of the web push subscription is not permitted.")`.
4. `checkEndpoint` resolves the host and refuses an address that is private, loopback or link-local. The host must be in `WEBPUSH_ENDPOINT_ALLOWLIST`, where an entry is a host name or a pattern that starts with `*.`.
5. `checkVapid` checks the three settings in this order and gives `failure("vapid", "The setting VAPID_SUBJECT is not valid.")` for the first setting that is not valid. The gateway stops at start when the check fails.
6. The subject is an `https` or `mailto` URL with a host other than `localhost`. The public key is base64url without padding and decodes to 65 bytes. The private key is base64url without padding and decodes to 32 bytes.
7. Change `src/devices/routes.ts`: `deviceRoutes` takes the checks of a device as a new parameter. A registration with the platform `webpush` checks the subscription and the endpoint through them, and stores the endpoint and the keys as the token. An invalid subscription gets status 400.
8. Change `src/server.ts`: it runs `checkVapid` at start and passes the checks of a device to the device routes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-28: an invalid subscription gets 400` | `tests/webpush-subscription.test.ts` | A subscription without `endpoint`, with a `p256dh` of 64 bytes, and with an `auth` secret of 15 bytes each get status 400. |
| `PSH-29: the key expirationTime is accepted` | same | A subscription with `expirationTime` set to a time in the past gets status 201. |
| `PSH-30: the token is the endpoint and the keys` | same | The stored token of a Web Push device has the `endpoint` and the `keys` of the subscription. |
| `PSH-31: a plain endpoint gets 400` | same | A subscription whose endpoint has the scheme `http` gets status 400. |
| `PSH-32: an endpoint with an IP address gets 400` | same | A subscription whose endpoint host is `203.0.113.7` gets status 400. |
| `PSH-40: an invalid VAPID setting stops the start` | same | A gateway with `VAPID_SUBJECT=https://localhost`, with a VAPID public key of 64 bytes, with a VAPID public key of 65 bytes that ends with `=`, and with a VAPID private key of 31 bytes does not start, and the message names the setting. |

**Acceptance**

```sh
bun test tests/webpush-subscription.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/push/webpush.ts` sends no request and imports no adapter.
- [ ] The check of the endpoint uses the resolver of the runtime and no fixed table of addresses.

### M1-S5-T05 Check the endpoint before each send

- Size: medium
- Depends on: M1-S5-T04
- Implements: PSH-19, PSH-20, PSH-33, PSH-34
- Read: docs/specs/push/push-notifications.md section 4.8 "The checks of a web push endpoint"
- Files: change `src/push/webpush.ts`; change `src/push/sender.ts`; create `tests/webpush-endpoint.test.ts`
- Gives:
  - `createPushSender` in `src/push/sender.ts`: `createPushSender(adapters: Map<string, PushAdapter>, revocations: Revocations, clock: Clock, config: Config, metrics: Metrics, onUnregistered: (device: Device) => Promise<void>, checkEndpoint: (endpoint: string) => Promise<Outcome<void>>): PushSender`
- Uses:
  - `checkEndpoint` in `src/push/webpush.ts`: `checkEndpoint(endpoint: string, config: Config, lookup: (host: string) => Promise<string[]>): Promise<Outcome<void>>` (M1-S5-T04)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Device` in `src/devices/devices.ts`: `interface Device { account: string; deviceId: string; platform: "apns" | "fcm" | "webpush" | "none"; token: string; kind: "client" | "notifier"; registeredAt: number; lastSeenAt: number }` (M1-S2-T01)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `PushAdapter` in `src/push/adapters.ts`: `interface PushAdapter { platform: string; send(device: Device, payload: PushPayload, ttlSeconds: number, collapse: string | null): Promise<PushResult> }` (M1-S5-T01)
  - `PushSender` in `src/push/sender.ts`: `interface PushSender extends PushRequests { pending(): number; sweep(): Promise<void> }` (M1-S5-T01)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)

**Goal.** The endpoint of a web push device comes from the client, so the gateway checks it again before each send. A failed check sends no request and records an unknown result.

**Steps**
1. Change `src/push/webpush.ts`: `checkEndpoint` refuses a host that is not in the allowlist: `failure("host", "The host of the endpoint is not in the allowlist.")`.
2. It refuses a host that resolves to a private, loopback or link-local address: `failure("address", "The host of the endpoint resolves to a private address.")`.
3. Change `src/push/sender.ts`: the sender runs `checkEndpoint` again before each send. The second check finds a host that resolves to another address after the registration.
4. If the check fails before a send, the sender sends no request and records the result `unknown`. The gateway tries again, and each attempt runs the check again. The device stays registered.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-19: a host outside the allowlist gets 400` | `tests/webpush-endpoint.test.ts` | With the allowlist `*.push.apple.com`, a subscription whose endpoint host is `push.example` gets status 400. |
| `PSH-20: a private address gets 400` | same | A subscription whose endpoint host resolves to `127.0.0.1` gets status 400. |
| `PSH-33: the endpoint is checked before each send` | same | A host that resolves to a public address at the registration and to `10.0.0.1` before the send gets no request at the send. |
| `PSH-34: a failed check records the result unknown` | same | The result of the attempt is `unknown`, the device stays registered, and the next attempt runs the check again. |

**Acceptance**

```sh
bun test tests/webpush-endpoint.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A failed check of the endpoint does not remove the device.
- [ ] The check runs before every attempt and not only before the first one.

### M1-S5-T06 Send a Web Push request

- Size: medium
- Depends on: M1-S5-T04, M1-S5-T05
- Implements: PSH-21, PSH-35, PSH-36, PSH-37, PSH-38, PSH-39, PSH-43, PSH-44
- Read: docs/specs/push/push-notifications.md section 4.9 "The Web Push request"; docs/specs/push/push-notifications.md section 4.10 "The results of a Web Push answer"
- Files: change `src/push/webpush.ts`; change `src/push/adapters.ts`; create `tests/webpush-send.test.ts`
- Gives:
  - `createWebPushAdapter` in `src/push/webpush.ts`: `createWebPushAdapter(config: Config, check: (endpoint: string) => Promise<Outcome<void>>): PushAdapter`
  - `createAdapters` in `src/push/adapters.ts`: `createAdapters(config: Config, fetchFn: typeof fetch, check: (endpoint: string) => Promise<Outcome<void>>): Map<string, PushAdapter>`
- Uses:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `PushAdapter` in `src/push/adapters.ts`: `interface PushAdapter { platform: string; send(device: Device, payload: PushPayload, ttlSeconds: number, collapse: string | null): Promise<PushResult> }` (M1-S5-T01)
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)

**Goal.** The Web Push adapter sends each notification with the `web-push` package, which encrypts the payload with the keys of the subscription and signs the request. The gateway classifies the answer of the provider.

**Steps**
1. Change `src/push/webpush.ts`: add `createWebPushAdapter`. The adapter sends every push notification with the `web-push` package, which encrypts the payload with the keys of the subscription and signs the request with the VAPID private key.
2. The payload is at most `MAX_PUSH_PAYLOAD_BYTES` bytes before the encryption. A larger payload gives the result `rejected` with the reason `rejected` and no request.
3. The adapter gives the package the time to live as the `TTL` header, the urgency `high` as the `Urgency` header, and the collapse identifier as the `Topic` header.
4. A request that is inactive for `PUSH_TIMEOUT_SECONDS` seconds ends, and the adapter records the result `unknown`.
5. Change `src/push/adapters.ts`: the Web Push adapter classifies the answer of the provider like table 2 of the push specification. The statuses 404 and 410 give `unregistered`, 429 gives `rate_limited`, 400, 401, 403, 405 and 413 give `rejected`, 500 to 599 give `error`, and another status gives `rejected`.
6. The wait time of `rate_limited` comes from the `Retry-After` header of the answer. A network error gives the result `unknown`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-21 PSH-35: the request is encrypted and signed` | `tests/webpush-send.test.ts` | The test push service receives a body that is not the payload, the header `Content-Encoding: aes128gcm` and an `Authorization` header that starts with `vapid t=`. |
| `PSH-36: a payload above 3993 bytes is refused` | same | A payload of 3994 bytes gives the result `rejected`, and the test push service records no request. |
| `PSH-37: the TTL header is the time until the expiry` | same | A message that expires in 60 seconds gives the header `TTL: 60`, and a message that expires in half a second gives the header `TTL: 0`. |
| `PSH-38: the Urgency header is high` | same | The request has the header `Urgency: high`. |
| `PSH-39: an inactive request ends after 10 seconds` | same | A test push service that does not answer gives the result `unknown` after 10 seconds. |
| `PSH-43: the answers 404, 410, 429 and 5xx give their reason` | same | A provider that answers 404 or 410 gives the result `rejected` with the reason `unregistered`, 429 gives `rate_limited`, and 500 or 503 gives `error`. |
| `PSH-43: the other answers give sent, rejected or unknown` | same | A provider that answers 201 gives the result `sent`, a provider that answers 301, 400, 401, 403, 405 or 413 gives `rejected` with the reason `rejected`, and a stopped provider gives `unknown`. |
| `PSH-44: the wait time comes from Retry-After` | same | A provider that answers 429 with `Retry-After: 5` gives a result with `retryAfter` set to 5. |

**Acceptance**

```sh
bun test tests/webpush-send.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The adapter gives the package no option that follows a redirect.
- [ ] The adapter writes no VAPID private key and no subscription key to a log.

### M1-S5-T07 Write the audit events and add the demonstration

- Size: medium
- Depends on: M1-S5-T03, M1-S5-T06
- Implements: SEC-9
- Read: docs/specs/security/security-controls.md section 4.3 "Logs and audit events"; docs/specs/push/push-notifications.md section 4.4 "The push payload"
- Files: create `scripts/demo-s5.ts`; create `tests/audit.test.ts`
- Gives: none
- Uses: none

**Goal.** Each security relevant action of the gateway writes its audit event. A script shows a push notification from a publish request to the test provider.

**Steps**
1. Create `tests/audit.test.ts`. The test does each action of table 1 of the security specification one time and collects the audit lines of the gateway.
2. The test makes sure that the audit events hold one event of each kind of table 1, and that no line holds a secret or the content of a message.
3. Create `scripts/demo-s5.ts`. The script starts a test push service and a test gateway, registers a notifier of the account `a2` with the platform `apns`, and creates the service group of `a2` and the service `p1` from a session of `p1`.
4. The script sends a publish request of `p1` to `a2` on the channel `service` with the topic `alerts` and the display text `Build finished`. It prints `push notification sent for topic alerts` when the test push service receives the notification.
5. The script reads the path `/metrics`, prints the line `push_sent_total{platform="apns"} 1`, and stops the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-9: each action of table 1 writes its audit event` | `tests/audit.test.ts` | After each action of table 1 of the security specification, the audit lines hold one event of each kind of the table. |
| `SEC-9: no audit event holds a secret` | same | No audit line contains `token-marker-3`, `token-marker-2` or `message-marker-2`. |

**Acceptance**

```sh
bun test tests/audit.test.ts
bun run scripts/demo-s5.ts
bun run check
```

Expected: `2 pass`, `0 fail`; `push notification sent for topic alerts`; exit code 0

**Done when**
- [ ] Every audit event goes through the function of the logger and no module writes an audit line itself.
- [ ] `scripts/demo-s5.ts` writes no token, no key and no secret.

## Carried

None.

## Not by test

| Requirement | How it is verified |
| --- | --- |
| PSH-21 | A person sends a Web Push notification to a real browser subscription and sees it on the device. |

## Sprint check

```sh
bun run check
bun test tests/push-send.test.ts tests/push-payload.test.ts tests/push-retry.test.ts tests/webpush-subscription.test.ts tests/webpush-endpoint.test.ts tests/webpush-send.test.ts tests/audit.test.ts
```

Expected: exit code 0; `0 fail`

## Demonstration

A person runs the script of the sprint and watches a push notification go from a publish request to the test provider.

```sh
bun run scripts/demo-s5.ts
```

Expected: `push notification sent for topic alerts` and `push_sent_total{platform="apns"} 1`

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S5-T01 | none | The adapters use the built-in HTTP client of the runtime. |
| M1-S5-T02 | none | The payload and the collapse identifier are plain functions. |
| M1-S5-T03 | none | The retries use the replaceable clock of the gateway. |
| M1-S5-T04 | none | The check of a subscription is a plain function over the endpoint. |
| M1-S5-T05 | none | The check of the endpoint uses the resolver of the runtime. |
| M1-S5-T06 | none | The Web Push request uses the web-push package. |
| M1-S5-T07 | none | The audit check and the demonstration script need no skill. |
