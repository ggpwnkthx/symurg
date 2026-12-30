# M1-S1 Foundation and authentication

Milestone: M1 gateway
Sprint: M1-S1
Depends on: none
Requirements: OPS 1-14; SEC 1-8, 10-15, 18-19, 21-26, 29-32, 36; CON 10-12, 31-34, 41-49, 54
Specifications: docs/specs/connection/connection.md, docs/specs/security/security-controls.md, docs/specs/operations/service-operations.md
Tasks: 12
New dependencies: typescript (type check), @types/bun (types of the runtime)

## Goal

The gateway starts from its environment, answers its HTTP paths and verifies the connection token of a member.
It reads the keys of the token issuer, checks the proof of possession and checks the signature of an operator.
It revokes an account and stops in an orderly way, and a script shows an accepted request and a refused request.

## Prerequisites

Bun is installed, and the repository has no source file.

```sh
bun --version
```

Expected: exit code 0

## Deliveries

- D1: A gateway starts from the environment and answers its health paths (M1-S1-T02, M1-S1-T05, M1-S1-T11, M1-S1-T12)
- D2: A request with a valid connection token and proof of possession passes the check, and each invalid token is refused (M1-S1-T06, M1-S1-T07, M1-S1-T08)
- D3: A signed operator request revokes an account, and a token of that account is refused (M1-S1-T09, M1-S1-T10)
- D4: The metrics path answers, and the demonstration script shows an accepted request and a refused request (M1-S1-T11, M1-S1-T12)

## Tasks

### M1-S1-T01 Create the project and the shared types

- Size: medium
- Depends on: none
- Implements: OPS-10
- Read: docs/specs/operations/service-operations.md section 4.5 "The clock"
- Files: create `package.json`; create `tsconfig.json`; create `src/result.ts`; create `src/clock.ts`; create `tests/env.ts`; create `tests/clock.test.ts`
- Gives:
  - `Outcome` in `src/result.ts`: `type Outcome<T> = Success<T> | Failure | Unknown`
  - `success` in `src/result.ts`: `success<T>(value: T): Success<T>`
  - `failure` in `src/result.ts`: `failure(reason: string, message: string): Failure`
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown`
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }`
  - `systemClock` in `src/clock.ts`: `systemClock(): Clock`
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }`
  - `testEnv` in `tests/env.ts`: `testEnv(overrides?: Record<string, string>): Record<string, string>`
- Uses: none

**Goal.** The project has its check command, its strict type check and the result and clock types that every module uses. A test can build a complete set of settings.

**Steps**
1. Create `package.json` with the name `gateway`, the type `module`, the scripts `check` as `tsc --noEmit && bun test` and `test` as `bun test`, and the dev dependencies `typescript` and `@types/bun`.
2. Create `tsconfig.json` with `strict`, `noUncheckedIndexedAccess`, `noEmit`, `moduleResolution` `bundler`, `target` `ESNext`, `lib` `["ESNext"]` and `types` `["bun"]`.
3. Create `src/result.ts` with `Outcome`, `success`, `failure` and `unknown`. A `Failure` has `ok` false, `reason` and `message`, and an `Unknown` has `ok` null, `cause` and `message`.
4. Create `src/clock.ts` with `Clock`, `systemClock` and `manualClock`. `systemClock` returns `Date.now()`, and `manualClock` returns a clock that moves only with `advance`.
5. Create `tests/env.ts` with `testEnv`. The function returns a complete set of settings for a test: a new temporary data directory, the port `0`, the issuer `https://issuer.test`, the audience `gateway`, the scope `gateway.connect` and an empty publish policy. An override replaces one setting.
6. Run `bun install` to write the lock file.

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

Expected: `2 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/result.ts` and `src/clock.ts` have no import.
- [ ] The script `check` runs the type check before the tests.

### M1-S1-T02 Read the configuration and the secrets

