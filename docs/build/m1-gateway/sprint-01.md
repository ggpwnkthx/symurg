# M1-S1 Foundation and sessions

Milestone: M1 gateway
Sprint: M1-S1
Depends on: none
Requirements: OPS 1-6, 9-10; SEC 1-8, 10-11, 13-16, 18-19, 21-23; CON 1-26, 28-37; PSH 1-6, 40; ENC 1-2
Specifications: docs/specs/connection/connection.md, docs/specs/security/security-controls.md, docs/specs/operations/service-operations.md, docs/specs/push/push-notifications.md, docs/specs/encryption/end-to-end-encryption.md
Tasks: 14
New dependencies: typescript (type check)

## Goal

A gateway process starts from its environment, answers its HTTP paths and accepts authenticated WebSocket sessions.
A device registers with a public key, and a session follows the heartbeat, the limits and the close codes.

## Prerequisites

Bun is installed, and the repository has no source file.

```sh
bun --version
```

Expected: exit code 0.

## Deliveries

- D1: A gateway starts from the environment and answers its health paths (M1-S1-T02, M1-S1-T05)
- D2: A client registers a device and opens an authenticated session that receives a heartbeat (M1-S1-T08, M1-S1-T10, M1-S1-T13)
- D3: The gateway closes a session for each limit and each close code of the specification (M1-S1-T09, M1-S1-T11, M1-S1-T12)
- D4: The demonstration script opens a session, receives a heartbeat and closes it (M1-S1-T14)

## Tasks

### M1-S1-T01 Create the project and the shared types

- Size: medium
- Depends on: none
- Implements: OPS-10
- Read: docs/specs/operations/service-operations.md section 4.5 "The clock"
- Files: create `package.json`; create `tsconfig.json`; create `src/result.ts`; create `src/clock.ts`; create `tests/clock.test.ts`
- Gives:
  - `Outcome` in `src/result.ts`: `type Outcome<T> = Success<T> | Failure | Unknown`
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>`
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure`
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown`
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }`
  - `systemClock` in `src/clock.ts`: `systemClock(): Clock`
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }`
- Uses: none

**Goal.** The project has its check command, its strict type check and the result and clock types that every module uses.

**Steps**
1. Create `package.json` with the name `gateway`, the type `module`, the scripts `check` as `tsc --noEmit && bun test` and `test` as `bun test`, and the dev dependency `typescript`.
2. Create `tsconfig.json` with `strict`, `noUncheckedIndexedAccess`, `noEmit`, `moduleResolution` `bundler`, `target` `ESNext`, `lib` `["ESNext"]` and `types` `["bun"]`.
3. Create `src/result.ts` with `Outcome`, `success`, `failure` and `unknown`. A `Failure` has `ok` false, `reason` and `message`, and an `Unknown` has `ok` null, `cause` and `message`.
4. Create `src/clock.ts` with `Clock`, `systemClock` and `manualClock`. `systemClock` returns `Date.now()`, and `manualClock` returns a clock that moves only with `advance`.
5. Run `bun install` to write the lock file.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-10: the manual clock moves only with advance` | `tests/clock.test.ts` | A manual clock at 1000 returns 1000, and after `advance(30000)` it returns 31000. |
| `OPS-10: the system clock follows the time` | same | The value of `systemClock().now()` is between the time before the call and the time after the call. |

**Acceptance**

```sh
bun test tests/clock.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/result.ts` and `src/clock.ts` have no import.
- [ ] The script `check` runs the type check before the tests.

### M1-S1-T02 Read the configuration and the secrets

- Size: medium
- Depends on: M1-S1-T01
- Implements: OPS-1, OPS-2, OPS-3, SEC-1, SEC-2, SEC-3, PSH-40
- Read: docs/specs/operations/service-operations.md section 4.1 "Configuration"; docs/specs/security/security-controls.md section 4.2 "Secrets"; docs/specs/push/push-notifications.md section 4.3 "The adapters"
- Files: create `src/config.ts`; create `tests/config.test.ts`
- Gives:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default`
  - `loadConfig` in `src/config.ts`: `loadConfig(env: Record<string, string | undefined>): Outcome<Config>`
  - `readSecretFile` in `src/config.ts`: `readSecretFile(path: string): Outcome<string>`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)

**Goal.** The gateway reads every setting from the environment and its secrets from protected files. It stops at the first setting that is missing or not valid.

**Steps**
1. Create `src/config.ts` with `Config`, `loadConfig` and `readSecretFile`. `loadConfig` reads every setting from `env`. A property of `Config` has the name of its setting in lower camel case: `OIDC_ISSUER` becomes `issuer` and `MAX_SESSIONS_PER_ACCOUNT` becomes `maxSessionsPerAccount`.
2. Read `DATA_DIR`, `PORT`, `TLS_CERT_FILE`, `TLS_KEY_FILE`, `TRUSTED_PROXIES`, `ORIGIN_ALLOWLIST`, `OIDC_ISSUER`, `OIDC_AUDIENCE`, `OIDC_SCOPE`, `OIDC_ALGORITHMS` and `TOKEN_MAX_LIFETIME_SECONDS`.
3. Read `PUBLISH_POLICY`, `PUBLISH_CREDENTIALS`, `OPERATOR_CREDENTIALS`, `DATA_KEY`, `PROVIDER_CA`, `APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_KEY_FILE`, `APNS_BUNDLE_ID`, `APNS_HOST`, `FCM_PROJECT_ID`, `FCM_CLIENT_EMAIL`, `FCM_PRIVATE_KEY_FILE`, `FCM_HOST`, `FCM_TOKEN_URL`, `VAPID_SUBJECT`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY_FILE` and `WEBPUSH_ENDPOINT_ALLOWLIST`.
4. The limit settings and their defaults are `SESSIONS_PER_MINUTE_PER_ADDRESS` 30, `MAX_WAITING_SESSIONS` 1000, `MAX_SESSIONS_PER_ACCOUNT` 10, `FRAMES_PER_MINUTE` 120, `MAX_UNSENT_BYTES` 1048576, `MESSAGES_PER_MINUTE_PER_SENDER` 120, `MESSAGES_PER_MINUTE_PER_ACCOUNT` 600, `TOPIC_TTL_SECONDS` 604800, `MAX_TOPIC_TTL_SECONDS` 2592000 and `TOKEN_MAX_LIFETIME_SECONDS` 3600.
5. A setting whose name ends with `_FILE` names a secret file, and `loadConfig` reads it with `readSecretFile`. The other secrets come from the environment.
6. `readSecretFile` gives the content, `failure("unreadable", "The secret file cannot be read.")` or `failure("mode", "The secret file must have mode 0600.")`.
7. A VAPID setting that is absent is null. A present VAPID setting must be valid: the subject is an `https` or `mailto` URL whose host is not `localhost`, the public key is base64url without `=` that decodes to 65 bytes, and the private key is base64url without `=` that decodes to 32 bytes. An invalid setting gives `failure("invalid", "The setting VAPID_SUBJECT is not valid.")` for its own name.
8. `loadConfig` stops at the first missing or invalid setting: `failure("missing", "The setting DATA_DIR is missing.")` or `failure("invalid", "The setting ORIGIN_ALLOWLIST is not valid.")`. An origin must be a URL, the policy must be JSON, and a credential hash must have 64 hexadecimal characters.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-1: a setting comes from the environment` | `tests/config.test.ts` | With `ORIGIN_ALLOWLIST=https://app.example`, `loadConfig` gives the list `["https://app.example"]`. |
| `OPS-2 OPS-3: a missing setting is named` | same | Without `DATA_DIR`, the result is a failure with the reason `missing` and the message `The setting DATA_DIR is missing.` |
| `OPS-2 OPS-3: an invalid setting is named` | same | With `ORIGIN_ALLOWLIST=not a url`, the result is a failure with the reason `invalid` and the message `The setting ORIGIN_ALLOWLIST is not valid.` |
| `SEC-1: a secret comes from a file` | same | With `DATA_KEY_FILE` set to a file of mode `0600` that holds `ab`, the config has the data key `ab`. |
| `SEC-1: a secret comes from the environment` | same | With `DATA_KEY=ab`, the config has the data key `ab`. |
| `SEC-2: a secret file with another mode stops the start` | same | With `DATA_KEY_FILE` set to a file of mode `0644`, the result is a failure with the reason `mode`. |
| `SEC-3: an invalid publish policy stops the start` | same | With `PUBLISH_POLICY={`, the result is a failure with the reason `invalid` and the message `The setting PUBLISH_POLICY is not valid.` |
| `PSH-40: an invalid VAPID setting stops the start` | same | With `VAPID_SUBJECT=https://localhost`, with a `VAPID_PUBLIC_KEY` of 64 bytes, with a `VAPID_PUBLIC_KEY` of 65 bytes that ends with `=`, and with a `VAPID_PRIVATE_KEY_FILE` of 31 bytes, the result is a failure with the reason `invalid` and a message that names the setting. |

