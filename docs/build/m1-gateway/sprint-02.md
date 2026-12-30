# M1-S2 Sessions and devices

Milestone: M1 gateway
Sprint: M1-S2
Depends on: M1-S1
Requirements: CON 1-9, 13-26, 28-30, 35-40, 50-53; PSH 1-7, 9, 23, 45-48
Specifications: docs/specs/connection/connection.md, docs/specs/push/push-notifications.md
Tasks: 12
New dependencies: none

## Goal

A client registers a device and opens a session that follows the heartbeat, the limits and the close codes.
A service opens a session without a device, and a notifier cannot open one.
A device is removed with its sessions, and a script shows a session from its opening to the idle close.

## Prerequisites

The sprint M1-S1 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0

## Deliveries

- D1: A client registers a device, and the gateway keeps its token encrypted (M1-S2-T01, M1-S2-T02)
- D2: A device opens an authenticated session that receives a heartbeat (M1-S2-T03, M1-S2-T04, M1-S2-T05, M1-S2-T11)
- D3: A service session is bound to its service, and a notifier is refused (M1-S2-T06)
- D4: The gateway closes a session for a token that expires, for a revoked account, for a removed device and for each limit (M1-S2-T07, M1-S2-T08, M1-S2-T09, M1-S2-T10)
- D5: The demonstration script shows a session from its opening to the idle close (M1-S2-T12)

## Tasks

### M1-S2-T01 Register a device

- Size: medium
- Depends on: none
- Implements: PSH-1, PSH-2, PSH-3, PSH-4, PSH-5, PSH-6, PSH-45, PSH-46
- Secondary: SEC-26
- Read: docs/specs/push/push-notifications.md section 4.1 "Device registration"; docs/specs/push/push-notifications.md section 4.2 "The device token"
- Files: create `src/devices/devices.ts`; create `src/devices/routes.ts`; change `src/server.ts`; create `tests/harness.ts`; create `tests/devices.test.ts`
- Gives:
  - `Device` in `src/devices/devices.ts`: `interface Device { account: string; deviceId: string; platform: "apns" | "fcm" | "webpush" | "none"; token: string; kind: "client" | "notifier"; registeredAt: number; lastSeenAt: number }`
  - `RegisterInput` in `src/devices/devices.ts`: `interface RegisterInput { deviceId: string; platform: string; token: unknown; keyPackages: number }`
  - `RegisterResult` in `src/devices/devices.ts`: `interface RegisterResult { device: Device; created: boolean }`
  - `DeviceReader` in `src/devices/devices.ts`: `interface DeviceReader { get(account: string, deviceId: string): Promise<Device | undefined>; list(account: string): Promise<Device[]>; byToken(token: string): Promise<Device | undefined> }`
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }`
  - `createDevices` in `src/devices/devices.ts`: `createDevices(store: Store, clock: Clock): Devices`
  - `deviceRoutes` in `src/devices/routes.ts`: `deviceRoutes(devices: Devices, deps: AuthDeps): Route[]`
  - `Gateway` in `src/server.ts`: `interface Gateway { url: string; port: number; clock: Clock; store: Store; router: Router; metrics: Metrics; health: Health; revocations: Revocations; devices: Devices; auth: AuthDeps; stop(): Promise<void> }`
  - `TestGateway` in `tests/harness.ts`: `interface TestGateway { url: string; issuer: TestIssuer; gateway: Gateway; token(account: string, key?: TestKey): Promise<string>; proof(token: string, method: string, url: string, key: TestKey): Promise<string>; stop(): Promise<void> }`
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(overrides?: Record<string, string>, options?: GatewayOptions): Promise<TestGateway>`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `GatewayOptions` in `src/server.ts`: `interface GatewayOptions { clock?: Clock; routes?: Route[]; fetchFn?: typeof fetch }` (M1-S1-T12)
  - `Health` in `src/ops/health.ts`: `interface Health { setState(state: "starting" | "ready" | "stopping"): void; state(): string; routes(issuerKeys: IssuerKeys): Route[] }` (M1-S1-T11)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Router` in `src/http/router.ts`: `interface Router { add(route: Route): void; handle(request: Request, context: RequestContext): Promise<Response> }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)
  - `TestIssuer` in `tests/issuer.ts`: `interface TestIssuer { url: string; token(claims: Record<string, unknown>, key?: TestKey): Promise<string>; keys(): TestKey[]; stop(): Promise<void> }` (M1-S1-T06)
  - `TestKey` in `tests/issuer.ts`: `interface TestKey { kid: string; privateKey: CryptoKey; publicJwk: JsonWebKey; thumbprint: string }` (M1-S1-T06)

**Goal.** A client registers its device with a connection token, and the gateway answers with the kind of the device. A known device keeps its identifier and gets the new token.