- Size: medium
- Depends on: M1-S1-T01
- Implements: OPS-1, OPS-2, OPS-3, OPS-13, SEC-1, SEC-2, SEC-3, SEC-36
- Read: docs/specs/operations/service-operations.md section 4.1 "Configuration"; docs/specs/security/security-controls.md section 4.2 "Secrets"
- Files: create `src/config.ts`; create `tests/config.test.ts`
- Gives:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default`
  - `loadConfig` in `src/config.ts`: `loadConfig(env: Record<string, string | undefined>): Outcome<Config>`
  - `readSecretFile` in `src/config.ts`: `readSecretFile(path: string): Outcome<string>`
- Uses: none

**Goal.** The gateway reads every setting from the environment and its secrets from protected files. It names every setting that is missing or not valid and stops.

**Steps**
1. Create `src/config.ts` with `Config`, `loadConfig` and `readSecretFile`. `loadConfig` reads every setting from `env`. A property of `Config` has the name of its setting in lower camel case: `OIDC_ISSUER` becomes `issuer` and `MAX_SESSIONS_PER_ACCOUNT` becomes `maxSessionsPerAccount`.
2. Read the settings of the process and of the token issuer: `DATA_DIR`, `PORT`, `TLS_CERT_FILE`, `TLS_KEY_FILE`, `TRUSTED_PROXIES`, `ORIGIN_ALLOWLIST`, `OIDC_ISSUER`, `OIDC_AUDIENCE`, `OIDC_SCOPE`, `OIDC_ALGORITHMS`, `TOKEN_MAX_LIFETIME_SECONDS`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET_FILE`, `OIDC_REDIRECT_URI`, `PROVIDER_CA_FILE` and `MLS_CIPHER_SUITE`.
3. Read the settings of the policy, the keys and the providers: `PUBLISH_POLICY`, `OPERATOR_KEYS`, `DATA_KEY_FILE`, `DATA_KEY`, `APNS_KEY_ID`, `APNS_TEAM_ID`, `APNS_KEY_FILE`, `APNS_BUNDLE_ID`, `APNS_HOST`, `FCM_PROJECT_ID`, `FCM_CLIENT_EMAIL`, `FCM_PRIVATE_KEY_FILE`, `FCM_TOKEN_URL`, `VAPID_SUBJECT`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY_FILE`, `WEBPUSH_ENDPOINT_ALLOWLIST`.
4. The limits of sessions and requests and their defaults are `SESSIONS_PER_MINUTE_PER_ADDRESS` 30, `MAX_WAITING_SESSIONS` 1000, `MAX_SESSIONS_PER_ACCOUNT` 10, `FRAMES_PER_MINUTE` 120, `MAX_FRAME_BYTES` 65536, `MAX_UNSENT_BYTES` 1048576 and `MAX_BODY_BYTES` 131072.
5. The group and message limits and their defaults are `MESSAGES_PER_MINUTE_PER_SENDER` 120, `MESSAGES_PER_MINUTE_PER_ACCOUNT` 600, `KEY_PACKAGES_PER_MEMBER` 5, `KEY_PACKAGE_REQUESTS_PER_MINUTE` 60, `GROUPS_PER_MINUTE` 10, `COMMITS_PER_MINUTE_PER_GROUP` 10, `MAX_GROUP_MEMBERS` 32, `MAX_APPLICATION_MESSAGE_CHARS` 49152 base64url characters, `MAX_DISPLAY_TEXT_CHARS` 128 and `EVENTS_IN_FLIGHT` 32.
6. The times, the push payload limit and their defaults are `AUTH_TIMEOUT_SECONDS` 5, `HEARTBEAT_SECONDS` 30, `IDLE_SECONDS` 45, `RECEIPT_TIMEOUT_SECONDS` 30, `TOPIC_TTL_SECONDS` 86400, `MAX_TOPIC_TTL_SECONDS` 604800, `IDEMPOTENCY_TTL_SECONDS` 3600, `DEVICE_IDLE_DAYS` 30, `KEY_PACKAGE_LIFETIME_DAYS` 30, `PUSH_RETRY_SECONDS` `1,2,4,8,16`, `PUSH_TIMEOUT_SECONDS` 10, `SIGNIN_TIMEOUT_SECONDS` 10 and `MAX_PUSH_PAYLOAD_BYTES` 3993.
7. `readSecretFile` gives the content, `failure("unreadable", "The secret file " + path + " cannot be read.")` or `failure("mode", "The secret file " + path + " must have mode 0600.")`. A failure of a secret file is the result of `loadConfig`. A setting whose name ends with `_FILE` names a secret file.
8. `PUBLISH_POLICY` is a JSON list of rules with the keys `service`, `account` and `topics`, and `OPERATOR_KEYS` is a JSON object that maps a key identifier to a base64url Ed25519 public key of 32 bytes. `loadConfig` gives one failure that names each setting that is missing or not valid: `failure("invalid", "Missing or invalid settings: DATA_DIR, ORIGIN_ALLOWLIST.")`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-1: a setting comes from the environment` | `tests/config.test.ts` | With `ORIGIN_ALLOWLIST=https://app.example`, the result of `loadConfig` has the list `["https://app.example"]`. |
| `OPS-2: a missing setting is named` | same | Without `DATA_DIR`, the result is a failure with the reason `invalid` and the message `Missing or invalid settings: DATA_DIR.` |
| `OPS-2 OPS-3: every setting that is missing or not valid is named` | same | Without `DATA_DIR` and with `ORIGIN_ALLOWLIST=not a url`, the result is a failure with the reason `invalid` and the message `Missing or invalid settings: DATA_DIR, ORIGIN_ALLOWLIST.` |
| `SEC-1: a secret comes from a file` | same | With `DATA_KEY_FILE` set to a file of mode `0600` that holds 32 bytes, the config has a data key of 32 bytes. |
| `SEC-2: a secret file with another mode stops the start` | same | With `DATA_KEY_FILE` set to a file of mode `0644`, the result is a failure with the reason `mode` and a message that starts with `The secret file ` and ends with ` must have mode 0600.` |
| `SEC-3: an invalid publish policy stops the start` | same | With `PUBLISH_POLICY={`, the result is a failure with the reason `invalid` and the message `Missing or invalid settings: PUBLISH_POLICY.` |
| `OPS-13: an invalid operator key stops the start` | same | With `OPERATOR_KEYS={"op1":"not-a-key"}`, the result is a failure with the reason `invalid` and the message `Missing or invalid settings: OPERATOR_KEYS.` |
| `SEC-36: the configuration holds no private key of an operator` | same | With `OPERATOR_KEYS={"op1":"<public key>"}`, the value of `operatorKeys.op1` is the public key and the JSON of the config does not contain the private key of the test operator. |

**Acceptance**

```sh
bun test tests/config.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `loadConfig` reads no file except through `readSecretFile`.
- [ ] No default value is a secret.
- [ ] `MAX_APPLICATION_MESSAGE_CHARS` counts the characters of the base64url text of an application message, so 49152 characters are 36864 bytes.

### M1-S1-T03 Write the log lines and the audit events

- Size: medium
- Depends on: M1-S1-T01
- Implements: SEC-4, SEC-5, SEC-6, SEC-7, SEC-8, SEC-10, SEC-11, SEC-23
- Read: docs/specs/security/security-controls.md section 4.3 "Logs and audit events"
- Files: create `src/log/logger.ts`; create `tests/logger.test.ts`
- Gives:
  - `Logger` in `src/log/logger.ts`: `interface Logger { info(event: string, fields?: Record<string, unknown>): void; warn(event: string, fields?: Record<string, unknown>): void; error(event: string, fields?: Record<string, unknown>): void; lines(): string[] }`
  - `createLogger` in `src/log/logger.ts`: `createLogger(write: (line: string) => void): Logger`
  - `AuditEvent` in `src/log/logger.ts`: `type AuditEvent = "session_opened" | "session_rejected" | "account_revoked" | "device_registered" | "device_key_changed" | "topic_settings_changed" | "device_removed" | "publish_rejected" | "rate_limited" | "grant_changed" | "group_created" | "member_added" | "member_removed"`
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void`
  - `createAudit` in `src/log/logger.ts`: `createAudit(logger: Logger): Audit`
- Uses: none

**Goal.** Every log line is one JSON object, and a secret, a device token or the content of a message cannot reach a line. An audit event has the five fields of the specification and nothing else.