**Acceptance**

```sh
bun test tests/config.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `loadConfig` reads no file except through `readSecretFile`.
- [ ] No default value is a secret.

### M1-S1-T03 Write the log lines and the audit events

- Size: medium
- Depends on: M1-S1-T01
- Implements: SEC-4, SEC-5, SEC-6, SEC-7, SEC-8, SEC-10, SEC-11, SEC-23
- Read: docs/specs/security/security-controls.md section 4.3 "Logs and audit events"
- Files: create `src/logger.ts`; create `tests/logger.test.ts`
- Gives:
  - `Logger` in `src/logger.ts`: `interface Logger { info(event: string, fields?: Fields): void; warn(event: string, fields?: Fields): void; error(event: string, fields?: Fields): void; audit(event: string, fields: AuditFields): void }`
  - `createLogger` in `src/logger.ts`: `createLogger(clock: Clock, write: (line: string) => void): Logger`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)

**Goal.** Every log line and every audit event is one JSON object, and no secret and no content of a message reaches the log.

**Steps**
1. Create `src/logger.ts` with `Logger` and `createLogger`. Each method writes one line that is `JSON.stringify` of an object with `time`, `level`, `event` and the fields.
2. The `time` field is `clock.now()` in milliseconds, and the `level` is `info`, `warn`, `error` or `audit`.
3. Drop every field whose key matches `/(token|authorization|secret|credential|device_token|endpoint|envelope|ciphertext|display_text|wrapped_key|content)/`, at every depth.
4. Drop an object that is empty after the redaction, so a `headers` object that holds only an `authorization` key does not appear.
5. `audit` takes the fields `account`, `address` and `result`, and it applies the same redaction as the other levels.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-4: a log line is one JSON object` | `tests/logger.test.ts` | A call `info("started", { port: 3000 })` writes one line that parses to an object with `time` 1000, `level` `info`, `event` `started` and `port` 3000. |
| `SEC-5: a token and a credential are not logged` | same | With the fields `token`, `authorization` and `credential`, the line does not contain `token-marker-1` or `credential-marker-1`. |
| `SEC-6: a device token and a subscription are not logged` | same | With the fields `device_token` and `endpoint`, the line does not contain `token-marker-2` or `endpoint-marker-1`. |
| `SEC-7: the content of a message is not logged` | same | With the field `envelope`, the line does not contain `envelope-marker-2`. |
| `SEC-8: an authorization header is not logged` | same | With the field `headers` that holds only `authorization`, the line has no key `headers` and no key `authorization`. |
| `SEC-23: the display text of a message is not logged` | same | With the field `display_text`, the line does not contain `display-marker-2`. |
| `SEC-10: an audit event has its five fields` | same | A call `audit("session_opened", { account: "a1", address: "127.0.0.1", result: "ok" })` writes a line with `time`, `event` `session_opened`, `account` `a1`, `address` `127.0.0.1` and `result` `ok`. |
| `SEC-11: an audit event has no secret` | same | An audit call with the field `token` writes a line that does not contain `token-marker-3`. |

**Acceptance**

```sh
bun test tests/logger.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `createLogger` writes no line for an empty field list other than the three keys.
- [ ] The redaction list is one regular expression in `src/logger.ts`.

### M1-S1-T04 Create the data store and its tables

- Size: medium
- Depends on: M1-S1-T01, M1-S1-T02
- Implements: none
- Read: docs/specs/messaging/messaging.md section 4.6 "The queue"
- Files: create `src/store/store.ts`; create `src/store/schema.ts`; create `tests/store.test.ts`
- Gives:
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }`
  - `openStore` in `src/store/store.ts`: `openStore(dataDir: string): Outcome<Store>`
  - `applySchema` in `src/store/schema.ts`: `applySchema(store: Store): void`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)

**Goal.** The gateway keeps its data in one SQLite file in the data directory, and every table of the product exists from the first start.

**Steps**
1. Create `src/store/store.ts` with `Store` and `openStore`. `openStore` opens the file `gateway.sqlite` in the data directory with `bun:sqlite`, sets the journal mode to WAL and the busy timeout to 5000 milliseconds, and calls `applySchema`.
2. `run`, `get` and `all` take one statement with `?` parameters. `openStore` gives `failure("store", "The data directory cannot be opened.")` when the directory is missing or not writable.
3. Create `src/store/schema.ts` with `applySchema`, which creates each table and each index with `create ... if not exists`.
4. `devices` has `account`, `device_id`, `platform`, `token`, `public_key` and `created_at`, with the primary key `(account, device_id)`. `pending` has `message_id`, `device_id`, `sender`, `account`, `topic`, `sequence`, `envelope`, `display_text` and `expires_at`, with the primary key `(message_id, device_id)`.
5. `sequences` has `account`, `topic` and `last_value`. `idempotency` has `sender`, `key`, `message_id`, `sequence`, `envelope_hash` and `created_at`, with the primary key `(sender, key)`. `topic_settings` has `account`, `topic`, `ttl_seconds` and `history`.
6. `revocations` has `account` and `revoked_at`. `history` has `message_id`, `sender`, `account`, `topic`, `sequence`, `envelope` and `expires_at`, with the primary key `message_id`. `push_attempts` has `id`, `device_id`, `message_id`, `platform`, `attempt`, `next_at` and `state`.
7. Create the indexes `pending_by_device` on `pending (device_id, sequence)`, `pending_by_expiry` on `pending (expires_at)`, `history_by_topic` on `history (account, topic, sequence)` and `history_by_expiry` on `history (expires_at)`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `store: rows stay after the store reopens` | `tests/store.test.ts` | Write the account `a1` into `revocations`, close the store, open it again and read `a1` from `revocations`. |
| `store: a missing data directory is a failure` | same | `openStore` on a path that does not exist gives a failure with the reason `store`. |