**Steps**
1. Create `src/devices/devices.ts` with `Device`, `RegisterInput`, `RegisterResult`, `DeviceReader`, `Devices` and `createDevices`. The records are in the collection `devices` with the key `<account>/<deviceId>`.
2. `register` checks the device identifier against `[A-Za-z0-9_-]{8,64}` and the platform against `apns`, `fcm`, `webpush` and `none`. The failures are `failure("device_id", "The device identifier is not valid.")`, `failure("platform", "The platform is not valid.")` and `failure("token", "The device token is not valid.")`.
3. The token is a non-empty string for `apns` and `fcm` and an object for `webpush`. A registration with a known device identifier replaces the token and gives `created` false. A registration with a new identifier gives `created` true. `byToken` finds the device of a token.
4. If the token is registered to another account, `register` removes the device from that account first. Thus a push notification never goes to a device of another account.
5. The kind is `client` when `keyPackages` is above 0 and `notifier` when it is 0. A notifier holds no key, opens no session and belongs to no group.
6. Create `src/devices/routes.ts` with `deviceRoutes`. The route `POST /v1/devices` authenticates the request, registers the device for the account of the token and answers status 201 for a new device or status 200 for a known device. The body has the keys `device_id` and `kind`.
7. A failed check of the request gets the status of `authStatus`, so a token of a revoked account gets status 403. An invalid identifier, platform or token gets status 400.
8. Create `tests/harness.ts` with `TestGateway` and `startTestGateway`. It starts a test issuer and a gateway with a temporary data directory, a manual clock and the routes of the devices, and it gives a token and a proof of possession for an account.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-1 PSH-4: a new device is registered with 201` | `tests/devices.test.ts` | A `POST` request to `/v1/devices` with `device_id` `device-0001`, the platform `apns` and a token gets status 201 and the body `{"device_id":"device-0001","kind":"notifier"}`. |
| `PSH-1: another path or method is refused` | same | A `POST` request to `/v1/device` gets status 404, and a `GET` request to `/v1/devices` gets status 405. |
| `PSH-2 SEC-26: a registration without a token gets 401 and a revoked account gets 403` | same | A `POST` request without an `Authorization` header gets status 401, and after `gateway.revocations.revoke("a1")` a request with a valid token of `a1` gets status 403. |
| `PSH-3: an invalid identifier, platform or token gets 400` | same | The device identifier `short`, the platform `sms` and an empty token for the platform `apns` each get status 400. |
| `PSH-4 PSH-5: a known device is registered again with 200 and the new token` | same | A second registration of `device-0001` with another token gets status 200, and the stored device has the second token. |
| `PSH-6: a token of another account moves to the new account` | same | The token of `device-0001` of the account `a1`, registered by the account `a2` as `device-0002`, is no longer in the devices of `a1`. |
| `PSH-45: a registration without key packages is a notifier` | same | A registration without the key `key_packages` gets the kind `notifier`. |
| `PSH-46: a registration with key packages is a client` | same | A registration with `key_packages` of one element gets the kind `client`. |

**Acceptance**

```sh
bun test tests/devices.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The route of the registration writes the audit event `device_registered`.
- [ ] `src/devices/devices.ts` knows no route and no session.

**Out of scope.** The check of the key packages of a registration. The card M1-S3-T01 has it.

### M1-S2-T02 Check the platform and encrypt the token

- Size: medium
- Depends on: M1-S2-T01
- Implements: PSH-23, PSH-47, PSH-48
- Read: docs/specs/push/push-notifications.md section 4.3 "The adapters"; docs/specs/security/security-controls.md section 4.2 "Secrets"
- Files: create `src/devices/crypto.ts`; change `src/devices/devices.ts`; change `src/server.ts`; create `tests/device-token.test.ts`
- Gives:
  - `TokenSeal` in `src/devices/crypto.ts`: `interface TokenSeal { seal(plain: string): string; open(sealed: string): string }`
  - `createTokenSeal` in `src/devices/crypto.ts`: `createTokenSeal(key: Uint8Array, random: (bytes: number) => Uint8Array): TokenSeal`
  - `createDevices` in `src/devices/devices.ts`: `createDevices(store: Store, seal: TokenSeal, clock: Clock): Devices`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** The data directory holds no device token in clear text. A platform without a configured adapter is refused, and the platform `none` needs no token.

**Steps**
1. Create `src/devices/crypto.ts` with `TokenSeal` and `createTokenSeal`. `seal` encrypts the text with AES-256-GCM and a new random nonce of 12 bytes, and gives the base64url of the nonce, the authentication tag and the ciphertext. `open` reverses it.
2. Change `src/devices/devices.ts`: `createDevices` takes the seal, stores the sealed token in the record, and opens the token for `byToken` and for the device that a route returns. `touch` sets `lastSeenAt` to the clock.
3. The platform `none` is permitted without a token, and a device with the platform `none` has an empty token. A token for the platform `none` gives `failure("token", "The device token is not valid.")`.
4. A platform whose adapter is not configured gives `failure("platform", "The platform has no configured adapter.")`, and the route answers status 400. The configuration has an adapter for `apns` when `APNS_KEY_ID` is set, for `fcm` when `FCM_PROJECT_ID` is set and for `webpush` when `VAPID_PUBLIC_KEY` is set.
5. Change `src/server.ts`: it creates the seal from the data key and passes it to the devices.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-23: the stored token is not the token of the request` | `tests/device-token.test.ts` | After a registration with the token `token-marker-2`, the file `devices.json` of the data directory does not contain `token-marker-2`, and `byToken` finds the device. |
| `PSH-23: a sealed token opens to the same text` | same | The call `open(seal("abc"))` gives `abc`, and two calls of `seal("abc")` give different texts. |
| `PSH-47: the platform none needs no token` | same | A registration with the platform `none` and without a token gets status 201, and a registration with the platform `none` and a token gets status 400. |
| `PSH-48: a platform without an adapter gets 400` | same | With a configuration without `APNS_KEY_ID`, a registration with the platform `apns` gets status 400. |

**Acceptance**

```sh
bun test tests/device-token.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The seal uses a new nonce for every call.
- [ ] No log line and no answer of the gateway contains the device token.