**Steps**
1. Create `src/log/logger.ts` with `Logger`, `createLogger`, `AuditEvent`, `Audit` and `createAudit`. `createLogger` writes one line for each call, and the line is `JSON.stringify` of an object with the keys `time`, `level`, `event` and the fields of the event.
2. The logger removes a field whose name is `authorization`, `headers`, `token`, `proof`, `device_token`, `subscription`, `message`, `application_message`, `display_text` or `text`. It removes a string value that has three base64url parts separated by points, because a connection token and a proof of possession have that form.
3. `AuditEvent` is the union of the thirteen event names of table 1 of the security specification. `createAudit` returns a function that writes one line with the keys `time`, `level`, `event`, `account`, `address` and `result`, and the level is `info`.
4. The audit line goes through the same removal of fields, and the function of `createAudit` takes no field besides the event, the account, the address and the result.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-4: a log line is one JSON object` | `tests/logger.test.ts` | A logger that writes to an array gets one line for `info("session_opened", { account: "a1" })`, and the parsed line has the keys `time`, `level` and `event` with the event `session_opened`. |
| `SEC-5: a token and a proof are not in the log` | same | With the fields `token: "token-marker-1"` and `proof: "proof-marker-1"`, the line contains neither `token-marker-1` nor `proof-marker-1`. |
| `SEC-5: a value in the form of a token is removed` | same | With the field `note` set to a string of three base64url parts separated by points, the line has no key `note`. |
| `SEC-6: a device token and a subscription are not in the log` | same | With `device_token: "token-marker-2"` and `subscription: { endpoint: "https://endpoint-marker-1.example/push" }`, the line contains neither `token-marker-2` nor `endpoint-marker-1`. |
| `SEC-7 SEC-23: the content and the display text are not in the log` | same | With `message: "message-marker-2"` and `display_text: "display-marker-2"`, the line contains neither `message-marker-2` nor `display-marker-2`. |
| `SEC-8: an authorization header is not in the log` | same | With `authorization: "Bearer token-marker-3"` and `headers: { authorization: "Bearer token-marker-3" }`, the parsed line has no key `authorization` and no key `headers`. |
| `SEC-10: an audit event has its five fields` | same | The audit function called with `session_opened`, `a1`, `203.0.113.7` and `ok` writes a line whose parsed object has the keys `time`, `event`, `account`, `address` and `result` with the values `a1`, `203.0.113.7` and `ok`. |
| `SEC-11: an audit event has no secret` | same | The audit line of `session_opened` for the account `a1` has exactly the keys `time`, `level`, `event`, `account`, `address` and `result`, and it does not contain `token-marker-3`. |

**Acceptance**

```sh
bun test tests/logger.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/log/logger.ts` writes no line itself and reads no setting.
- [ ] The logger keeps a field that it does not remove, so a test can see an account in a line.

### M1-S1-T04 Keep the records in the data directory

- Size: small
- Depends on: M1-S1-T01
- Implements: OPS-14
- Read: docs/specs/operations/service-operations.md section 4.6 "The data directory"
- Files: create `src/store/store.ts`; create `tests/store.test.ts`
- Gives:
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }`
  - `createStore` in `src/store/store.ts`: `createStore(dir: string): Store`
- Uses: none

**Goal.** The gateway keeps its records in JSON files of the data directory. A new process on the same directory finds the records of the earlier one.

**Steps**
1. Create `src/store/store.ts` with `Store` and `createStore`. A collection is one file `DATA_DIR/<collection>.json` that holds an object of records by key.
2. `put` writes the record and the file, `get` gives the record or `undefined`, `list` gives the records in the order of their keys, and `delete` removes a record. `close` writes the pending changes.
3. `createStore` creates the directory if it is absent, and a new store on the same directory reads the records that an earlier store wrote. Each file has the mode `0600`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-14: a group record survives a restart` | `tests/store.test.ts` | A store writes the record `g1` in the collection `groups` with the members `["a1/d1"]`, the epoch `3` and the pending events `["g1:7"]`, and a new store on the same directory reads the same record. |
| `OPS-14: a removed record is gone after a restart` | same | After the call `delete("groups", "g1")`, a new store on the same directory gives `undefined` for `g1` and an empty list. |

**Acceptance**

```sh
bun test tests/store.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/store/store.ts` imports no other module of the gateway.
- [ ] The store has no collection for a connection token or a sign-in session.

### M1-S1-T05 Build the HTTP router and its answers

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T03
- Implements: SEC-12, SEC-18, SEC-19, SEC-21, SEC-22, SEC-30, SEC-31, SEC-32
- Read: docs/specs/security/security-controls.md section 4.1 "Secure by default"; docs/specs/security/security-controls.md section 4.4 "Rate limits"
- Files: create `src/http/router.ts`; create `src/http/problem.ts`; create `tests/http.test.ts`
- Gives:
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }`
  - `Handler` in `src/http/router.ts`: `type Handler = (request: Request, context: RequestContext) => Promise<Response>`
  - `RequestContext` in `src/http/router.ts`: `interface RequestContext { params: Record<string, string>; address: string; secure: boolean }`
  - `Router` in `src/http/router.ts`: `interface Router { add(route: Route): void; handle(request: Request, context: RequestContext): Promise<Response> }`
  - `createRouter` in `src/http/router.ts`: `createRouter(config: Config, logger: Logger): Router`
  - `problem` in `src/http/problem.ts`: `problem(status: number, title: string, detail: string): Response`
- Uses:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Logger` in `src/log/logger.ts`: `interface Logger { info(event: string, fields?: Record<string, unknown>): void; warn(event: string, fields?: Record<string, unknown>): void; error(event: string, fields?: Record<string, unknown>): void; lines(): string[] }` (M1-S1-T03)

**Goal.** The gateway answers each HTTP request through one router. The router adds the security headers and the problem documents. It answers an unknown path, a wrong method and a body that is too large.

**Steps**
1. Create `src/http/router.ts` with `Route`, `Handler`, `RequestContext`, `Router` and `createRouter`. A path can hold a parameter in braces, and the handler receives its value in `context.params`.
2. Create `src/http/problem.ts` with `problem`. The body is a JSON object with the keys `type`, `title`, `status` and `detail`, the `type` is `about:blank`, and the content type is `application/problem+json`.
3. A request for a path without a route gets `problem(404, "Not Found", "The path " + url.pathname + " does not exist.")`. A request with a method that the path does not have gets status 405 and the header `Allow` with the methods of the path.
4. A request whose `Content-Length` is above `MAX_BODY_BYTES` gets `problem(413, "Payload Too Large", "The body is larger than " + config.maxBodyBytes + " bytes.")`, and the router does not read the body.
5. The router adds the header `Strict-Transport-Security: max-age=31536000` when `context.secure` is true, and `Cache-Control: no-store` when the request has an `Authorization` header or a `Cookie` header.
6. The router adds the header `Retry-After: 1` to an answer with status 429 that has no `Retry-After` header.
7. The router adds `Access-Control-Allow-Origin` only when the `Origin` header of the request is in the allowlist of the configuration, and then it adds `Vary: Origin`. A request with the method `OPTIONS` gets the methods of the path in `Access-Control-Allow-Methods`.
8. A handler that throws gives `problem(500, "Internal Server Error", "The gateway failed to answer the request.")`, and the router logs the error with the path and the address.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-21: an unknown path gets 404` | `tests/http.test.ts` | A `GET` request to `/v1/unknown` gets status 404 and the content type `application/problem+json`. |
| `SEC-22: a method that the path does not support gets 405` | same | With the route `GET /v1/ping`, a `PUT` request to `/v1/ping` gets status 405 and the header `Allow` with the value `GET`. |
| `SEC-19: a body above 128 KiB gets 413` | same | A `POST` request to `/v1/ping` with a body of 131073 bytes gets status 413. |
| `SEC-32: an error is a problem document` | same | The body of the answer with status 404 has the keys `type`, `title`, `status` and `detail`, and the `status` is 404. |
| `SEC-12: an answer with status 429 has Retry-After` | same | A handler that answers with status 429 gets the header `Retry-After` in the answer of the router. |
| `SEC-18: an origin outside the allowlist gets no CORS header` | same | With the allowlist `["https://app.example"]`, a request with the origin `https://evil.example` has no `Access-Control-Allow-Origin` header, and a request with `https://app.example` has the header `https://app.example`. |
| `SEC-30 SEC-31: a secure request gets HSTS and a token request gets no-store` | same | A request with `secure` true and the header `Authorization: Bearer x` gets `Strict-Transport-Security: max-age=31536000` and `Cache-Control: no-store`, and a request without the header gets no `Cache-Control`. |
| `SEC-21: a path parameter reaches the handler` | same | With the route `GET /v1/accounts/{account}/ping`, a request to `/v1/accounts/a1/ping` reaches the handler with the parameter `account` set to `a1`. |