**Acceptance**

```sh
bun test tests/store.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/store/store.ts` has no SQL statement.
- [ ] `applySchema` creates no table twice.

### M1-S1-T05 Serve the HTTP paths and the health answers

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T03, M1-S1-T04
- Implements: OPS-4, OPS-5, OPS-6, SEC-18, SEC-19, SEC-21, SEC-22
- Read: docs/specs/operations/service-operations.md section 4.2 "Health and readiness"; docs/specs/security/security-controls.md section 5 "Requirements"
- Files: create `src/http/router.ts`; create `src/http/respond.ts`; create `src/http/server.ts`; create `src/app.ts`; create `src/main.ts`; create `tests/http.test.ts`
- Gives:
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }`
  - `createRouter` in `src/http/router.ts`: `createRouter(routes: Route[], origins: string[]): (req: Request, address: string) => Promise<Response | null>`
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response`
  - `readJsonBody` in `src/http/respond.ts`: `readJsonBody(req: Request, limitBytes: number): Promise<Outcome<unknown>>`
  - `SocketData` in `src/http/server.ts`: `interface SocketData { address: string }`
  - `Socket` in `src/http/server.ts`: `type Socket = ServerWebSocket<SocketData>`
  - `SocketHandlers` in `src/http/server.ts`: `interface SocketHandlers { open(ws: Socket): void; message(ws: Socket, data: string | Uint8Array): void; close(ws: Socket): void }`
  - `startServer` in `src/http/server.ts`: `startServer(config: Config, handle: (req: Request, server: Server) => Promise<Response | undefined>, sockets: SocketHandlers): ServerHandle`
  - `ServerHandle` in `src/http/server.ts`: `interface ServerHandle { port: number; stop(): Promise<void> }`
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[]): Promise<Outcome<App>>`
  - `App` in `src/app.ts`: `interface App { port: number; clock: Clock; store: Store; setReady(ready: boolean): void; stop(): Promise<void> }`
  - `main` in `src/main.ts`: `main(): Promise<void>`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)
  - `loadConfig` in `src/config.ts`: `loadConfig(env: Record<string, string | undefined>): Outcome<Config>` (M1-S1-T02)
  - `createLogger` in `src/logger.ts`: `createLogger(clock: Clock, write: (line: string) => void): Logger` (M1-S1-T03)
  - `openStore` in `src/store/store.ts`: `openStore(dataDir: string): Outcome<Store>` (M1-S1-T04)

**Goal.** The gateway process starts on a port, routes its HTTP paths and answers the health and readiness paths.

**Steps**
1. Create `src/http/router.ts` with `Route` and `createRouter`. A path segment that starts with `:` is a parameter. A request for a known path with another method gets status 405 with the body `{"error":"method_not_allowed"}`, and the router returns null for an unknown path.
2. Create `src/http/respond.ts` with `jsonResponse` and `readJsonBody`. `readJsonBody` gives the parsed body, `failure("too_large", "The body is too large.")` above `limitBytes` bytes or `failure("bad_json", "The body is not valid JSON.")`.
3. `createRouter` answers status 413 with the body `{"error":"too_large"}` when the `Content-Length` header is above 131072 bytes, before it looks for a route.
4. `createRouter` adds the header `Access-Control-Allow-Origin` with the value of the `Origin` header only when that origin is in `origins`.
5. Create `src/http/server.ts` with `SocketData`, `Socket`, `SocketHandlers`, `ServerHandle` and `startServer`. `startServer` calls `Bun.serve` with the port, the TLS certificate and key when the config has them, `maxPayloadLength` 1048576 and the socket handlers.
6. Create `src/app.ts` with `startApp` and `App`. `startApp` calls `loadConfig`, `createLogger` and `openStore`, builds the router with the routes `/healthz`, `/readyz` and `extraRoutes`, and starts the server. The result is the app, the failure of the configuration, or `unknown("server", "The server did not start.")`.
7. `/healthz` answers status 200 with `{"status":"ok"}`. `/readyz` answers status 200 with `{"status":"ready"}` when the app is ready and status 503 with `{"status":"not_ready"}` after `setReady(false)`.
8. Create `src/main.ts` with `main`. It calls `startApp` with `process.env`, writes a failure to the standard error and exits with code 1.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-4: the health path answers 200` | `tests/http.test.ts` | A `GET` request to `/healthz` on a started app has status 200 and the body `{"status":"ok"}`. |
| `OPS-5: the readiness path answers 200` | same | After the start, a `GET` request to `/readyz` has status 200 and the body `{"status":"ready"}`. |
| `OPS-6: the readiness path answers 503 when the app is not ready` | same | After `setReady(false)`, a `GET` request to `/readyz` has status 503 and the body `{"status":"not_ready"}`. |
| `SEC-18: an unknown origin gets no CORS header` | same | A request with the `Origin` header `https://evil.example` has no `Access-Control-Allow-Origin` header, and a request with an allowed origin has that header with the origin. |
| `SEC-19: a body over 128 KiB gets 413` | same | A `POST` request to `/v1/messages` with a body of 131073 bytes gets status 413. |
| `SEC-21: an unknown path gets 404` | same | A `GET` request to `/v1/unknown` gets status 404 and the body `{"error":"not_found"}`. |
| `SEC-22: an unknown method gets 405` | same | A `PUT` request to `/healthz` gets status 405. |

**Acceptance**

```sh
bun test tests/http.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/http/server.ts` names no route.
- [ ] `main` reads no setting itself.

### M1-S1-T06 Verify the OpenID Connect access tokens