### M1-S2-T03 Accept the upgrade request

- Size: medium
- Depends on: M1-S2-T01
- Implements: CON-1, CON-2, CON-3, CON-4
- Read: docs/specs/connection/connection.md section 4.1 "The handshake"
- Files: create `src/session/limits.ts`; create `src/session/upgrade.ts`; create `tests/upgrade.test.ts`
- Gives:
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }`
  - `createRateLimiter` in `src/session/limits.ts`: `createRateLimiter(clock: Clock): RateLimiter`
  - `UpgradeCheck` in `src/session/upgrade.ts`: `interface UpgradeCheck { address: string; secure: boolean; origin: string | null }`
  - `checkUpgrade` in `src/session/upgrade.ts`: `checkUpgrade(request: Request, context: RequestContext, config: Config, limits: RateLimiter, waiting: () => number, audit: Audit): Outcome<UpgradeCheck>`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `RequestContext` in `src/http/router.ts`: `interface RequestContext { params: Record<string, string>; address: string; secure: boolean }` (M1-S1-T05)

**Goal.** The gateway upgrades a request only at its own path and on an encrypted connection. The origin must be permitted, and the address must be below the limit of sessions.

**Steps**
1. Create `src/session/limits.ts` with `RateLimiter` and `createRateLimiter`. A bucket counts the events of one key in a window that starts at its first event, and `allow` gives the seconds until the window ends when the limit is reached.
2. Create `src/session/upgrade.ts` with `UpgradeCheck` and `checkUpgrade`. The path must be `/v1/connect`, or the result is `failure("path", "The path " + url.pathname + " is not the path of a session.")`.
3. The request must arrive on an encrypted connection, or the result is `failure("insecure", "The session needs an encrypted connection.")`. Behind a proxy the gateway trusts `X-Forwarded-Proto: https` only from an address in `TRUSTED_PROXIES`.
4. If the request has an `Origin` header, the origin must be in the allowlist, or the result is `failure("origin", "The origin is not in the allowlist.")`. An empty allowlist permits no origin, and a request without the header is permitted.
5. An address that starts more than `SESSIONS_PER_MINUTE_PER_ADDRESS` sessions per minute gets `failure("rate", "Too many sessions from this address.")`. More than `MAX_WAITING_SESSIONS` waiting sessions give `failure("waiting", "Too many sessions are waiting for authentication.")`.
6. The answer of a refused upgrade is a problem document: status 404 for the path, status 403 for an insecure connection and for the origin, status 503 for the waiting sessions and status 429 with `Retry-After` for the rate. A request that is not an upgrade request gets status 400. The rate writes the audit event `rate_limited` with an empty account, the address and the result `429`.
7. The gateway does not negotiate the `permessage-deflate` extension, and the listener sets `perMessageDeflate` to false.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-1: only the path /v1/connect is upgraded` | `tests/upgrade.test.ts` | An upgrade request for `/v1/session` gets status 404, and an upgrade request for `/v1/connect` is upgraded. |
| `CON-2: an upgrade on a plain connection gets 403` | same | An upgrade request with `secure` false gets status 403. |
| `CON-3: an origin outside the allowlist gets 403` | same | With the allowlist `["https://app.example"]`, an upgrade request with the origin `https://evil.example` gets status 403, and a request without the header is upgraded. |
| `CON-4: the 31st session from one address in a minute gets 429` | same | With a manual clock, 30 upgrade requests from one address are upgraded, the next one gets status 429 with the header `Retry-After`, and the audit lines hold one event `rate_limited` with the result `429`. |

**Acceptance**