**Acceptance**

```sh
bun test tests/http.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/http/router.ts` knows no path of the gateway except through a route.
- [ ] No answer of the router carries a header that a handler did not set, apart from the headers of this card.

### M1-S1-T06 Read the metadata and the keys of the token issuer

- Size: medium
- Depends on: M1-S1-T01, M1-S1-T02
- Implements: CON-33, CON-34, CON-42, CON-43, CON-44, OPS-12
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"; docs/specs/operations/service-operations.md section 4.2 "Health and readiness"
- Files: create `src/auth/issuer.ts`; create `tests/issuer.ts`; create `tests/issuer.test.ts`
- Gives:
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }`
  - `createIssuerKeys` in `src/auth/issuer.ts`: `createIssuerKeys(issuer: string, fetchFn: typeof fetch, clock: Clock): IssuerKeys`
  - `TestKey` in `tests/issuer.ts`: `interface TestKey { kid: string; privateKey: CryptoKey; publicJwk: JsonWebKey; thumbprint: string }`
  - `TestIssuer` in `tests/issuer.ts`: `interface TestIssuer { url: string; token(claims: Record<string, unknown>, key?: TestKey): Promise<string>; keys(): TestKey[]; stop(): Promise<void> }`
  - `createTestKey` in `tests/issuer.ts`: `createTestKey(): Promise<TestKey>`
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(options?: { keys?: TestKey[]; metadata?: boolean; openid?: boolean }): Promise<TestIssuer>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `unknown` in `src/result.ts`: `unknown(cause: string, message: string): Unknown` (M1-S1-T01)

**Goal.** The gateway finds the public keys of the token issuer through its metadata. It reads them again at least every hour, and it reads them immediately for an unknown key identifier.

**Steps**
1. Create `src/auth/issuer.ts` with `IssuerKeys` and `createIssuerKeys`. The client keeps the address of the issuer, the time of the last read and the keys by identifier.
2. `refresh` reads `<issuer>/.well-known/oauth-authorization-server` and takes the `jwks_uri` of the document. If that document is absent, it reads `<issuer>/.well-known/openid-configuration` and takes the `jwks_uri` of that document.
3. `refresh` then reads the keys of the `jwks_uri` and keeps them by `kid`. The result is a success, `failure("unreadable", "The metadata of the token issuer cannot be read.")` or `unknown("network", "The token issuer did not answer.")`.
4. `keys(kid)` reads the keys again if the last read is older than one hour, or if the identifier is unknown and the last read is older than one minute. It gives the keys of the identifier, or `failure("unreadable", "The metadata of the token issuer cannot be read.")`.
5. `readable()` tells whether the last read of the metadata succeeded. The client starts with no key and with `readable()` false. `sweep` calls `refresh` when the last successful read is older than one hour, or when the last read failed and the last attempt is older than one minute.
6. Create `tests/issuer.ts` with `TestKey`, `TestIssuer`, `createTestKey` and `startTestIssuer`. The issuer serves the metadata, the OpenID Connect document and the keys, and `token` signs a token with the key of the test.
7. `createTestKey` generates an Ed25519 key pair, and `thumbprint` is the RFC 7638 thumbprint of the public key. `token` puts the header type `at+jwt`, the `kid` of the key and the claims `iss`, `aud`, `sub`, `iat`, `nbf`, `exp`, `scope` and `cnf` with the `jkt` of the thumbprint of the key. Without a key it signs with the first key of the issuer and puts no `cnf` claim.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-42: the JWKS address comes from the authorization server metadata` | `tests/issuer.test.ts` | A test issuer that serves the metadata with the `jwks_uri` `/keys.json` gives the key of its identifier after `refresh()`. |
| `CON-43: the OpenID Connect document is the fallback` | same | A test issuer without the metadata document and with the OpenID Connect document gives the key of its identifier after `refresh()`. |
| `CON-44: unreadable metadata gives a failure` | same | An issuer that answers 404 for both documents gives `failure("unreadable", "The metadata of the token issuer cannot be read.")`, and `readable()` is false. |
| `CON-33 OPS-12: the keys are read again after an hour` | same | With a manual clock, the client reads `/keys.json` one time at the start. After the clock advances 3600 seconds and `sweep` runs, it reads the file one more time, and `keys` finds the rotated key of the issuer. |
| `CON-34: an unknown key identifier reads the keys again` | same | A second key added to the issuer is found by `keys` with its identifier, although the last read is one minute old. |

**Acceptance**

```sh
bun test tests/issuer.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/auth/issuer.ts` keeps no key after a failed read.
- [ ] The client reads no document of the issuer besides the two metadata documents and the keys.