- Size: medium
- Depends on: M1-S1-T01, M1-S1-T02
- Implements: CON-9, CON-10, CON-11, CON-12, CON-31, CON-32, CON-33, CON-34
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"
- Files: create `src/auth/keys.ts`; create `src/auth/tokens.ts`; create `tests/issuer.ts`; create `tests/tokens.test.ts`
- Gives:
  - `KeyFetcher` in `src/auth/keys.ts`: `type KeyFetcher = (url: string) => Promise<Outcome<JsonWebKeySet>>`
  - `KeyStore` in `src/auth/keys.ts`: `interface KeyStore { keyFor(kid: string): Promise<Outcome<CryptoKey>> }`
  - `createKeyStore` in `src/auth/keys.ts`: `createKeyStore(issuer: string, clock: Clock, fetcher: KeyFetcher): KeyStore`
  - `Claims` in `src/auth/tokens.ts`: `interface Claims { sub: string; scope: string[]; exp: number; iat: number }`
  - `TokenVerifier` in `src/auth/tokens.ts`: `interface TokenVerifier { verify(token: string): Promise<Outcome<Claims>> }`
  - `createTokenVerifier` in `src/auth/tokens.ts`: `createTokenVerifier(config: Config, clock: Clock, keys: KeyStore): TokenVerifier`
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(): Promise<TestIssuer>`
  - `TestIssuer` in `tests/issuer.ts`: `interface TestIssuer { issuer: string; token(claims: Record<string, unknown>): Promise<string>; rotate(): Promise<void>; stop(): Promise<void> }`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)

**Goal.** The gateway verifies the access tokens of the configured OpenID Connect issuer with the public keys of that issuer.

**Steps**
1. Create `tests/issuer.ts` with `startTestIssuer` and `TestIssuer`. The issuer serves `/.well-known/openid-configuration` with its `jwks_uri` and serves the JWKS document. `token(claims)` signs a JWT with the current key and fills `iss`, `aud`, `iat`, `exp` and `scope` with valid defaults. `rotate()` adds a new key.
2. Create `src/auth/keys.ts` with `KeyFetcher`, `KeyStore` and `createKeyStore`. The store fetches the configuration document and then the JWKS document, and it keeps the keys for 1 hour of the clock.
3. `keyFor` fetches the keys again when the key identifier is unknown or when the keys are older than 1 hour, at most one time per call. The results are the key, `failure("keys", "The public keys of the issuer are not available.")` and `failure("unknown_kid", "The issuer has no key with this identifier.")`.
4. Create `src/auth/tokens.ts` with `Claims`, `TokenVerifier` and `createTokenVerifier`. `verify` splits the token, reads the header, verifies the signature with the key of the key identifier and returns the claims.
5. `verify` gives `failure("token", "The connection token is not valid.")` for a malformed token, a wrong signature, an issuer that is not `config.issuer`, an audience that is not `config.audience`, and an `exp` or `nbf` that is not valid at `clock.now()`.
6. The same failure is given for a scope without `config.scope`, for a lifetime `exp - iat` above `config.maxTokenLifetimeSeconds` and for an algorithm that is not in `config.algorithms`.
7. `verify` gives `failure("no_issuer", "No token issuer is configured.")` when `config.issuer` is null, and `unknown("keys", "The public keys of the issuer are not available.")` when the key store gives a failure.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-9: an expired or malformed token is not valid` | `tests/tokens.test.ts` | A token with `exp` 1000 at the clock 2000 and the text `abc` each give a failure with the reason `token`. |
| `CON-10: a wrong signature is not valid` | same | A token that another key signed gives a failure with the reason `token`. |
| `CON-10: another issuer or audience is not valid` | same | A token with another `iss` and a token with another `aud` each give a failure with the reason `token`. |
| `CON-11: another algorithm is not valid` | same | A token with the header `alg` `none` gives a failure with the reason `token`. |
| `CON-12: no issuer rejects every token` | same | With `issuer` null, a well formed token gives a failure with the reason `no_issuer`. |
| `CON-31: a token without the scope is not valid` | same | A token with the scope `openid` and the configured scope `gateway` gives a failure with the reason `token`. |
| `CON-32: a token that lives longer than 1 hour is not valid` | same | A token with `exp - iat` of 7200 seconds gives a failure with the reason `token`. |
| `CON-33 CON-34: the keys are fetched again` | same | After `rotate()`, a token of the new key is valid, and after 1 hour of the clock a token of the next key is valid. |

**Acceptance**

```sh
bun test tests/tokens.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/auth/tokens.ts` has no dependency on a JSON web token library.
- [ ] The verifier compares the algorithm before it reads the key.

### M1-S1-T07 Check the credentials and revoke accounts

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T03, M1-S1-T04, M1-S1-T05
- Implements: SEC-13, SEC-14, SEC-15, SEC-16
- Read: docs/specs/security/security-controls.md section 4.5 "Revocation of an account"; docs/specs/security/security-controls.md section 4.6 "Credentials of publishers and operators"
- Files: create `src/auth/credentials.ts`; create `src/auth/revocation.ts`; create `src/auth/routes.ts`; change `src/app.ts`; create `tests/revocation.test.ts`
- Gives:
  - `hashCredential` in `src/auth/credentials.ts`: `hashCredential(value: string): string`
  - `checkCredential` in `src/auth/credentials.ts`: `checkCredential(value: string, hashes: string[]): boolean`
  - `createRevocation` in `src/auth/revocation.ts`: `createRevocation(store: Store): Revocation`
  - `Revocation` in `src/auth/revocation.ts`: `interface Revocation { revoke(account: string): void; restore(account: string): void; isRevoked(account: string): boolean }`
  - `revocationRoutes` in `src/auth/routes.ts`: `revocationRoutes(revocation: Revocation, config: Config, logger: Logger): Route[]`
  - `readBearerToken` in `src/auth/routes.ts`: `readBearerToken(req: Request): string | null`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)

**Goal.** An operator with a valid credential can revoke an account and restore it, and the gateway stores only the hash of each credential.