```sh
bun test tests/upgrade.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The token of a session never appears in the URL of the upgrade request.
- [ ] `checkUpgrade` reads no session and no device.

### M1-S2-T04 Keep the sessions and read their frames

- Size: medium
- Depends on: M1-S2-T03
- Implements: CON-5, CON-20, CON-21, CON-30
- Read: docs/specs/connection/connection.md section 4.2 "The states of a session"; docs/specs/connection/connection.md section 4.8 "The frames of a session"
- Files: create `src/session/close-codes.ts`; create `src/session/sessions.ts`; change `src/server.ts`; create `tests/socket.ts`; create `tests/sessions.test.ts`
- Gives:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const`
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }`
  - `Socket` in `src/session/sessions.ts`: `interface Socket { send(text: string): number; close(code: number, reason: string): void; getBufferedAmount(): number }`
  - `Session` in `src/session/sessions.ts`: `interface Session { id: string; state: "waiting" | "open"; member: MemberRef | null; claims: TokenClaims | null; openedAt: number; lastFrameAt: number; lastBeatAt: number; socket: Socket }`
  - `FrameHandlers` in `src/session/sessions.ts`: `type FrameHandlers = Record<string, (session: Session, frame: Record<string, unknown>) => void>`
  - `SessionDeps` in `src/session/sessions.ts`: `interface SessionDeps { auth: AuthDeps; devices: Devices; metrics: Metrics; logger: Logger; audit: Audit; limits: RateLimiter; frameHandlers: FrameHandlers }`
  - `SessionReader` in `src/session/sessions.ts`: `interface SessionReader { waiting(): number; of(member: MemberRef): Session[] }`
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }`
  - `createSessions` in `src/session/sessions.ts`: `createSessions(deps: SessionDeps): Sessions`
  - `Gateway` in `src/server.ts`: `interface Gateway { url: string; port: number; clock: Clock; store: Store; router: Router; metrics: Metrics; health: Health; revocations: Revocations; devices: Devices; sessions: Sessions; auth: AuthDeps; sweep(): Promise<void>; stop(): Promise<void> }`
  - `TestSocket` in `tests/socket.ts`: `interface TestSocket { send(text: string): void; sendBinary(bytes: Uint8Array): void; next(): Promise<Record<string, unknown>>; closeCode(): Promise<number>; close(): void }`
  - `openSocket` in `tests/socket.ts`: `openSocket(url: string, headers?: Record<string, string>): Promise<TestSocket>`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `Health` in `src/ops/health.ts`: `interface Health { setState(state: "starting" | "ready" | "stopping"): void; state(): string; routes(issuerKeys: IssuerKeys): Route[] }` (M1-S1-T11)
  - `Logger` in `src/log/logger.ts`: `interface Logger { info(event: string, fields?: Record<string, unknown>): void; warn(event: string, fields?: Record<string, unknown>): void; error(event: string, fields?: Record<string, unknown>): void; lines(): string[] }` (M1-S1-T03)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Router` in `src/http/router.ts`: `interface Router { add(route: Route): void; handle(request: Request, context: RequestContext): Promise<Response> }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)
  - `TokenClaims` in `src/auth/tokens.ts`: `interface TokenClaims { subject: string; audience: string; scopes: string[]; expiresAt: number; notBefore: number; jkt: string }` (M1-S1-T07)

**Goal.** The gateway keeps every session with its state and its member. It reads the frames of a session and answers an invalid frame with a close code. A waiting session receives nothing.

**Steps**
1. Create `src/session/close-codes.ts` with `closeCodes`. The names are the meanings of table 1 of the connection specification.
2. Create `src/session/sessions.ts` with `MemberRef`, `Socket`, `Session`, `FrameHandlers`, `SessionDeps`, `SessionReader`, `Sessions` and `createSessions`. A new socket is a session in the state `waiting` with an identifier of 16 random bytes in base64url.
3. `message` closes the session with `closeCodes.badFrame` when the data is binary. A text frame that is not a JSON object with a string field `type` closes the session with the same code. Every close with a code of the 4xxx range increases the metric `sessions_rejected_total`.
4. In the state `waiting` the session reads no frame other than `authenticate`, and every other frame closes it with `closeCodes.badFrame`. In the state `open` a frame whose type is not one of the types of table 2 of the connection specification closes the session with the same code, and a frame of table 2 goes to its handler.
5. `send` writes the frame to every open session of the member and gives false when the member has no open session. `close` closes every open session of a member, and `closeAll` closes every session.
6. `sweep` runs the timers of the sessions. The cards of this sprint add the timer of the authentication, the heartbeat and the idle close to it. The sweep of the gateway calls `nonces.sweep()`, `limits.sweep()`, `keys.sweep()` and `sessions.sweep()`.
7. Change `src/server.ts`: the fetch handler calls the upgrade check for a request with the header `Upgrade: websocket` and upgrades a request that passes. The socket handlers call `sessions.open`, `sessions.message` and `sessions.closed`. A timer of the gateway calls `sweep()` every second, and `stop()` clears the timer.
8. Create `tests/socket.ts` with `TestSocket` and `openSocket`. The socket collects the frames in a queue, so `next` gives the frames in their order and `closeCode` gives the code of the close.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-5: a waiting session above the limit gets 503` | `tests/sessions.test.ts` | With `MAX_WAITING_SESSIONS` set to 1, a second upgrade request that does not authenticate gets status 503. |
| `CON-20: a frame that is not a JSON object with a type closes with 4400` | same | A session that sends `[]` closes with code 4400 and the metric `sessions_rejected_total` is 1, and a session that sends `{"kind":"x"}` closes with code 4400. |
| `CON-21: a binary frame closes with 4400` | same | A session that sends a binary frame closes with code 4400. |
| `CON-30: an unknown frame type closes with 4400` | same | A session that sends `{"type":"unknown"}` closes with code 4400. |

**Acceptance**

```sh
bun test tests/sessions.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/session/sessions.ts` uses no timer of the runtime: the gateway calls `sweep`.
- [ ] `stop()` clears the timer of the sweep of the gateway.
- [ ] A closed session is removed from the registry immediately.

### M1-S2-T05 Authenticate a session with a device

- Size: medium
- Depends on: M1-S2-T04
- Implements: CON-6, CON-7, CON-8, CON-9, CON-13, CON-14, CON-15, CON-53
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"
- Files: change `src/session/sessions.ts`; create `tests/session-auth.test.ts`
- Gives: none
- Uses:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)
  - `verifyProof` in `src/auth/dpop.ts`: `verifyProof(proof: string, method: string, url: string, token: string, clock: Clock, nonces: NonceStore): Promise<Outcome<JsonWebKey>>` (M1-S1-T08)
  - `verifyToken` in `src/auth/tokens.ts`: `verifyToken(token: string, config: Config, keys: IssuerKeys, clock: Clock): Promise<Outcome<TokenClaims>>` (M1-S1-T07)

**Goal.** A client device sends its connection token, its device identifier and its proof of possession in the first frame. The session is then bound to the account and the device, and it receives the events of its member.

**Steps**
1. Change `src/session/sessions.ts`: the handler of the frame `authenticate` reads the fields `token`, `device_id` and `proof`. A frame without a string field `token` closes the session with `closeCodes.tokenInvalid`.
2. The token is verified with `verifyToken` for the issuer keys and the clock. Every failure of the token closes the session with `closeCodes.tokenInvalid`.
3. The proof of possession is verified with `verifyProof` for the method `GET` and the URL of `/v1/connect`, and the thumbprint of the key of the proof must be the `jkt` of the token. A missing or invalid proof closes the session with `closeCodes.tokenInvalid`.
4. The device of `device_id` must be registered to the account of the token, and its kind must be `client`. Otherwise the session closes with `closeCodes.forbidden`.
5. If the first frame does not arrive in `AUTH_TIMEOUT_SECONDS`, `sweep` closes the session with `closeCodes.authTimeout`. A frame of another type before the `authenticate` frame closes the session with `closeCodes.badFrame`.
6. A successful authentication sets the member to the device, stores the claims, sets the state `open`, calls `devices.touch` for the device, writes the audit event `session_opened` and answers the frame `authenticated`. That frame has the keys `session_id`, `account`, `device_id` and `heartbeat_seconds` with the values of the session.
7. A rejected authentication writes the audit event `session_rejected`. The metric `sessions_open` is the number of open sessions.
8. `send` writes no frame to a session in the state `waiting`. The metric `sessions_open` increases when a session becomes open and decreases when it closes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-6 CON-14: the first frame authenticates the session` | `tests/session-auth.test.ts` | A session that sends an `authenticate` frame with a valid token, the device `device-0001` and a valid proof receives `{"type":"authenticated","account":"a1","device_id":"device-0001","heartbeat_seconds":30}`. |
| `CON-7: a session without a first frame closes with 4408` | same | With a manual clock, a session that sends no frame closes with code 4408 after the clock advances 5 seconds and the gateway sweeps. |
| `CON-8: a frame before the authentication closes with 4400` | same | A session that sends `{"type":"heartbeat_ack"}` as its first frame closes with code 4400. |
| `CON-9: a token that is absent, malformed, expired or not yet valid closes with 4401` | same | Four sessions with a frame without `token`, with the token `abc`, with an expired token and with a token whose `nbf` is in the future each close with code 4401. |
| `CON-9 CON-53: a token without a valid proof or without a binding closes with 4401` | same | A session without a field `proof`, a session with a proof of another key and a session with a token without a `cnf` claim close with code 4401. |
| `CON-13: a device of another account closes with 4403` | same | A session with a valid token of `a1` and the device identifier of a device of `a2` closes with code 4403, and a session with an unknown device identifier closes with code 4403. |
| `CON-15: a waiting session receives no group event` | same | A socket that does not authenticate receives no frame when the gateway sends `{"type":"event"}` to the member of another session, and that session receives the frame. |