### M1-S1-T07 Verify the connection token

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T06
- Implements: CON-10, CON-11, CON-12, CON-31, CON-32, CON-45
- Secondary: CON-53, CON-54
- Read: docs/specs/connection/connection.md section 4.3 "Authentication after the upgrade"; docs/specs/security/security-controls.md section 4.1 "Secure by default"
- Files: create `src/auth/tokens.ts`; create `tests/tokens.test.ts`
- Gives:
  - `TokenClaims` in `src/auth/tokens.ts`: `interface TokenClaims { subject: string; audience: string; scopes: string[]; expiresAt: number; notBefore: number; jkt: string }`
  - `verifyToken` in `src/auth/tokens.ts`: `verifyToken(token: string, config: Config, keys: IssuerKeys, clock: Clock): Promise<Outcome<TokenClaims>>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)

**Goal.** The gateway checks the type, the algorithm, the signature, the issuer, the audience, the scope and the lifetime of a connection token. It checks the validity times and the `cnf` claim, and it refuses every token without a configured issuer.

**Steps**
1. Create `src/auth/tokens.ts` with `TokenClaims` and `verifyToken`. A token that is not three base64url parts gives `failure("malformed", "The connection token is not a JSON Web Token.")`.
2. The header must have the type `at+jwt` or `application/at+jwt`, and the algorithm must be in `OIDC_ALGORITHMS`. The other results are `failure("type", "The type of the connection token is not valid.")` and `failure("algorithm", "The algorithm of the connection token is not permitted.")`.
3. The function takes the key of the `kid` from the issuer keys and verifies the signature. A wrong signature gives `failure("signature", "The signature of the connection token is not valid.")`.
4. The issuer must equal `OIDC_ISSUER` and the audience must contain `OIDC_AUDIENCE`. The other results are `failure("issuer", "The issuer of the connection token is not the configured issuer.")` and `failure("audience", "The audience of the connection token is not the configured audience.")`.
5. The scope must contain `OIDC_SCOPE`, and `exp - iat` must not exceed `TOKEN_MAX_LIFETIME_SECONDS`. The other results are `failure("scope", "The scope of the connection token does not contain the configured scope.")` and `failure("lifetime", "The lifetime of the connection token is longer than the configured maximum.")`.
6. The time `nbf` must not be in the future and `exp` must be in the future. The other results are `failure("not_yet_valid", "The connection token is not yet valid.")` and `failure("expired", "The connection token has expired.")`.
7. Without a configured issuer the result is `failure("no_issuer", "The gateway has no token issuer.")`. A token without a `cnf` claim gives `failure("unbound", "The connection token is not bound to a key.")`. A valid token gives the subject, the audience, the scopes, the times and the `jkt` of the `cnf` claim.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-10 CON-53 CON-54: a valid token gives its claims and an unbound token is refused` | `tests/tokens.test.ts` | A token of the test issuer for the account `a1` gives the subject `a1`, the audience `gateway` and the scopes `["gateway.connect"]`, and a token without a `cnf` claim gives the reason `unbound`. |
| `CON-10: a wrong issuer or audience is refused` | same | A token with the issuer `https://other.example` gives the reason `issuer`, and a token with the audience `other` gives the reason `audience`. |
| `CON-10: a changed payload is refused` | same | A token whose payload was changed after the signature gives the reason `signature`. |
| `CON-11: another algorithm is refused` | same | A token signed with the algorithm `HS256` gives the reason `algorithm`. |
| `CON-12: without an issuer every token is refused` | same | With an empty `OIDC_ISSUER`, a valid token gives the reason `no_issuer`. |
| `CON-31: a token without the configured scope is refused` | same | A token with the scope `other` gives the reason `scope`. |
| `CON-32: a token with a long lifetime is refused` | same | A token whose `exp` is 3601 seconds after its `iat` gives the reason `lifetime`. |
| `CON-45: a token with another type is refused` | same | A token whose header type is `JWT` gives the reason `type`. |

**Acceptance**

```sh
bun test tests/tokens.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `verifyToken` accepts no symmetric algorithm.
- [ ] The function reads no key itself and takes every key from the issuer keys.

### M1-S1-T08 Verify the proof of possession

- Size: medium
- Depends on: M1-S1-T05, M1-S1-T07
- Implements: CON-41, CON-46, CON-47, CON-48, CON-49, CON-54
- Read: docs/specs/connection/connection.md section 4.4 "The proof of possession"
- Files: create `src/auth/dpop.ts`; create `src/auth/request.ts`; create `tests/dpop.test.ts`
- Gives:
  - `jwkThumbprint` in `src/auth/dpop.ts`: `jwkThumbprint(jwk: JsonWebKey): Promise<string>`
  - `NonceStore` in `src/auth/dpop.ts`: `interface NonceStore { use(jti: string, seconds: number): boolean; sweep(): void }`
  - `createNonceStore` in `src/auth/dpop.ts`: `createNonceStore(clock: Clock): NonceStore`
  - `verifyProof` in `src/auth/dpop.ts`: `verifyProof(proof: string, method: string, url: string, token: string, clock: Clock, nonces: NonceStore): Promise<Outcome<JsonWebKey>>`
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore }`
  - `authenticateRequest` in `src/auth/request.ts`: `authenticateRequest(request: Request, context: RequestContext, deps: AuthDeps): Promise<Outcome<TokenClaims>>`
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `RequestContext` in `src/http/router.ts`: `interface RequestContext { params: Record<string, string>; address: string; secure: boolean }` (M1-S1-T05)
  - `TokenClaims` in `src/auth/tokens.ts`: `interface TokenClaims { subject: string; audience: string; scopes: string[]; expiresAt: number; notBefore: number; jkt: string }` (M1-S1-T07)

**Goal.** Every connection token is bound to a key and needs a fresh proof of possession for the same key and the same request. Every HTTP route can use one function for that check.