**Steps**
1. Create `src/auth/credentials.ts` with `hashCredential` and `checkCredential`. The hash is the SHA-256 of the UTF-8 bytes in hexadecimal, and `checkCredential` compares the hash with each stored hash with `crypto.timingSafeEqual`.
2. Create `src/auth/revocation.ts` with `createRevocation` and `Revocation`. `revoke` writes the account into `revocations` with `insert or replace`, `restore` deletes the row, and `isRevoked` reads the row.
3. Create `src/auth/routes.ts` with `readBearerToken` and `revocationRoutes`. `readBearerToken` reads the `Authorization` header and gives the part after the prefix `Bearer `, or null when the header is absent or has another prefix. The routes are `POST /v1/accounts/:account/revocation` and `DELETE /v1/accounts/:account/revocation`.
4. The handler reads the token with `readBearerToken(req)`. A token that is null or has no match in `config.operatorCredentials` through `checkCredential` gets `jsonResponse(401, { error: "unauthorized" })`.
5. `POST` revokes the account and answers `jsonResponse(200, { account: params.account, revoked: true })`, and `DELETE` restores it and answers with `revoked` false.
6. Each request writes the audit event `account_revoked` with the account, the address and the result `ok` or `denied`.
7. Add the routes to the router in `src/app.ts`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-13: another method is not accepted` | `tests/revocation.test.ts` | A `GET` request to `/v1/accounts/a1/revocation` gets status 405. |
| `SEC-14: a request without an operator credential gets 401` | same | A `POST` request without an `Authorization` header gets status 401 and the body `{"error":"unauthorized"}`. |
| `SEC-14: a header without the Bearer prefix gets 401` | same | A `POST` request with the header `Authorization: token-marker-1` gets status 401, and `readBearerToken` gives null for it. |
| `SEC-15: a revocation stays until it is removed` | same | After a `POST` request for `a1`, `isRevoked("a1")` is true, and after a `DELETE` request it is false. |
| `SEC-16: only the hash of a credential is stored` | same | `hashCredential("c1")` is 64 hexadecimal characters, and the configuration of the app holds that hash and not `c1`. |

**Acceptance**

```sh
bun test tests/revocation.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/auth/credentials.ts` stores no credential.
- [ ] `revocationRoutes` reads no file.

### M1-S1-T08 Register devices with their public keys

- Size: medium
- Depends on: M1-S1-T03, M1-S1-T04, M1-S1-T05, M1-S1-T06, M1-S1-T07
- Implements: PSH-1, PSH-2, PSH-3, PSH-4, PSH-5, PSH-6, ENC-1, ENC-2
- Read: docs/specs/push/push-notifications.md section 4.1 "Device registration"; docs/specs/encryption/end-to-end-encryption.md section 4.1 "Device public keys"
- Files: create `src/devices/registry.ts`; create `src/devices/routes.ts`; change `src/app.ts`; create `tests/device-register.test.ts`
- Gives:
  - `DeviceInput` in `src/devices/registry.ts`: `interface DeviceInput { deviceId: string; platform: string; token: string; publicKey: string }`
  - `DeviceRegistry` in `src/devices/registry.ts`: `interface DeviceRegistry { register(account: string, input: DeviceInput, address: string): Outcome<"created" | "updated">; remove(account: string, deviceId: string): boolean; isRegistered(account: string, deviceId: string): boolean }`
  - `createDeviceRegistry` in `src/devices/registry.ts`: `createDeviceRegistry(store: Store, logger: Logger, platforms: string[]): DeviceRegistry`
  - `deviceRoutes` in `src/devices/routes.ts`: `deviceRoutes(registry: DeviceRegistry, verifier: TokenVerifier, config: Config, logger: Logger): Route[]`
- Uses:
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>` (M1-S1-T01)
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Store` in `src/store/store.ts`: `interface Store { run(sql: string, params?: unknown[]): void; get<T>(sql: string, params?: unknown[]): T | null; all<T>(sql: string, params?: unknown[]): T[]; close(): void }` (M1-S1-T04)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `jsonResponse` in `src/http/respond.ts`: `jsonResponse(status: number, body: unknown, headers?: Record<string, string>): Response` (M1-S1-T05)
  - `readJsonBody` in `src/http/respond.ts`: `readJsonBody(req: Request, limitBytes: number): Promise<Outcome<unknown>>` (M1-S1-T05)
  - `TokenVerifier` in `src/auth/tokens.ts`: `interface TokenVerifier { verify(token: string): Promise<Outcome<Claims>> }` (M1-S1-T06)
  - `readBearerToken` in `src/auth/routes.ts`: `readBearerToken(req: Request): string | null` (M1-S1-T07)

**Goal.** A client with a valid connection token registers its device with a platform, a device token and a public key.

**Steps**
1. Create `src/devices/registry.ts` with `DeviceInput`, `DeviceRegistry` and `createDeviceRegistry`. `register` validates the input and writes the row into `devices`.
2. The device identifier matches `[A-Za-z0-9_-]{8,64}` and the public key is 32 bytes in base64url. An input that does not match gives `failure("invalid", "The device registration is not valid.")`.
3. The platform must be in `platforms`, and the token must not be empty. For `webpush`, the token must be a JSON object with the key `endpoint` and the key `keys` that holds `p256dh` and `auth`. Otherwise `register` gives the same failure.
4. A device identifier that the account already has gets its platform and token replaced, and `register` gives `success("updated")`. A new device identifier gives `success("created")`.
5. If the public key of a known device changes, `register` writes the audit event `device_key_changed` with the account, the address and the result `ok`.
6. If the token is already in `devices` for another account, `register` deletes that row and writes the audit event `device_removed` for the other account.
7. Create `src/devices/routes.ts` with `deviceRoutes`. The route is `POST /v1/devices`. It reads the connection token with `readBearerToken(req)` and verifies it with the verifier. A token that is null or not valid gets status 401 with `{"error":"unauthorized"}`. An invalid registration gets status 400 with `{"error":"bad_request"}`, a new device gets status 201 and a known device gets status 200.
8. Add the route to the router in `src/app.ts`, and pass the list of the platforms whose provider settings are complete.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `PSH-1: another method is not accepted` | `tests/device-register.test.ts` | A `GET` request to `/v1/devices` gets status 405. |
| `PSH-2: a registration without a token gets 401` | same | A `POST` request without an `Authorization` header gets status 401. |
| `PSH-3: an unknown platform gets 400` | same | A registration with the header `Authorization: Bearer <token>` and the platform `sms` gets status 400. |
| `PSH-4: a new device gets 201 and a known device gets 200` | same | The first registration of `d1` for `a1` with `Authorization: Bearer <token>` gets status 201, and the second gets status 200. |
| `PSH-5: a new registration replaces the token` | same | After the registration of `d1` with `Authorization: Bearer <token>` and the token `t2`, the row of `d1` in `devices` has the token `t2`. |
| `PSH-6: a token of another account moves to the new account` | same | After `d9` of `a2` registers the token `t1` of `d1` of `a1` with `Authorization: Bearer <token>`, the table `devices` has no row for `a1` and `d1`. |
| `ENC-1: a registration without a valid public key gets 400` | same | With `Authorization: Bearer <token>`, a registration without `public_key` and a registration with a `public_key` of 31 bytes each get status 400. |
| `ENC-2: a new public key replaces the old key` | same | After the registration of `d1` with `Authorization: Bearer <token>` and the key `k2`, the row of `d1` has the public key `k2` and the audit events contain `device_key_changed`. |

**Acceptance**

```sh
bun test tests/device-register.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/devices/registry.ts` names no HTTP status.
- [ ] The registry writes no device token to the logger.

### M1-S1-T09 Check the WebSocket upgrade requests

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T05
- Implements: CON-1, CON-2, CON-3, CON-4, CON-5
- Read: docs/specs/connection/connection.md section 4.1 "The handshake"; docs/specs/connection/connection.md section 4.5 "Close codes"
- Files: create `src/session/close-codes.ts`; create `src/session/limits.ts`; create `src/session/upgrade.ts`; create `tests/upgrade.test.ts`
- Gives:
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const`
  - `ConnectionLimiter` in `src/session/limits.ts`: `interface ConnectionLimiter { allow(address: string): boolean; waitingFull(): boolean; enterWaiting(): void; leaveWaiting(): void }`
  - `createConnectionLimiter` in `src/session/limits.ts`: `createConnectionLimiter(clock: Clock, perMinute: number, maxWaiting: number): ConnectionLimiter`
  - `checkUpgrade` in `src/session/upgrade.ts`: `checkUpgrade(req: Request, address: string, config: Config, limiter: ConnectionLimiter): Outcome<true>`
  - `statusForReason` in `src/session/upgrade.ts`: `statusForReason(reason: string): number`