**Acceptance**

```sh
bun test tests/session-auth.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The token of a session is kept in memory only and is never written to a log.
- [ ] The audit event of a rejected session carries the reason of the rejection as its result.
- [ ] A successful authentication sets `lastSeenAt` of the device to the time of the clock.

### M1-S2-T06 Bind a session to a service

- Size: small
- Depends on: M1-S2-T05
- Implements: CON-39, CON-40, CON-52
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"
- Files: change `src/session/sessions.ts`; create `tests/session-service.test.ts`
- Gives: none
- Uses:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)

**Goal.** A session without a device belongs to a service, and the subject of its token must be a service. A notifier cannot open a session.

**Steps**
1. Change `src/session/sessions.ts`: an `authenticate` frame without `device_id` is the frame of a service, and the subject of its token is the identifier of the service.
2. A subject is a service when a rule of the publish policy names it. A subject that no rule names closes the session with `closeCodes.forbidden`.
3. An `authenticate` frame whose `device_id` names a notifier closes the session with `closeCodes.forbidden`.
4. The member of an open session without a device is the service of the token. The `authenticated` frame of a service has the keys `session_id`, `account`, `service` and `heartbeat_seconds`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-39: a session without a device for an account closes with 4403` | `tests/session-service.test.ts` | A session with a valid token of the account `a1` and without `device_id`, where no rule names `a1`, closes with code 4403. |
| `CON-39 CON-52: a service session is bound to the service` | same | With a publish policy rule for the service `p1`, a session with a token of `p1` and without `device_id` receives `{"type":"authenticated","account":"p1","service":"p1","heartbeat_seconds":30}`. |
| `CON-40: a notifier cannot open a session` | same | A session with a valid token of `a1` and the device identifier of a notifier of `a1` closes with code 4403. |

**Acceptance**