**Steps**
1. Create `src/auth/dpop.ts` with `jwkThumbprint`, `NonceStore`, `createNonceStore` and `verifyProof`. `jwkThumbprint` gives the base64url of the SHA-256 hash of the JSON object with the members `crv`, `kty` and `x` in that order.
2. `verifyProof` decodes the proof. The header must have the type `dpop+jwt` and a public key, and the signature must be valid for that key. The other results are `failure("malformed", "The proof of possession is not valid.")` and `failure("signature", "The signature of the proof of possession is not valid.")`.
3. The claims must hold: `htm` equal to the method, `htu` equal to the URL without its query, `iat` not older than 60 seconds, and `ath` equal to the base64url of the SHA-256 hash of the connection token. Otherwise the result is `failure("claim", "The claims of the proof of possession do not match the request.")`.
4. The identifier `jti` must be new: `nonces.use(jti, 60)` gives false for the second use, and the result is `failure("replay", "The proof of possession was used before.")`. `sweep` removes the identifiers that are older than 60 seconds.
5. A valid proof gives the public key of the proof. The caller compares its thumbprint with the `jkt` of the connection token.
6. Create `src/auth/request.ts` with `AuthDeps`, `authenticateRequest` and `authStatus`. The function reads the token from the header `Authorization: Bearer`, verifies it and gives `failure("absent", "The request has no connection token.")` without that header.
7. `authenticateRequest` reads the `DPoP` header and verifies the proof for the method and the URL of the request. A missing or invalid proof gives `failure("proof", "The request has no valid proof of possession.")`.
8. The thumbprint of the key of the proof must equal the `jkt` of the token, or the result is `failure("binding", "The proof of possession does not match the connection token.")`. `authStatus` gives 401 for that reason, because the request has no valid proof of possession.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `CON-46: a proof with another key is refused` | `tests/dpop.test.ts` | A proof signed with a key whose thumbprint differs from the `jkt` of the token gives the reason `binding`, and `authStatus` gives 401 for it. |
| `CON-47: a proof for another method, URL or token is refused` | same | A proof with `htm` `POST` for a `GET` request, a proof with the `htu` of another path, and a proof whose `ath` is the hash of another token, give the reason `claim`. |
| `CON-47: an old proof is refused` | same | With a manual clock, a proof whose `iat` is 61 seconds old gives the reason `claim`. |
| `CON-48: a proof that was used before is refused` | same | The same proof sent two times gives the reason `replay` for the second request. |
| `CON-41: a changed proof is refused` | same | A proof whose payload was changed after the signature gives the reason `signature`. |
| `CON-49: a request without a proof is refused` | same | A request with a valid token and without a `DPoP` header gives the reason `proof`, and `authStatus` gives 401 for it. |
| `CON-54: a token without cnf is refused` | same | A token without a `cnf` claim gives the reason `unbound`, and `authStatus` gives 401 for it. |

**Acceptance**

```sh
bun test tests/dpop.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/auth/request.ts` imports no route and no module of the session.
- [ ] The nonce store keeps an identifier for 60 seconds and no longer.

### M1-S1-T09 Verify the signature of an operator request

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T08
- Implements: SEC-24, SEC-25
- Read: docs/specs/security/security-controls.md section 4.6 "The operator credential"
- Files: create `src/auth/operator.ts`; create `tests/operator.ts`; create `tests/operator.test.ts`
- Gives:
  - `signatureBase` in `src/auth/operator.ts`: `signatureBase(components: string[], params: string, request: Request, body: Uint8Array): string`
  - `signOperatorRequest` in `src/auth/operator.ts`: `signOperatorRequest(request: Request, body: Uint8Array, keyId: string, privateKey: CryptoKey, created: number, nonce: string): Promise<Request>`
  - `verifyOperatorRequest` in `src/auth/operator.ts`: `verifyOperatorRequest(request: Request, config: Config, clock: Clock, nonces: NonceStore): Promise<Outcome<string>>`
  - `TestOperator` in `tests/operator.ts`: `interface TestOperator { keyId: string; publicKey: string; privateKey: CryptoKey; sign(request: Request, body: Uint8Array, created?: number, nonce?: string): Promise<Request> }`
  - `createTestOperator` in `tests/operator.ts`: `createTestOperator(): Promise<TestOperator>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `NonceStore` in `src/auth/dpop.ts`: `interface NonceStore { use(jti: string, seconds: number): boolean; sweep(): void }` (M1-S1-T08)

**Goal.** An operator signs each request over its method, its target, its authority and the digest of its body. The gateway accepts a signature that is fresh and new, and refuses every other one.

**Steps**
1. Create `src/auth/operator.ts` with `signatureBase`, `signOperatorRequest` and `verifyOperatorRequest`. The covered components are `@method`, `@target-uri`, `@authority` and `content-digest`, in that order.
2. The signature base has one line for each covered component: the component name in double quotes, a colon, a space and the value. The last line holds the signature parameters: the components in parentheses, then `created`, `keyid`, `alg` and `nonce`. Each line ends with a line feed.
3. `signOperatorRequest` computes the `Content-Digest` header of RFC 9530 with the algorithm `sha-256`, sets the headers `Signature-Input: sig1=(...);...` and `Signature: sig1=:<base64>:` and returns the signed request.
4. `verifyOperatorRequest` reads the key identifier from the header `Authorization: Bearer`, takes the public key from `OPERATOR_KEYS` and gives `failure("unknown_key", "The operator key is not configured.")` for an unknown identifier.
5. It rebuilds the signature base from the request and the body. The `Content-Digest` header must match the body, or the result is `failure("digest", "The digest of the body does not match the request.")`. The signature must be valid, or the result is `failure("signature", "The signature of the operator request is not valid.")`.
6. The parameter `created` must be at most 60 seconds old and not in the future, or the result is `failure("age", "The signature of the operator request is too old.")`. The nonce must be new, or the result is `failure("replay", "The nonce of the operator request was used before.")`.
7. Create `tests/operator.ts` with `TestOperator` and `createTestOperator`. The operator has the key identifier `op1`, its public key in base64url for `OPERATOR_KEYS`, and a function that signs a request.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-24: a signed request is accepted` | `tests/operator.test.ts` | A `PUT` request for the path `/v1/accounts/a1/topics/alerts` signed by the test operator gives the key identifier `op1`. |
| `SEC-24: a changed body is refused` | same | The same request with one byte of the body changed after the signature gives the reason `digest`. |
| `SEC-24: a changed method or target is refused` | same | The signature of a `POST` request sent as a `PUT` request, and the signature for another path, give the reason `signature`. |
| `SEC-24: an unknown key identifier is refused` | same | A request with the key identifier `op2` gives the reason `unknown_key`. |
| `SEC-25: a signature older than 60 seconds is refused` | same | With a manual clock, a request whose `created` is 61 seconds old gives the reason `age`. |
| `SEC-25: a nonce that was used before is refused` | same | The same signed request verified two times gives the reason `replay` for the second call. |

**Acceptance**