- Uses:
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>` (M1-S1-T01)
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)

**Goal.** The gateway accepts an upgrade request only at its WebSocket path, on an encrypted connection, from a permitted origin and below its connection limits.

**Steps**
1. Create `src/session/close-codes.ts` with `closeCodes`. The keys are the names of the close codes of Table 1 of Connection.
2. Create `src/session/limits.ts` with `ConnectionLimiter` and `createConnectionLimiter`. `allow` counts the attempts of each address in the last minute of the clock and gives false above `perMinute`. `waitingFull` is true when the number of waiting sessions is `maxWaiting`.
3. Create `src/session/upgrade.ts` with `checkUpgrade` and `statusForReason`. The function gives `success(true)` only if every check of the next steps passes.
4. The path is `/v1/connect` and the method is `GET`. Another path gives `failure("not_found", "The path is not a WebSocket path.")` and another method gives `failure("method", "The method is not GET.")`.
5. The scheme is `https`, or the `X-Forwarded-Proto` header is `https` and the address is in `config.trustedProxies`. Otherwise the result is `failure("forbidden", "The connection is not encrypted.")`.
6. If the `Origin` header is present and its value is not in `config.origins`, the result is `failure("forbidden", "The origin is not permitted.")`.
7. If `limiter.allow(address)` is false, the result is `failure("rate_limited", "Too many sessions from this address.")`. If `limiter.waitingFull()` is true, the result is `failure("unavailable", "Too many sessions are waiting.")`.
8. `statusForReason` maps `not_found` to 404, `method` to 405, `forbidden` to 403, `rate_limited` to 429, `unavailable` to 503 and every other reason to 400.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-1: another path is not found` | `tests/upgrade.test.ts` | An upgrade request to `/v1/other` gives a failure with the reason `not_found`, and `statusForReason("not_found")` is 404. |
| `CON-2: a plain connection is forbidden` | same | A request with the URL `http://gateway/v1/connect` and no `X-Forwarded-Proto` header gives a failure with the reason `forbidden`. |
| `CON-3: an unknown origin is forbidden` | same | A request with the `Origin` header `https://evil.example` and an allowlist of `https://app.example` gives a failure with the reason `forbidden`. |
| `CON-4: the 31st session of an address is rate limited` | same | After 30 calls of `allow("127.0.0.1")` that return true, the next call returns false, and after 60 seconds of the clock it returns true again. |
| `CON-5: the 1001st waiting session is unavailable` | same | With `maxWaiting` 1000, `waitingFull()` is false after 1000 calls of `enterWaiting()` and true after the next call. |

**Acceptance**

```sh
bun test tests/upgrade.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/session/upgrade.ts` has no import of the session registry.
- [ ] `closeCodes` has no code outside Table 1 of Connection.

### M1-S1-T10 Authenticate sessions and bind them to devices

- Size: medium
- Depends on: M1-S1-T05, M1-S1-T06, M1-S1-T08, M1-S1-T09
- Implements: CON-6, CON-7, CON-8, CON-13, CON-14, CON-15, CON-30
- Read: docs/specs/connection/connection.md section 4.2 "The states of a session"; docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"
- Files: create `src/session/frames.ts`; create `src/session/sessions.ts`; create `src/session/connect.ts`; create `tests/harness.ts`; change `src/app.ts`; create `tests/session-auth.test.ts`
- Gives:
  - `Frame` in `src/session/frames.ts`: `interface Frame { type: string; [key: string]: unknown }`
  - `parseFrame` in `src/session/frames.ts`: `parseFrame(data: string | Uint8Array): Outcome<Frame>`
  - `SessionDeps` in `src/session/sessions.ts`: `interface SessionDeps { config: Config; clock: Clock; verifier: TokenVerifier; devices: DeviceRegistry; logger: Logger; limiter: ConnectionLimiter }`
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions { open(ws: Socket): void; message(ws: Socket, data: string | Uint8Array): Promise<void>; close(ws: Socket): void; sweep(): void; count(account: string): number; closeAll(code: number): void }`
  - `createSessions` in `src/session/sessions.ts`: `createSessions(deps: SessionDeps): Sessions`
  - `connectSockets` in `src/session/connect.ts`: `connectSockets(sockets: SocketHandlers, sessions: Sessions): void`
  - `App` in `src/app.ts`: `interface App { port: number; clock: Clock; store: Store; sessions: Sessions; sweep(): void; setReady(ready: boolean): void; stop(): Promise<void> }`
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[]): Promise<TestGateway>`
  - `TestGateway` in `tests/harness.ts`: `interface TestGateway { baseUrl: string; wsUrl: string; issuer: TestIssuer; app: App; token(account: string): Promise<string>; stop(): Promise<void> }`
- Uses:
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure` (M1-S1-T01)
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }` (M1-S1-T01)
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[]): Promise<Outcome<App>>` (M1-S1-T05)
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(): Promise<TestIssuer>` (M1-S1-T06)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S1-T09)
  - `checkUpgrade` in `src/session/upgrade.ts`: `checkUpgrade(req: Request, address: string, config: Config, limiter: ConnectionLimiter): Outcome<true>` (M1-S1-T09)
  - `statusForReason` in `src/session/upgrade.ts`: `statusForReason(reason: string): number` (M1-S1-T09)

**Goal.** A client opens a session with its connection token and a registered device, and the session is bound to that account and that device.

**Steps**
1. Create `src/session/frames.ts` with `Frame` and `parseFrame`. A text frame must be a JSON object with a string `type`. A binary frame or another value gives `failure("bad_frame", "The frame is not valid.")`.
2. Create `src/session/sessions.ts` with `SessionDeps`, `Sessions` and `createSessions`. The registry keeps one record for each socket with its state `waiting` or `open`, its account and its device.
3. `open` puts the socket in the state `waiting`, calls `limiter.enterWaiting()` and sets the authentication deadline to `clock.now() + 5000`. `sweep` closes a waiting socket past its deadline with `closeCodes.authTimeout`. `close` removes the record and calls `limiter.leaveWaiting()` for a waiting socket.
4. `message` in the state `waiting` parses the frame. A frame that is not `authenticate` closes the socket with `closeCodes.badFrame`. The `authenticate` frame carries `token` and `device_id`.
5. The handler verifies the token. A failure closes the socket with `closeCodes.tokenInvalid`. If `devices.isRegistered(account, device_id)` is false, the socket closes with `closeCodes.forbidden`. Each rejected session writes the audit event `session_rejected`.
6. On success the record becomes `open` with the account and the device, the gateway sends an `authenticated` frame with `session_id` and `heartbeat_seconds` 30, and it writes `session_opened`. In the state `open` only the types `heartbeat_ack`, `receipt` and `publish` are accepted.
7. Create `src/session/connect.ts` with `connectSockets`. It sets the three handlers of `sockets` to the methods of `sessions`. Change `src/app.ts`: when the router returns null, call `checkUpgrade` and `statusForReason`, upgrade with `server.upgrade`, and call `sweep` every second.
8. Create `tests/harness.ts` with `startTestGateway` and `TestGateway`. It starts a test issuer, calls `startApp` with a temporary data directory, the issuer URL, the audience, the scope, an origin and a manual clock, and it gives the base URL, the WebSocket URL and a token for an account.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-6: a valid authenticate frame opens the session` | `tests/session-auth.test.ts` | A socket that sends `{"type":"authenticate","token":"<token>","device_id":"d1"}` for a registered device receives a frame with the type `authenticated` and `heartbeat_seconds` 30. |
| `CON-7: no frame in 5 seconds closes with 4408` | same | A socket that sends nothing closes with code 4408 after the clock advances 5 seconds and the app sweeps. |
| `CON-8: a frame before authentication closes with 4400` | same | A socket whose first frame is `{"type":"heartbeat_ack"}` closes with code 4400. |
| `CON-13: an unknown device closes with 4403` | same | An `authenticate` frame for the device `d9`, which is not registered, closes with code 4403. |
| `CON-14: a session belongs to the account of its token` | same | After a session for `a1` and `d1` is open, `count("a1")` is 1 and `count("a2")` is 0. |
| `CON-15: a waiting session receives no frame` | same | A socket that sends no frame receives nothing in 4 seconds of the clock. |
| `CON-30: an unknown frame type closes with 4400` | same | An open session that sends `{"type":"subscribe"}` closes with code 4400. |

**Acceptance**

```sh
bun test tests/session-auth.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/session/sessions.ts` uses no timer of the runtime.
- [ ] The harness starts a new data directory for each test.

### M1-S1-T11 Close sessions for revocation and token expiry

- Size: medium
- Depends on: M1-S1-T07, M1-S1-T10
- Implements: CON-16, CON-17, CON-35, CON-36, CON-37
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"; docs/specs/security/security-controls.md section 4.5 "Revocation of an account"
- Files: change `src/session/sessions.ts`; change `src/app.ts`; create `tests/session-token.test.ts`
- Gives:
  - `SessionDeps` in `src/session/sessions.ts`: `interface SessionDeps { config: Config; clock: Clock; verifier: TokenVerifier; devices: DeviceRegistry; logger: Logger; limiter: ConnectionLimiter; revocation: Revocation }`
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions { open(ws: Socket): void; message(ws: Socket, data: string | Uint8Array): Promise<void>; close(ws: Socket): void; sweep(): void; closeAccount(account: string, code: number): void; count(account: string): number; closeAll(code: number): void }`
- Uses:
  - `createSessions` in `src/session/sessions.ts`: `createSessions(deps: SessionDeps): Sessions` (M1-S1-T10)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S1-T09)