```sh
bun test tests/session-service.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The gateway reads the list of services from the publish policy and from no other source.
- [ ] A service session has no device identifier in its record.

### M1-S2-T07 Refresh the token of an open session

- Size: small
- Depends on: M1-S2-T05
- Implements: CON-35, CON-36, CON-37
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"
- Files: change `src/session/sessions.ts`; create `tests/session-token.test.ts`
- Gives: none
- Uses:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)

**Goal.** An open session closes when its connection token expires. The member sends a new `authenticate` frame before that moment, and the session continues with the new token.

**Steps**
1. Change `src/session/sessions.ts`: `sweep` closes an open session with `closeCodes.tokenInvalid` when the clock is at or after the expiry time of its claims.
2. An `authenticate` frame on an open session for the same member with a valid token replaces the claims, calls `devices.touch` for the device and answers the `authenticated` frame with the same session identifier.
3. An `authenticate` frame on an open session with an invalid token, or for another member, closes the session with `closeCodes.tokenInvalid`.
4. The proof of possession of the new token is verified in the same way as for the first frame.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-35: an open session closes with 4401 when its token expires` | `tests/session-token.test.ts` | With a manual clock, an open session closes with code 4401 after the clock advances past the expiry time of its token and the gateway sweeps. |
| `CON-36: a new token for the same member replaces the old token` | same | An open session that sends a new `authenticate` frame for the same device with a token that expires later stays open after the clock passes the expiry time of the first token. |
| `CON-37: an invalid token or another member closes an open session with 4401` | same | An open session that sends an `authenticate` frame with an expired token closes with code 4401, and an open session that sends an `authenticate` frame for a device of another account closes with code 4401. |

**Acceptance**

```sh
bun test tests/session-token.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The claims of a session are replaced only by a token of the same member.
- [ ] The refresh writes no second audit event of an opened session.

### M1-S2-T08 Close the sessions of a revoked account

- Size: medium
- Depends on: M1-S2-T05
- Implements: CON-16, CON-17
- Read: docs/specs/security/security-controls.md section 4.5 "Revocation of an account"
- Files: change `src/session/sessions.ts`; change `src/auth/revocation.ts`; change `src/server.ts`; create `tests/session-revocation.test.ts`
- Gives:
  - `SessionReader` in `src/session/sessions.ts`: `interface SessionReader { waiting(): number; of(member: MemberRef): Session[]; all(): Session[] }`
  - `closeAccount` in `src/session/sessions.ts`: `closeAccount(sessions: SessionReader, account: string, code: number): void`
  - `revocationRoutes` in `src/auth/revocation.ts`: `revocationRoutes(revocations: Revocations, verifyOperator: (request: Request) => Promise<Outcome<string>>, onRevoked: (account: string) => Promise<void>): Route[]`
- Uses:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Session` in `src/session/sessions.ts`: `interface Session { id: string; state: "waiting" | "open"; member: MemberRef | null; claims: TokenClaims | null; openedAt: number; lastFrameAt: number; lastBeatAt: number; socket: Socket }` (M1-S2-T04)

**Goal.** A revocation closes every open session of the account immediately, and no session opens for a revoked account.

**Steps**
1. Change `src/session/sessions.ts`: `SessionReader` gets the method `all`, and the function `closeAccount` closes every open session of a device of the account. An `authenticate` frame for a subject that is revoked closes the session with `closeCodes.forbidden`.
2. Change `src/auth/revocation.ts`: `revocationRoutes` takes a third parameter, the function `onRevoked`. The `POST` route calls it after the revocation, so the sessions of the account close before the answer.
3. Change `src/server.ts`: it passes a function that calls `closeAccount(sessions, account, closeCodes.forbidden)`.
4. The check of the revocation comes after the check of the token, so an invalid token of a revoked account still closes the session with `closeCodes.tokenInvalid`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-16: a revocation closes every open session with 4403` | `tests/session-revocation.test.ts` | With two open sessions of the account `a1`, a signed revocation of `a1` closes both with code 4403. |
| `CON-17: a token of a revoked account closes with 4403` | same | After the revocation of `a1`, a new session with a valid token of `a1` closes with code 4403, and a new session of `a2` opens. |

**Acceptance**

```sh
bun test tests/session-revocation.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A session of a service is not closed by the revocation of an account.
- [ ] The revocation route answers after the sessions are closed.

**Out of scope.** The deletion of the device registrations, the key packages, the grants and the messages of a revoked account. No requirement asks for it.

### M1-S2-T09 Remove a device and close its sessions

- Size: medium
- Depends on: M1-S2-T05
- Implements: CON-50, PSH-7, PSH-9
- Read: docs/specs/push/push-notifications.md section 4.1 "Device registration"; docs/specs/connection/connection.md section 4.6 "Close codes"
- Files: change `src/devices/routes.ts`; change `src/server.ts`; create `tests/device-remove.test.ts`
- Gives:
  - `deviceRoutes` in `src/devices/routes.ts`: `deviceRoutes(devices: Devices, deps: AuthDeps, onRemoved: (member: MemberRef) => Promise<void>): Route[]`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)

**Goal.** A client removes a device with a `DELETE` request, and the gateway closes the open sessions of the device immediately.