```sh
bun test tests/operator.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `verifyOperatorRequest` reads no private key and no setting besides `OPERATOR_KEYS`.
- [ ] The signature base has the same bytes in the signing function and in the verifying function.

### M1-S1-T10 Add the revocation of an account

- Size: medium
- Depends on: M1-S1-T04, M1-S1-T05, M1-S1-T08, M1-S1-T09
- Implements: SEC-13, SEC-14, SEC-15, SEC-26
- Read: docs/specs/security/security-controls.md section 4.5 "Revocation of an account"
- Files: create `src/auth/revocation.ts`; change `src/auth/request.ts`; create `tests/revocation.test.ts`
- Gives:
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }`
  - `createRevocations` in `src/auth/revocation.ts`: `createRevocations(store: Store): Revocations`
  - `revocationRoutes` in `src/auth/revocation.ts`: `revocationRoutes(revocations: Revocations, verifyOperator: (request: Request) => Promise<Outcome<string>>): Route[]`
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }`
- Uses:
  - `authenticateRequest` in `src/auth/request.ts`: `authenticateRequest(request: Request, context: RequestContext, deps: AuthDeps): Promise<Outcome<TokenClaims>>` (M1-S1-T08)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `NonceStore` in `src/auth/dpop.ts`: `interface NonceStore { use(jti: string, seconds: number): boolean; sweep(): void }` (M1-S1-T08)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** An operator revokes an account with a signed request, and the revocation stays in the data directory until an operator removes it. A connection token of a revoked account is refused.

**Steps**
1. Create `src/auth/revocation.ts` with `Revocations`, `createRevocations` and `revocationRoutes`. The records are in the collection `revocations` of the store, so a restart keeps them.
2. `revocationRoutes` gives the routes `POST /v1/accounts/{account}/revocation` and `DELETE /v1/accounts/{account}/revocation`. Each route verifies the operator request first, and an invalid signature gives status 401.
3. The `POST` route calls `revocations.revoke(account)`, writes the audit event `account_revoked` and answers status 204. The `DELETE` route calls `revocations.remove(account)` and answers status 204.
4. Change `src/auth/request.ts`: `AuthDeps` gets the field `revocations`, and `authenticateRequest` gives `failure("revoked", "The account of the connection token is revoked.")` when the subject of the token is revoked. `authStatus` gives 403 for the reason `revoked` and 401 for every other reason.
5. The test builds a router with the revocation routes and the route `GET /test/whoami`, which answers the subject of the connection token with status 200, or the status of `authStatus` for a failure.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `SEC-13: a revocation is accepted only with POST or DELETE` | `tests/revocation.test.ts` | A `GET` request to `/v1/accounts/a1/revocation` gets status 405. |
| `SEC-14: a revocation without a valid operator credential gets 401` | same | A `POST` request without an `Authorization` header gets status 401, and a `POST` request with a changed body gets status 401. |
| `SEC-15: a revocation stays until an operator removes it` | same | After a signed `POST`, a new `Revocations` on the same store gives true for `a1`; after a signed `DELETE`, it gives false. |
| `SEC-26: a token of a revoked account is refused` | same | After the revocation of `a1`, a request to `/test/whoami` with a valid token of `a1` gets status 403, and a request with a valid token of `a2` gets status 200. |

**Acceptance**

```sh
bun test tests/revocation.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The routes of the revocation do not accept a connection token in place of the operator credential.
- [ ] `authenticateRequest` checks the revocation after the signature of the token, so an invalid token is still a 401.

**Out of scope.** The registration of a device, the key packages and the grants, which use the same check of the request. The cards of the sprints M1-S2, M1-S3 and M1-S4 have them.

### M1-S1-T11 Add the health, readiness and metrics paths

- Size: medium
- Depends on: M1-S1-T05, M1-S1-T06
- Implements: OPS-4, OPS-5, OPS-6, OPS-7, OPS-8, OPS-11
- Read: docs/specs/operations/service-operations.md section 4.2 "Health and readiness"; docs/specs/operations/service-operations.md section 4.3 "Metrics"
- Files: create `src/ops/metrics.ts`; create `src/ops/health.ts`; create `tests/ops.test.ts`
- Gives:
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }`
  - `createMetrics` in `src/ops/metrics.ts`: `createMetrics(): Metrics`
  - `Health` in `src/ops/health.ts`: `interface Health { setState(state: "starting" | "ready" | "stopping"): void; state(): string; routes(issuerKeys: IssuerKeys): Route[] }`
  - `createHealth` in `src/ops/health.ts`: `createHealth(): Health`
- Uses:
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)

**Goal.** The gateway tells that it is alive, that it is ready for sessions and requests, and how it works. A metric carries no account identifier, no device identifier and no address.

**Steps**
1. Create `src/ops/metrics.ts` with `Metrics` and `createMetrics`. The registry knows the twelve metrics of table 1 of the operations specification with their type and their label names: `platform` for the three push metrics and `kind` for `groups_active`.
2. `add` increases a counter and `set` sets a gauge. A name or a label that the registry does not know throws an error, so a wrong name fails a test.
3. `text` gives the Prometheus text format: one line `# TYPE <name> <type>` for each metric and one line `<name>{<labels>} <value>` for each series. A metric without a series has the value 0 for each label set that the registry knows.
4. Create `src/ops/health.ts` with `Health` and `createHealth`. The routes are `GET /healthz` with status 200 and the body `{"status":"ok"}`, and `GET /readyz`.
5. The route of `/readyz` calls `issuerKeys.sweep()` and then reads `readable()`. It answers status 200 and the body `{"status":"ready"}` when the state is `ready` and the metadata is readable, and status 503 with the body `{"status":"starting"}`, `{"status":"stopping"}` or `{"status":"issuer_unavailable"}` in the other cases.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-4: the health path answers 200` | `tests/ops.test.ts` | A `GET` request to `/healthz` gets status 200 in the state `starting`. |
| `OPS-5: the readiness path answers 200 when the gateway is ready` | same | With the state `ready` and a test issuer, a `GET` request to `/readyz` gets status 200 and the body `{"status":"ready"}`. |
| `OPS-6: the readiness path answers 503 during the start and the shutdown` | same | With the state `starting` and with the state `stopping`, a `GET` request to `/readyz` gets status 503. |
| `OPS-11: the readiness path answers 503 without the metadata of the issuer` | same | With the state `ready` and an issuer that answers 404 for its metadata, a `GET` request to `/readyz` gets status 503 and the body `{"status":"issuer_unavailable"}`. |
| `OPS-7: the metrics path gives the table in the text format` | same | After `set("sessions_open", {}, 2)` and `add("messages_published_total")`, the answer of `GET /metrics` contains `# TYPE sessions_open gauge`, `sessions_open 2` and `messages_published_total 1`. |
| `OPS-8: a metric has no identifier` | same | The answer of `GET /metrics` does not contain `a1`, `device-1` or `203.0.113.7`, and `add("push_sent_total", { platform: "apns" })` gives the line `push_sent_total{platform="apns"} 1`. |