**Goal.** A session ends when its account is revoked or when its token expires. A client keeps a session open with a new token.

**Steps**
1. Change `src/session/sessions.ts`: `SessionDeps` gets `revocation`, and `Sessions` gets `closeAccount(account, code)`, which closes every open session of the account with the code.
2. In `message`, an `authenticate` frame in the state `waiting` checks `revocation.isRevoked(account)` after the token check. A revoked account closes the socket with `closeCodes.forbidden` and writes `session_rejected`.
3. An `authenticate` frame in the state `open` runs the same check first, and a revoked account closes the socket with `closeCodes.forbidden`.
4. The record of an open session keeps `exp` of its token. `sweep` closes an open session with `closeCodes.tokenInvalid` when `clock.now()` is past `exp`, and writes `session_rejected`.
5. An `authenticate` frame in the state `open` verifies the token. A valid token for the same account and the same device replaces `exp` and answers an `authenticated` frame.
6. A token that is not valid, or that names another account or another device, closes the socket with `closeCodes.tokenInvalid`.
7. Change `src/app.ts`: the revocation route calls `sessions.closeAccount(account, closeCodes.forbidden)` after a successful `POST`, and the app passes the revocation list to `createSessions`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-16: a revoked account closes its open sessions` | `tests/session-token.test.ts` | Two open sessions for `a1` close with code 4403 after a `POST` request to `/v1/accounts/a1/revocation`. |
| `CON-17: a token of a revoked account closes with 4403` | same | After the revocation of `a1`, a new session with a valid token for `a1` closes with code 4403. |
| `CON-35: an open session closes when its token expires` | same | A session with a token that expires in 60 seconds closes with code 4401 after the clock advances 61 seconds and the app sweeps. |
| `CON-36: a new token keeps the session open` | same | A session with a token that expires in 60 seconds sends a new `authenticate` frame with a token of 1 hour, and it is still open after 61 seconds of the clock. |
| `CON-37: an invalid new token closes the session` | same | An open session that sends an `authenticate` frame with an expired token closes with code 4401. |

**Acceptance**

```sh
bun test tests/session-token.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/session/sessions.ts` keeps the claims of a token and not the token.
- [ ] `closeAccount` closes no session of another account.

### M1-S1-T12 Apply the limits of a session

- Size: medium
- Depends on: M1-S1-T09, M1-S1-T10
- Implements: CON-18, CON-19, CON-20, CON-21, CON-22, CON-23
- Read: docs/specs/connection/connection.md section 4.6 "Backpressure"; docs/specs/connection/connection.md section 5 "Requirements"
- Files: change `src/session/sessions.ts`; change `src/session/limits.ts`; create `tests/session-limits.test.ts`
- Gives:
  - `FrameLimiter` in `src/session/limits.ts`: `interface FrameLimiter { allow(sessionId: string): boolean }`
  - `createFrameLimiter` in `src/session/limits.ts`: `createFrameLimiter(clock: Clock, perMinute: number): FrameLimiter`
  - `sendFrame` in `src/session/sessions.ts`: `sendFrame(ws: Socket, frame: unknown, limitBytes: number): void`
- Uses:
  - `parseFrame` in `src/session/frames.ts`: `parseFrame(data: string | Uint8Array): Outcome<Frame>` (M1-S1-T10)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S1-T09)

**Goal.** The gateway closes a session that exceeds a limit of size, of rate, of count or of unsent data.

**Steps**
1. Change `src/session/limits.ts`: add `FrameLimiter` and `createFrameLimiter`. `allow` counts the frames of a session in the last minute of the clock and gives false above `perMinute`.
2. Change `src/session/sessions.ts`: the `authenticate` handler closes the socket with `closeCodes.rateLimited` when `count(account)` is already `config.maxSessionsPerAccount`.
3. `message` closes the socket with `closeCodes.tooLarge` when the frame is above 65536 bytes. The check runs before the parse.
4. `message` closes the socket with `closeCodes.badFrame` when `parseFrame` gives a failure, which covers a binary frame and a value that is not a JSON object with a `type`.
5. `message` closes the socket with `closeCodes.rateLimited` when the frame limiter of the session refuses the frame. The limiter counts the frames of both states.
6. Add `sendFrame` to `src/session/sessions.ts`. It sends the JSON text of the frame and closes the socket with `closeCodes.slow` when `ws.bufferedAmount` is above `limitBytes`. Every send of the registry goes through it.
7. Each close with `closeCodes.rateLimited` writes the audit event `rate_limited` with the account, the address and the result `denied`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-18: the eleventh session of an account closes with 4429` | `tests/session-limits.test.ts` | Ten open sessions for `a1` stay open, and the eleventh closes with code 4429. |
| `CON-19: a frame over 64 KiB closes with 4413` | same | A frame of 65537 bytes closes the session with code 4413, and a frame of 65536 bytes does not close it. |
| `CON-20: a frame that is not a JSON object closes with 4400` | same | The text `[]` closes the session with code 4400. |
| `CON-21: a binary frame closes with 4400` | same | A binary frame closes the session with code 4400. |
| `CON-22: the 121st frame in a minute closes with 4429` | same | After 120 frames in one minute, the next frame closes the session with code 4429. |
| `CON-23: more than 1 MiB of unsent data closes with 1013` | same | A socket stub with `bufferedAmount` 1048577 closes with code 1013 when `sendFrame` is called with the limit 1048576. |

**Acceptance**