**Steps**
1. Change `src/devices/routes.ts`: `deviceRoutes` takes a third parameter, the function `onRemoved`, and gives the route `DELETE /v1/devices/{device_id}`. The route authenticates the request, removes the device of the account of the token, calls `onRemoved` and answers status 204.
2. A removal of an unknown device gets status 404, and a failed check of the request gets the status of `authStatus`. A device of another account is not found for the account of the token.
3. Change `src/server.ts`: it passes a function that closes the sessions of the device with `closeCodes.forbidden` and writes the audit event `device_removed`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-7: a device is removed with DELETE` | `tests/device-remove.test.ts` | A `DELETE` request to `/v1/devices/device-0001` with a valid token gets status 204, and the device is no longer in the list of the account. |
| `PSH-7: another method is refused` | same | A `POST` request to `/v1/devices/device-0001` gets status 405. |
| `PSH-9: a removal of an unknown device gets 404` | same | A `DELETE` request for `device-9999` gets status 404, and a `DELETE` request for a device of another account gets status 404. |
| `CON-50: a removal closes the sessions of the device with 4403` | same | An open session of `device-0001` closes with code 4403 when the device is removed, and a session of `device-0002` of the same account stays open. |

**Acceptance**

```sh
bun test tests/device-remove.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The route removes a device only through the account of the connection token.
- [ ] The function `onRemoved` is the only place that learns about a removed device.

**Out of scope.** The removal of the pending events of the device and the removal from the groups. The cards M1-S4-T08 and M1-S3-T10 have them.

### M1-S2-T10 Limit the frames of a session

- Size: medium
- Depends on: M1-S2-T05
- Implements: CON-18, CON-19, CON-22, CON-23, CON-51
- Read: docs/specs/connection/connection.md section 4.6 "Close codes"; docs/specs/connection/connection.md section 4.7 "Backpressure"
- Files: change `src/session/sessions.ts`; create `tests/session-limits.test.ts`
- Gives:
  - `sendFrame` in `src/session/sessions.ts`: `sendFrame(socket: Socket, frame: unknown, limitBytes: number): boolean`
- Uses:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)
  - `Socket` in `src/session/sessions.ts`: `interface Socket { send(text: string): number; close(code: number, reason: string): void; getBufferedAmount(): number }` (M1-S2-T04)

**Goal.** The gateway closes a session that exceeds a limit. The limits are the sessions of an account, the size of a frame, the frames per minute and the unsent data of the socket.

**Steps**
1. Change `src/session/sessions.ts`: a new session for an account that already has `MAX_SESSIONS_PER_ACCOUNT` open sessions closes immediately with `closeCodes.rateLimited`.
2. A text frame whose length in bytes is above `MAX_FRAME_BYTES` closes the session with `closeCodes.tooLarge`. The runtime closes a frame above 1 MiB with code 1009 before the gateway reads it.
3. Every frame of the member counts toward `FRAMES_PER_MINUTE` in a window of one minute, and a session that sends more closes with `closeCodes.rateLimited`. A `receipt` frame and a `heartbeat_ack` frame do not count.
4. `sendFrame` writes the JSON text of the frame and gives false when the unsent data of the socket is above `MAX_UNSENT_BYTES`. A session whose unsent data exceeds the limit closes with `closeCodes.slow`.
5. The audit event `rate_limited` is written for each close with code 4429.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-18: the third session of an account closes with 4429` | `tests/session-limits.test.ts` | With `MAX_SESSIONS_PER_ACCOUNT` set to 2, the third session of the account `a1` closes with code 4429. |
| `CON-19: a frame above 64 KiB closes with 4413` | same | An open session that sends a text frame of 65537 bytes closes with code 4413, and a frame of 65536 bytes does not close it. |
| `CON-22: more than 120 frames per minute closes with 4429` | same | With a manual clock, an open session that sends 121 frames in one minute closes with code 4429 at the 121st frame. |
| `CON-51: receipts and heartbeat acknowledgements do not count` | same | With `FRAMES_PER_MINUTE` set to 2, an open session that sends a `heartbeat_ack` frame, a `receipt` frame and two `publish` frames stays open, and it closes with code 4429 at the next frame. |
| `CON-23: unsent data above 1 MiB closes with 1013` | same | An open session that does not read receives frames until the unsent data is above 1 MiB, and then it closes with code 1013. |

**Acceptance**

```sh
bun test tests/session-limits.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The limit of frames counts the frames of the member and not the frames of the gateway.
- [ ] A frame that the gateway rejects for its size is not parsed.

### M1-S2-T11 Send the heartbeat and close idle sessions

- Size: small
- Depends on: M1-S2-T05
- Implements: CON-24, CON-25, CON-26
- Read: docs/specs/connection/connection.md section 4.5 "The heartbeat"
- Files: change `src/session/sessions.ts`; create `tests/heartbeat.test.ts`
- Gives: none
- Uses:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)

**Goal.** The gateway proves that a session is alive with a heartbeat frame and closes a session that sends no frame.