**Acceptance**

```sh
bun test tests/ops.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/ops/metrics.ts` imports no other module of the gateway.
- [ ] The answer of `/metrics` has the content type `text/plain; version=0.0.4`.

### M1-S1-T12 Start the gateway and stop it cleanly

- Size: medium
- Depends on: M1-S1-T04, M1-S1-T05, M1-S1-T10, M1-S1-T11
- Implements: OPS-9
- Secondary: OPS-4
- Read: docs/specs/operations/service-operations.md section 4.4 "Shutdown"
- Files: create `src/server.ts`; create `src/shutdown.ts`; create `src/main.ts`; create `scripts/demo-s1.ts`; create `tests/server.test.ts`
- Gives:
  - `Gateway` in `src/server.ts`: `interface Gateway { url: string; port: number; clock: Clock; store: Store; router: Router; metrics: Metrics; health: Health; revocations: Revocations; auth: AuthDeps; stop(): Promise<void> }`
  - `GatewayOptions` in `src/server.ts`: `interface GatewayOptions { clock?: Clock; routes?: Route[]; fetchFn?: typeof fetch }`
  - `startGateway` in `src/server.ts`: `startGateway(env: Record<string, string | undefined>, options?: GatewayOptions): Promise<Outcome<Gateway>>`
  - `ShutdownDeps` in `src/shutdown.ts`: `interface ShutdownDeps { health: Health; inFlight: () => number; stopServer: () => Promise<void>; closeStore: () => Promise<void>; wait?: (ms: number) => Promise<void> }`
  - `createShutdown` in `src/shutdown.ts`: `createShutdown(deps: ShutdownDeps): () => Promise<void>`
  - `main` in `src/main.ts`: `main(): Promise<void>`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Health` in `src/ops/health.ts`: `interface Health { setState(state: "starting" | "ready" | "stopping"): void; state(): string; routes(issuerKeys: IssuerKeys): Route[] }` (M1-S1-T11)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Router` in `src/http/router.ts`: `interface Router { add(route: Route): void; handle(request: Request, context: RequestContext): Promise<Response> }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** One function starts the whole gateway from its environment, and the gateway finishes the requests that are in flight before it stops. A script shows an accepted request and a refused request.

**Steps**
1. Create `src/server.ts` with `Gateway`, `GatewayOptions` and `startGateway`. It loads the configuration, creates the logger, the store, the metrics, the health, the issuer keys, the nonce store, the revocations and the router, and adds the routes of the health, of the revocation and of the options.
2. The listener uses TLS when `TLS_CERT_FILE` and `TLS_KEY_FILE` are set, and then its lowest version is TLS 1.3. Without those settings it listens without TLS.
3. The fetch handler counts the requests in flight, takes `context.address` from the address of the socket, takes `context.secure` from the connection or from `X-Forwarded-Proto` of a trusted proxy, and calls the router.
4. A configuration that is not valid gives the failure of the configuration. The health state is `starting` until the metadata of the token issuer is read, and then `ready`.
5. Create `src/shutdown.ts` with `ShutdownDeps` and `createShutdown`. The returned function sets the state `stopping`, waits until no request is in flight or 10 seconds pass, stops the listener and closes the store.
6. Create `src/main.ts` with `main`. It calls `startGateway(process.env)`, prints the message of a failure and stops, and calls the shutdown function on the signals `SIGINT` and `SIGTERM`.
7. Create `scripts/demo-s1.ts`. The script starts a test issuer and the gateway with the extra route `GET /whoami`, which answers the subject of the connection token or the status of the check.
8. The script sends a request with a valid token of the account `a1` and prints `request accepted for account a1`, revokes `a1` with a signed operator request, sends the same request again and prints `request refused for account a1`, stops the gateway and prints `gateway stopped`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `OPS-9: a request in flight finishes before the stop` | `tests/server.test.ts` | With the extra route `GET /test/slow` that answers after 200 ms, a request to that route gets status 200 when `stop()` is called 50 ms after the request starts. |
| `OPS-9: a missing setting stops the start` | same | Without `DATA_DIR`, `startGateway` gives a failure with the message `Missing or invalid settings: DATA_DIR.` |
| `OPS-4: a started gateway answers its health paths` | same | A started gateway with a test issuer answers `GET /healthz` and `GET /readyz` with status 200. |

**Acceptance**

```sh
bun test tests/server.test.ts
bun run scripts/demo-s1.ts
bun run check
```

Expected: `3 pass`, `0 fail`; `request accepted for account a1`; exit code 0

**Done when**
- [ ] `src/server.ts` is the only module that knows every other module.
- [ ] `scripts/demo-s1.ts` writes no token and no secret.

## Carried

None.

## Not by test

| Requirement | How it is verified |
| --- | --- |
| SEC-29 | A person starts the gateway with `TLS_CERT_FILE` and `TLS_KEY_FILE` and connects with `openssl s_client -tls1_2`. The handshake fails. |

## Sprint check

```sh
bun run check
bun test tests/clock.test.ts tests/config.test.ts tests/logger.test.ts tests/store.test.ts tests/http.test.ts tests/issuer.test.ts tests/tokens.test.ts tests/dpop.test.ts tests/operator.test.ts tests/revocation.test.ts tests/ops.test.ts tests/server.test.ts
```

Expected: exit code 0; `0 fail`

## Demonstration

A person runs the script of the sprint and watches a request that is accepted and a request that is refused.

```sh
bun run scripts/demo-s1.ts
```

Expected: `request accepted for account a1`, `request refused for account a1` and `gateway stopped`

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S1-T01 | none | The project setup needs no skill. |
| M1-S1-T02 | none | The configuration is a plain module over the environment. |
| M1-S1-T03 | none | The log module is a plain module with a list of removed fields. |
| M1-S1-T04 | none | The store writes JSON files with the built-in file module of the runtime. |
| M1-S1-T05 | none | The router uses the built-in HTTP objects of the runtime. |
| M1-S1-T06 | none | The metadata and the keys use the built-in fetch and cryptography of the runtime. |
| M1-S1-T07 | none | The token check uses the built-in cryptography of the runtime. |
| M1-S1-T08 | none | The proof of possession uses the built-in cryptography of the runtime. |
| M1-S1-T09 | none | The signature base of RFC 9421 is a plain function over the request. |
| M1-S1-T10 | none | The revocation is a plain module over the store and the router. |
| M1-S1-T11 | none | The health paths and the metrics are plain text answers. |
| M1-S1-T12 | none | The start, the stop and the demonstration script need no skill. |