```sh
bun test tests/session-limits.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] Every close of `src/session/sessions.ts` uses a key of `closeCodes`.
- [ ] The frame limiter keeps one counter for each session.

### M1-S1-T13 Send the heartbeat and close idle sessions

- Size: small
- Depends on: M1-S1-T09, M1-S1-T10, M1-S1-T12
- Implements: CON-24, CON-25, CON-26
- Read: docs/specs/connection/connection.md section 4.4 "The heartbeat"
- Files: change `src/session/sessions.ts`; create `tests/heartbeat.test.ts`
- Gives: none
- Uses:
  - `sendFrame` in `src/session/sessions.ts`: `sendFrame(ws: Socket, frame: unknown, limitBytes: number): void` (M1-S1-T12)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S1-T09)

**Goal.** The gateway proves that a session is alive with a heartbeat frame and closes a session that sends no frame.

**Steps**
1. Change `src/session/sessions.ts`: each record keeps `lastFrameAt`, the time of the last frame from the socket, and `lastBeatAt`, the time of the last heartbeat.
2. `message` sets `lastFrameAt` to `clock.now()` for every frame of the socket, in both states.
3. `sweep` sends `{"type":"heartbeat"}` with `sendFrame` to every open session whose `lastBeatAt` is 30 seconds or more old, and sets `lastBeatAt` to `clock.now()`.
4. `sweep` closes an open session with `closeCodes.idle` when `clock.now() - lastFrameAt` is 45 seconds or more.
5. The gateway does nothing with a `heartbeat_ack` frame other than count it as a frame of the session.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-24: the gateway sends a heartbeat every 30 seconds` | `tests/heartbeat.test.ts` | After the clock advances 30 seconds and the app sweeps, an open session receives `{"type":"heartbeat"}`. |
| `CON-25: a session that answers the heartbeat stays open` | same | A session that answers each `heartbeat` frame with `{"type":"heartbeat_ack"}` is still open after 60 seconds of the clock and two sweeps. |
| `CON-26: a session without frames for 45 seconds closes with 1001` | same | A session that sends no frame closes with code 1001 after the clock advances 45 seconds and the app sweeps. |

**Acceptance**

```sh
bun test tests/heartbeat.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/session/sessions.ts` uses no timer of the runtime for the heartbeat.
- [ ] The heartbeat frame has no field except `type`.

### M1-S1-T14 Stop the gateway and add the demonstration

- Size: medium
- Depends on: M1-S1-T05, M1-S1-T06, M1-S1-T10, M1-S1-T13
- Implements: CON-28, CON-29, OPS-9
- Read: docs/specs/operations/service-operations.md section 4.4 "Shutdown"; docs/specs/connection/connection.md section 5 "Requirements"
- Files: create `src/shutdown.ts`; change `src/app.ts`; change `src/main.ts`; create `scripts/demo-s1.ts`; create `tests/shutdown.test.ts`
- Gives:
  - `ShutdownDeps` in `src/shutdown.ts`: `interface ShutdownDeps { server: ServerHandle; store: Store; sessions: Sessions; inFlight: () => number; setReady(ready: boolean): void; setAccepting(accepting: boolean): void }`
  - `createShutdown` in `src/shutdown.ts`: `createShutdown(deps: ShutdownDeps): () => Promise<void>`
  - `App` in `src/app.ts`: `interface App { port: number; clock: Clock; store: Store; sessions: Sessions; sweep(): void; setReady(ready: boolean): void; beginShutdown(): void; stop(): Promise<void> }`
- Uses:
  - `main` in `src/main.ts`: `main(): Promise<void>` (M1-S1-T05)
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }` (M1-S1-T01)
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[]): Promise<Outcome<App>>` (M1-S1-T05)
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(): Promise<TestIssuer>` (M1-S1-T06)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S1-T09)
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[]): Promise<TestGateway>` (M1-S1-T10)

**Goal.** The gateway stops in an orderly way, and a script shows a session from its opening to the idle close.

**Steps**
1. Create `src/shutdown.ts` with `ShutdownDeps` and `createShutdown`. The returned function first calls `setReady(false)` and `setAccepting(false)`, and then closes every open session with `closeCodes.restart` through `sessions.closeAll`.
2. The function then waits until `inFlight()` is 0, at most 10 seconds, and it calls `server.stop()` and `store.close()`.
3. Change `src/app.ts`: the fetch handler answers status 503 with `{"error":"unavailable"}` for `/v1/connect` when the app does not accept sessions. `beginShutdown` runs the first part of the shutdown, and `stop` runs the whole function.
4. Change `src/main.ts`: `main` calls the shutdown function on the signals `SIGINT` and `SIGTERM`.
5. Create `scripts/demo-s1.ts`. The script starts a test issuer, starts the app with a temporary data directory and a manual clock, and registers the device `demo-device-1` for the account `a1` with an HTTP request and the header `Authorization: Bearer <token>`.
6. The script opens a session, prints `session opened for account a1`, advances the clock until the first heartbeat arrives, prints `heartbeat received`, sends no frame, prints `session closed with code 1001` when the session closes, and stops the app.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-28: a shutdown closes every session with 1012` | `tests/shutdown.test.ts` | An open session closes with code 1012 when `beginShutdown()` is called. |
| `CON-29: a shutdown refuses a new session` | same | After `beginShutdown()`, an upgrade request to `/v1/connect` with the headers `Upgrade: websocket` and `Connection: Upgrade` gets status 503. |
| `OPS-9: a request in flight finishes before the stop` | same | With the extra route `GET /test/slow` that answers after 200 ms, a request to that route gets status 200 when `stop()` is called 50 ms after the request starts. |

**Acceptance**

```sh
bun test tests/shutdown.test.ts
bun run scripts/demo-s1.ts
bun run check
```

Expected: `3 pass`, `0 fail`; `session closed with code 1001`; exit code 0.

**Done when**
- [ ] `src/shutdown.ts` names no route.
- [ ] `scripts/demo-s1.ts` writes no token and no secret.

## Carried

None.

## Not by test

None.

## Sprint check

```sh
bun run check
bun test tests/clock.test.ts tests/config.test.ts tests/logger.test.ts tests/store.test.ts tests/http.test.ts tests/tokens.test.ts tests/revocation.test.ts tests/device-register.test.ts tests/upgrade.test.ts tests/session-auth.test.ts tests/session-token.test.ts tests/session-limits.test.ts tests/heartbeat.test.ts tests/shutdown.test.ts
```

Expected: exit code 0; `0 fail`.

## Demonstration

A person runs the script of the sprint and watches a session from its opening to the idle close.

```sh
bun run scripts/demo-s1.ts
```

Expected: `session opened for account a1`, `heartbeat received` and `session closed with code 1001`.

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S1-T01 | none | The project setup needs no skill. |
| M1-S1-T02 | none | The configuration is a plain module with environment variables. |
| M1-S1-T03 | none | The log module is a plain module with one regular expression. |
| M1-S1-T04 | none | The store uses the built-in SQLite module of Bun. |
| M1-S1-T05 | none | The server uses the built-in HTTP module of Bun. |
| M1-S1-T06 | none | The token check uses the built-in cryptography of the runtime. |
| M1-S1-T07 | none | The credential check uses the built-in cryptography of the runtime. |
| M1-S1-T08 | none | The device registry is a plain module over the store. |
| M1-S1-T09 | none | The upgrade check is a plain function over a request. |
| M1-S1-T10 | none | The session registry is a plain module over the socket handlers. |
| M1-S1-T11 | none | The revocation and the token expiry extend the session registry. |
| M1-S1-T12 | none | The limits extend the session registry and the limit module. |
| M1-S1-T13 | none | The heartbeat extends the sweep of the session registry. |
| M1-S1-T14 | none | The shutdown and the demonstration script need no skill. |