**Steps**
1. Change `src/session/sessions.ts`: `message` sets `lastFrameAt` to the clock for every frame of the socket, in both states, and `open` sets `lastFrameAt` and `lastBeatAt` to the clock.
2. `sweep` sends the frame `{"type":"heartbeat"}` to every open session whose `lastBeatAt` is `HEARTBEAT_SECONDS` or more old, and sets `lastBeatAt` to the clock.
3. `sweep` closes an open session with `closeCodes.idle` when the clock is `IDLE_SECONDS` or more after `lastFrameAt`.
4. The gateway does nothing with a `heartbeat_ack` frame other than count it as a frame of the session.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-24: the gateway sends a heartbeat every 30 seconds` | `tests/heartbeat.test.ts` | After the clock advances 30 seconds and the gateway sweeps, an open session receives `{"type":"heartbeat"}`. |
| `CON-25: a session that answers the heartbeat stays open` | same | A session that answers each `heartbeat` frame with `{"type":"heartbeat_ack"}` is still open after 60 seconds of the clock and two sweeps. |
| `CON-26: a session without frames for 45 seconds closes with 1001` | same | A session that sends no frame closes with code 1001 after the clock advances 45 seconds and the gateway sweeps. |

**Acceptance**

```sh
bun test tests/heartbeat.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/session/sessions.ts` uses no timer of the runtime for the heartbeat.
- [ ] The heartbeat frame has no field except `type`.

### M1-S2-T12 Stop the gateway and add the demonstration

- Size: medium
- Depends on: M1-S2-T09, M1-S2-T11
- Implements: CON-28, CON-29
- Read: docs/specs/operations/service-operations.md section 4.4 "Shutdown"; docs/specs/connection/connection.md section 4.6 "Close codes"
- Files: change `src/shutdown.ts`; change `src/server.ts`; create `scripts/demo-s2.ts`; create `tests/shutdown.test.ts`
- Gives:
  - `ShutdownDeps` in `src/shutdown.ts`: `interface ShutdownDeps { health: Health; sessions: Sessions; inFlight: () => number; stopServer: () => Promise<void>; closeStore: () => Promise<void>; wait?: (ms: number) => Promise<void> }`
  - `Gateway` in `src/server.ts`: `interface Gateway { url: string; port: number; clock: Clock; store: Store; router: Router; metrics: Metrics; health: Health; revocations: Revocations; devices: Devices; sessions: Sessions; auth: AuthDeps; sweep(): Promise<void>; beginShutdown(): void; stop(): Promise<void> }`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `Health` in `src/ops/health.ts`: `interface Health { setState(state: "starting" | "ready" | "stopping"): void; state(): string; routes(issuerKeys: IssuerKeys): Route[] }` (M1-S1-T11)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Router` in `src/http/router.ts`: `interface Router { add(route: Route): void; handle(request: Request, context: RequestContext): Promise<Response> }` (M1-S1-T05)
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }` (M1-S2-T04)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** The gateway stops accepting sessions before it closes the open ones, and a script shows a session from its opening to the idle close.

**Steps**
1. Change `src/shutdown.ts`: `ShutdownDeps` gets the field `sessions`. The returned function sets the state `stopping`, closes every session with `closeCodes.restart`, waits for the requests in flight, stops the listener and closes the store.
2. Change `src/server.ts`: `beginShutdown` sets the state `stopping` and closes every session, and `stop` runs the whole shutdown function. The fetch handler answers status 503 for an upgrade request when the state is not `ready`.
3. Create `scripts/demo-s2.ts`. The script starts a test gateway, registers the device `demo-device-1` for the account `a1` and opens a session for it.
4. The script prints `session opened for account a1`, advances the clock until the first heartbeat arrives, prints `heartbeat received`, sends no frame, prints `session closed with code 1001` when the session closes, and stops the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-28: a shutdown closes every session with 1012` | `tests/shutdown.test.ts` | An open session closes with code 1012 when `beginShutdown()` is called. |
| `CON-29: a shutdown refuses a new session` | same | After `beginShutdown()`, an upgrade request to `/v1/connect` gets status 503. |

**Acceptance**

```sh
bun test tests/shutdown.test.ts
bun run scripts/demo-s2.ts
bun run check
```

Expected: `2 pass`, `0 fail`; `session closed with code 1001`; exit code 0

**Done when**
- [ ] `src/shutdown.ts` names no route.
- [ ] `scripts/demo-s2.ts` writes no token and no secret.

## Carried

None.

## Not by test

| Requirement | How it is verified |
| --- | --- |
| CON-38 | A person opens a session with the header `Sec-WebSocket-Extensions: permessage-deflate` and reads the answer of the handshake. The answer has no `Sec-WebSocket-Extensions` header. |

## Sprint check

```sh
bun run check
bun test tests/devices.test.ts tests/device-token.test.ts tests/upgrade.test.ts tests/sessions.test.ts tests/session-auth.test.ts tests/session-service.test.ts tests/session-token.test.ts tests/session-revocation.test.ts tests/device-remove.test.ts tests/session-limits.test.ts tests/heartbeat.test.ts tests/shutdown.test.ts
```

Expected: exit code 0; `0 fail`

## Demonstration

A person runs the script of the sprint and watches a session from its opening to the idle close.

```sh
bun run scripts/demo-s2.ts
```

Expected: `session opened for account a1`, `heartbeat received` and `session closed with code 1001`

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S2-T01 | none | The device registry is a plain module over the store. |
| M1-S2-T02 | none | The encryption of the token uses the built-in cryptography of the runtime. |
| M1-S2-T03 | none | The upgrade check is a plain function over a request. |
| M1-S2-T04 | none | The session registry is a plain module over the socket handlers. |
| M1-S2-T05 | none | The authentication uses the token check and the proof check of the first sprint. |
| M1-S2-T06 | none | The service session is a branch of the authentication. |
| M1-S2-T07 | none | The token refresh is a branch of the authentication. |
| M1-S2-T08 | none | The revocation closes the sessions of an account through one function. |
| M1-S2-T09 | none | The removal of a device is a route and one function of the sessions. |
| M1-S2-T10 | none | The limits extend the session registry and the limit module. |
| M1-S2-T11 | none | The heartbeat extends the sweep of the session registry. |
| M1-S2-T12 | none | The shutdown and the demonstration script need no skill. |
