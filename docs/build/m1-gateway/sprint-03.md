# M1-S3 Key packages and groups

Milestone: M1 gateway
Sprint: M1-S3
Depends on: M1-S2
Requirements: ENC 2-6, 26-65, 67-73, 78-85, 89-90
Specifications: docs/specs/encryption/end-to-end-encryption.md
Tasks: 11
New dependencies: ts-mls (MLS messages), @hpke/core (peer dependency of ts-mls), @noble/curves (peer dependency of ts-mls), @noble/hashes (peer dependency of ts-mls), @noble/ciphers (peer dependency of ts-mls)

## Goal

A member publishes key packages, and the gateway checks each one, keeps a pool and serves the directory.
A member creates a group, and a commit adds a member, removes a member or changes a key.
The events of a group reach every member in their order, and a script shows a group from its creation to its replacement.

## Prerequisites

The sprint M1-S2 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0

## Deliveries

- D1: A member publishes key packages, and the gateway checks each one and keeps a pool (M1-S3-T01, M1-S3-T02)
- D2: The key package directory answers for the devices of an account and for a service (M1-S3-T03)
- D3: A member creates a group, and a commit adds and removes members (M1-S3-T04, M1-S3-T05, M1-S3-T06, M1-S3-T07, M1-S3-T08)
- D4: The events of a group reach each member in their order, and a barrier waits for the receipts (M1-S3-T09)
- D5: The gateway tells the members the pending changes, and a broken group is replaced (M1-S3-T10, M1-S3-T11)

## Tasks

### M1-S3-T01 Check a key package

- Size: medium
- Depends on: none
- Implements: ENC-27, ENC-28, ENC-29, ENC-30, ENC-31, ENC-32, ENC-33
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.3 "Key packages and credentials"
- Files: create `src/mls/codec.ts`; create `src/mls/key-packages.ts`; create `tests/mls-client.ts`; create `tests/key-packages.test.ts`
- Gives:
  - `decodeKeyPackage` in `src/mls/codec.ts`: `decodeKeyPackage(bytes: Uint8Array): Outcome<KeyPackage>`
  - `keyPackageRef` in `src/mls/codec.ts`: `keyPackageRef(pkg: KeyPackage): Promise<string>`
  - `verifyKeyPackageSignature` in `src/mls/codec.ts`: `verifyKeyPackageSignature(pkg: KeyPackage): Promise<boolean>`
  - `leafThumbprint` in `src/mls/codec.ts`: `leafThumbprint(pkg: KeyPackage): Promise<string>`
  - `credentialToken` in `src/mls/codec.ts`: `credentialToken(pkg: KeyPackage): string | null`
  - `decodeMessage` in `src/mls/codec.ts`: `decodeMessage(bytes: Uint8Array): Outcome<MlsMessage>`
  - `CheckedKeyPackage` in `src/mls/key-packages.ts`: `interface CheckedKeyPackage { ref: string; signatureKey: string; notAfter: number; token: string }`
  - `checkKeyPackage` in `src/mls/key-packages.ts`: `checkKeyPackage(bytes: Uint8Array, member: MemberRef, claims: TokenClaims, token: string, config: Config, clock: Clock, ownerOf: (signatureKey: string) => Promise<MemberRef | null>): Promise<Outcome<CheckedKeyPackage>>`
  - `TestMember` in `tests/mls-client.ts`: `interface TestMember { key: TestKey; keyPackage(token: string, days?: number): Promise<Uint8Array> }`
  - `createTestMember` in `tests/mls-client.ts`: `createTestMember(): Promise<TestMember>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `TestKey` in `tests/issuer.ts`: `interface TestKey { kid: string; privateKey: CryptoKey; publicJwk: JsonWebKey; thumbprint: string }` (M1-S1-T06)
  - `TokenClaims` in `src/auth/tokens.ts`: `interface TokenClaims { subject: string; audience: string; scopes: string[]; expiresAt: number; notBefore: number; jkt: string }` (M1-S1-T07)

**Goal.** The gateway decodes a key package, verifies its signature and checks that its leaf belongs to the member that presents it. A key package that fails a check is refused with its reason.

**Steps**
1. Create `src/mls/codec.ts` with `decodeKeyPackage`, `keyPackageRef`, `verifyKeyPackageSignature`, `leafThumbprint`, `credentialToken` and `decodeMessage`. The decoders are `keyPackageDecoder` and `mlsMessageDecoder` of `ts-mls`. A decode error gives `failure("decode", "The key package cannot be decoded.")` or `failure("decode", "The message cannot be decoded.")`.
2. `keyPackageRef` gives the base64url of the reference that `makeKeyPackageRef` computes with the hash of the cipher suite. `leafThumbprint` gives the RFC 7638 thumbprint of the Ed25519 public key of the leaf, and `credentialToken` gives the token of a basic credential or null.
3. `verifyKeyPackageSignature` encodes the fields of the key package without its signature with `keyPackageEncoder`, and verifies the signature over the label `MLS 1.0 KeyPackageTBS` and those bytes with the signature key of the leaf.
4. Create `src/mls/key-packages.ts` with `CheckedKeyPackage` and `checkKeyPackage`. The function decodes the key package and verifies its signature: `failure("signature", "The signature of the key package is not valid.")`.
5. The protocol version must be `mls10`, the cipher suite must be `MLS_CIPHER_SUITE`, the lifetime must end at most `KEY_PACKAGE_LIFETIME_DAYS` days after its start and must not have ended. The failures are `failure("suite", "The protocol version or the cipher suite of the key package is not the configured one.")` and `failure("lifetime", "The lifetime of the key package is not valid.")`.
6. The credential must be the connection token of the request, and the `cnf.jkt` claim of that token must be the thumbprint of the signature key of the leaf. The failures are `failure("credential", "The credential of the key package is not the connection token of the request.")` and `failure("binding", "The connection token is not bound to the signature key of the leaf.")`.
7. The signature key must not be registered to another member, and the init key must differ from the encryption key of the leaf. The failures are `failure("key", "The signature key is already registered to another member.")` and `failure("init_key", "The init key of the key package equals the encryption key of its leaf.")`.
8. Create `tests/mls-client.ts` with `TestMember` and `createTestMember`. The client uses `ts-mls` with the cipher suite 1 and puts the connection token into the basic credential of the leaf.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-27: a valid key package gives its reference and its key` | `tests/key-packages.test.ts` | A valid key package gives a reference of 32 bytes in base64url and the thumbprint of the signature key of its leaf. |
| `ENC-27: a key package with a changed signature is refused` | same | A key package whose last byte of the signature was changed gives the reason `signature`. |
| `ENC-28: another cipher suite is refused` | same | A key package built with the cipher suite 2 gives the reason `suite`. |
| `ENC-29: a lifetime above the configured maximum is refused` | same | With the default `KEY_PACKAGE_LIFETIME_DAYS` of 30, a key package whose lifetime ends 31 days after its start gives the reason `lifetime`, and a key package whose lifetime ends 30 days after its start gives a success. |
| `ENC-30: a credential that is not the token of the request is refused` | same | A key package whose credential is another token gives the reason `credential`. |
| `ENC-31: a token without the thumbprint of the leaf key is refused` | same | A key package of a member whose token is bound to another key gives the reason `binding`, and a token without a `cnf` claim gives the reason `binding`. |
| `ENC-32: a signature key of another member is refused` | same | A key package whose signature key is registered to another member gives the reason `key`. |
| `ENC-33: an init key that equals the encryption key is refused` | same | A key package whose init key equals the encryption key of its leaf gives the reason `init_key`. |

**Acceptance**

```sh
bun test tests/key-packages.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/mls/codec.ts` is the only module that imports the MLS package.
- [ ] The gateway keeps no private key and no init key of a key package.

### M1-S3-T02 Keep the pool of key packages

- Size: medium
- Depends on: M1-S3-T01
- Implements: ENC-26, ENC-34, ENC-35, ENC-36, ENC-37, ENC-39
- Secondary: ENC-32, SEC-26
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.3 "Key packages and credentials"; docs/specs/encryption/end-to-end-encryption.md section 4.4 "Commits"
- Files: change `src/mls/key-packages.ts`; create `src/mls/routes.ts`; change `src/devices/routes.ts`; change `src/server.ts`; create `tests/key-package-pool.test.ts`
- Gives:
  - `StoredKeyPackage` in `src/mls/key-packages.ts`: `interface StoredKeyPackage { ref: string; member: MemberRef; bytes: string; signatureKey: string; state: "available" | "taken" | "used"; takenBy: MemberRef | null; groupId: string | null; notAfter: number }`
  - `KeyPackagePool` in `src/mls/key-packages.ts`: `interface KeyPackagePool { add(member: MemberRef, checked: CheckedKeyPackage, bytes: Uint8Array): Promise<Outcome<void>>; sweep(): Promise<void>; ownerOf(signatureKey: string): Promise<MemberRef | null> }`
  - `KeyPackageDirectory` in `src/mls/key-packages.ts`: `interface KeyPackageDirectory { take(owner: MemberRef, requester: MemberRef, count: number): Promise<Uint8Array[]>; markUsed(ref: string, groupId: string, committer: MemberRef): Promise<boolean>; get(ref: string): Promise<StoredKeyPackage | undefined> }`
  - `KeyPackages` in `src/mls/key-packages.ts`: `interface KeyPackages extends KeyPackagePool, KeyPackageDirectory { available(member: MemberRef): Promise<StoredKeyPackage[]> }`
  - `createKeyPackages` in `src/mls/key-packages.ts`: `createKeyPackages(store: Store, config: Config, clock: Clock, metrics: Metrics): KeyPackages`
  - `keyPackageStatus` in `src/mls/key-packages.ts`: `keyPackageStatus(reason: string): number`
  - `keyPackageRoutes` in `src/mls/routes.ts`: `keyPackageRoutes(keyPackages: KeyPackages, deps: AuthDeps, config: Config, clock: Clock): Route[]`
  - `deviceRoutes` in `src/devices/routes.ts`: `deviceRoutes(devices: Devices, deps: AuthDeps, keyPackages: KeyPackages, onRemoved: (member: MemberRef) => Promise<void>): Route[]`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `CheckedKeyPackage` in `src/mls/key-packages.ts`: `interface CheckedKeyPackage { ref: string; signatureKey: string; notAfter: number; token: string }` (M1-S3-T01)
  - `checkKeyPackage` in `src/mls/key-packages.ts`: `checkKeyPackage(bytes: Uint8Array, member: MemberRef, claims: TokenClaims, token: string, config: Config, clock: Clock, ownerOf: (signatureKey: string) => Promise<MemberRef | null>): Promise<Outcome<CheckedKeyPackage>>` (M1-S3-T01)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** Each member has a pool of five available key packages. The gateway gives a key package to one member only, and a commit can use only a key package that its committer has taken.

**Steps**
1. Change `src/mls/key-packages.ts`: add `StoredKeyPackage`, `KeyPackagePool`, `KeyPackageDirectory`, `KeyPackages` and `createKeyPackages`. The records are in the collection `key_packages` with the reference of the key package as key.
2. `add` refuses a member that already has `KEY_PACKAGES_PER_MEMBER` key packages in the state `available`: `failure("pool", "The member already has the maximum number of available key packages.")`. It refuses a key package whose lifetime has ended: `failure("lifetime", "The lifetime of the key package has ended.")`.
3. `take` gives up to `count` key packages in the state `available` of the owner, sets their state to `taken` and sets `takenBy` to the requester. `markUsed` changes a key package from `taken` to `used` when the committer is the member that took it, and gives false otherwise.
4. `add` refuses a signature key that `ownerOf` gives to another member: `failure("key", "The signature key is already registered to another member.")`. `sweep` removes the available key packages whose lifetime has ended, and `available` lists the available key packages of a member. The gauge `key_packages_available` is the number of key packages in the state `available`.
5. Create `src/mls/routes.ts` with `keyPackageRoutes`. The route `POST /v1/services/{service}/key-packages` authenticates the request, checks that the subject of the token is the service of the path, checks each key package with `checkKeyPackage` and adds it to the pool. It answers status 201 with the number of key packages.
6. The route answers with the status of `authStatus` for a failed check of the request, status 403 for a token of another subject, status 400 for an invalid key package and status 409 for the reasons `key` and `pool`. `keyPackageStatus` gives 409 for `key` and `pool` and 400 for every other reason.
7. Change `src/devices/routes.ts`: `deviceRoutes` takes the key packages. A registration with `key_packages` checks each key package with `checkKeyPackage` for the member of the device and adds it to the pool. An invalid key package gets the status of `keyPackageStatus`.
8. Change `src/server.ts`: it creates the key packages, adds their routes and adds `keyPackages.sweep()` to the sweep of the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-26: a service posts its key packages only at its own path with POST` | `tests/key-package-pool.test.ts` | A `PUT` request to `/v1/services/p1/key-packages` with a valid token of `p1` gets status 405, a `POST` request to `/v1/key-packages` gets status 404, a `POST` request to `/v1/services/p1/key-packages` with a valid key package gets status 201, and the same request to `/v1/services/p2/key-packages` gets status 403. |
| `ENC-32: a key package with the signature key of another member gets 409` | same | A `POST` request to `/v1/services/p1/key-packages` with a key package whose signature key is registered to another member gets status 409. |
| `ENC-34: the sixth available key package is refused` | same | After five key packages of a member, a sixth gets status 409, and the member still has five available key packages. |
| `ENC-35: a key package that is given to a member is taken` | same | After `take` for a requester, the state of the key package is `taken`, its `takenBy` is the requester, and the member has four available key packages. |
| `ENC-36: a key package that the committer has not taken cannot be used` | same | `markUsed` gives false for a key package in the state `available` and for a key package that another member took. |
| `ENC-37: a commit changes the key package to used` | same | `markUsed` with the member that took it changes the state to `used` and sets the group identifier, and the key package is no longer available. |
| `ENC-39: a key package whose lifetime has ended is refused` | same | A key package whose lifetime ended one second ago gets status 400, and after the sweep of the gateway the gauge `key_packages_available` counts no key package whose lifetime has ended. |
| `SEC-26: a key package for a revoked account gets 403` | same | After `gateway.revocations.revoke("p1")`, a `POST` request to `/v1/services/p1/key-packages` with a valid token of `p1` gets status 403. After `gateway.revocations.revoke("a1")`, a `POST` request to `/v1/devices` with the key `key_packages` and a valid token of `a1` gets status 403. |

**Acceptance**

```sh
bun test tests/key-package-pool.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A key package in the state `used` stays in the store and is never given again.
- [ ] The route of the service writes no audit event and no log line with the bytes of a key package.

### M1-S3-T03 Serve the key package directory

- Size: medium
- Depends on: M1-S3-T02
- Implements: ENC-3, ENC-4, ENC-5, ENC-6, ENC-89, ENC-90, ENC-38
- Secondary: ENC-35
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.3 "Key packages and credentials"; docs/specs/encryption/end-to-end-encryption.md section 4.10 "What the gateway cannot do"
- Files: change `src/mls/routes.ts`; change `src/server.ts`; create `tests/key-package-directory.test.ts`
- Gives:
  - `keyPackageRoutes` in `src/mls/routes.ts`: `keyPackageRoutes(keyPackages: KeyPackages, deps: AuthDeps, config: Config, clock: Clock, limits: RateLimiter, audit: Audit): Route[]`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `KeyPackages` in `src/mls/key-packages.ts`: `interface KeyPackages extends KeyPackagePool, KeyPackageDirectory { available(member: MemberRef): Promise<StoredKeyPackage[]> }` (M1-S3-T02)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)

**Goal.** A member with a valid connection token reads the key packages of the client devices of an account and of a service. The answer holds nothing else about the devices.

**Steps**
1. Change `src/mls/routes.ts`: add the route `GET /v1/accounts/{account}/key-packages`. It authenticates the request, takes the key packages of the client devices of the account in the state `available`, and answers status 200 with a JSON array. Each element has the keys `device_id` and `key_package`, and the key package is base64url.
2. The answer holds no device token, no platform and no web push subscription. An account without client devices gets an empty list.
3. Add the route `GET /v1/services/{service}/key-packages`. It answers with the available key packages of the service in the same form, and each element has the key `service`.
4. A failed check of the request gets the status of `authStatus` for both paths. A member can read the key packages of another account, because a sender needs them to add the devices of a recipient.
5. Each request to the three paths counts toward the limit of `KEY_PACKAGE_REQUESTS_PER_MINUTE` of the member of its token: the service for a service token, and the device for an account token. A request above the limit gets status 429, and the route writes the audit event `rate_limited` with the subject, the address and the result `429`.
6. Change `src/server.ts`: it passes the limit module and the audit function to the key package routes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-3: the directory gives the key packages of the client devices` | `tests/key-package-directory.test.ts` | After the registration of two client devices of `a1` with one key package each, `GET /v1/accounts/a1/key-packages` gives two elements with the keys `device_id` and `key_package`. |
| `ENC-4: the directory without a token gets 401` | same | A `GET` request to `/v1/accounts/a1/key-packages` without an `Authorization` header gets status 401. |
| `ENC-5: the answer holds no device token` | same | The body of the answer does not contain `token-marker-2`, the platform `apns` or the endpoint of a web push subscription. |
| `ENC-6: an account without client devices gets an empty list` | same | The answer for an account without a device, and for an account with a notifier only, is `[]`. |
| `ENC-89: the directory gives the key packages of a service` | same | After a service posted one key package, `GET /v1/services/p1/key-packages` gives one element with the key `service` set to `p1`. |
| `ENC-90: the service directory without a token gets 401` | same | A `GET` request to `/v1/services/p1/key-packages` without an `Authorization` header gets status 401. |
| `ENC-35: the directory gives a key package one time` | same | After the registration of a client device of `a1` with one key package, the first `GET` request to `/v1/accounts/a1/key-packages` with a token of `a2` gives the key package, and the second request gives `[]`. |
| `ENC-38: the 61st request in a minute gets 429` | same | With a manual clock, 60 requests to `/v1/accounts/a1/key-packages` in one minute are accepted, and the 61st gets status 429 and writes the audit event `rate_limited`. |

**Acceptance**

```sh
bun test tests/key-package-directory.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The directory gives no key package in the state `taken` or `used`.
- [ ] The answer of the directory has the header `Cache-Control: no-store`.

### M1-S3-T04 Create a group from a frame

- Size: medium
- Depends on: M1-S3-T02
- Implements: ENC-40, ENC-41, ENC-42, ENC-43, ENC-47, ENC-48
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.1 "Members and groups"; docs/specs/encryption/end-to-end-encryption.md section 4.2 "The kinds of groups"
- Files: create `src/groups/groups.ts`; create `src/groups/frames.ts`; change `src/server.ts`; create `tests/groups.test.ts`
- Gives:
  - `GroupKind` in `src/groups/groups.ts`: `type GroupKind = "device" | "service" | "conversation"`
  - `GroupMember` in `src/groups/groups.ts`: `interface GroupMember { leaf: number; member: MemberRef; signatureKey: string; addedAtEpoch: number }`
  - `Group` in `src/groups/groups.ts`: `interface Group { id: string; kind: GroupKind; accounts: string[]; service: string | null; epoch: number; members: GroupMember[]; broken: boolean; lastEvent: number; createdAt: number }`
  - `GroupInput` in `src/groups/groups.ts`: `interface GroupInput { id: string; kind: string; accounts: string[]; service: string | null }`
  - `Groups` in `src/groups/groups.ts`: `interface Groups { create(member: MemberRef, input: GroupInput): Promise<Outcome<Group>>; get(id: string): Promise<Group | undefined>; find(kind: GroupKind, accounts: string[], service: string | null): Promise<Group | undefined>; save(group: Group): Promise<void>; list(): Promise<Group[]> }`
  - `createGroups` in `src/groups/groups.ts`: `createGroups(store: Store, clock: Clock): Groups`
  - `groupFrameHandlers` in `src/groups/frames.ts`: `groupFrameHandlers(groups: Groups, config: Config, limits: RateLimiter, clock: Clock, audit: Audit, metrics: Metrics): FrameHandlers`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `FrameHandlers` in `src/session/sessions.ts`: `type FrameHandlers = Record<string, (session: Session, frame: Record<string, unknown>) => void>` (M1-S2-T04)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** A member creates a group with a `create_group` frame. The gateway records the creator as the only member at epoch 0 and answers with the identifier and the epoch.

**Steps**
1. Create `src/groups/groups.ts` with `GroupKind`, `GroupMember`, `Group`, `GroupInput`, `Groups` and `createGroups`. The records are in the collection `groups` with the base64url of the group identifier as key, and the identifier is 32 bytes.
2. `create` accepts only the kinds `device`, `service` and `conversation`: `failure("kind", "The kind of the group is not valid.")`. The accounts must be one for `device`, one with a service for `service`, and two for `conversation`: `failure("accounts", "The accounts of the group do not fit its kind.")`.
3. The identifier must be 32 bytes: `failure("id", "The identifier of the group is not valid.")`. An identifier that is in use gives `failure("id_in_use", "The identifier of the group is already in use.")`.
4. The creator is the only member at epoch 0, at the leaf 0. The gateway stores the current epoch and the members of each group.
5. Create `src/groups/frames.ts` with `groupFrameHandlers`. The handler of `create_group` reads the fields `group_id`, `kind`, `accounts` and `service`, calls `create`, and answers the frame `group_created` with the keys `group_id` and `epoch`.
6. A failure of `create` answers an `error` frame: `bad_request` with the status 400 for `kind`, `accounts` and `id`, and `conflict` with the status 409 for `id_in_use`. The audit event `group_created` is written for a new group.
7. Change `src/server.ts`: it creates the groups, adds the handler of `create_group` to the frame handlers, and sets the gauge `groups_active`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-40 ENC-48: a create_group frame creates a group at epoch 0` | `tests/groups.test.ts` | A session that sends a `create_group` frame with a group identifier of 32 bytes, the kind `device` and the accounts `["a1"]` receives `{"type":"group_created","epoch":0}` with the same identifier. |
| `ENC-41: the creator is the only member at epoch 0` | same | After the creation, the stored group has the epoch 0 and one member, the device of the session at the leaf 0. |
| `ENC-42: an identifier that is not 32 bytes or is in use is refused` | same | A frame with a group identifier of 16 bytes gets an `error` frame with the code `bad_request`, and a frame with the identifier of an existing group gets an `error` frame with the code `conflict`. |
| `ENC-43: another kind is refused` | same | A frame with the kind `room` gets an `error` frame with the code `bad_request`. |
| `ENC-47: the epoch and the members survive a restart` | same | After a restart of the gateway on the same data directory, the group is still there with the epoch `0` and its member at the leaf `0`. |
| `ENC-40: a group is created only from a frame` | same | A `POST` request to `/v1/groups` gets status 404. |

**Acceptance**

```sh
bun test tests/groups.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The gateway stores no ratchet tree and no group context of a group.
- [ ] The identifier of a group is the value that the member chose, and the gateway does not derive it.

### M1-S3-T05 Keep one group for each purpose

- Size: small
- Depends on: M1-S3-T04
- Implements: ENC-44, ENC-45, ENC-46
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.2 "The kinds of groups"
- Files: change `src/groups/groups.ts`; change `src/groups/frames.ts`; create `tests/group-kinds.test.ts`
- Gives: none
- Uses: none

**Goal.** The gateway keeps one unbroken group for each device account, for each account with a service and for each pair of accounts. A creator that the kind of the group does not permit is refused.

**Steps**
1. Change `src/groups/groups.ts`: `create` checks the creator against the kind of the group. A `device` group needs a client device of its account. A `service` group needs the service or a client device of its account. A `conversation` group needs a client device of one of its two accounts. Otherwise the result is `failure("creator", "The kind of the group does not permit its creator.")`.
2. The handler answers the code `forbidden` for the reason `creator`. `find` looks a group up by its kind, its sorted accounts and its service. `create` counts only unbroken groups: it refuses a second group of the same purpose when the first is not broken, with `failure("exists", "A group of this kind and these accounts already exists.")`. The handler answers the code `conflict`.
3. The limit of `GROUPS_PER_MINUTE` counts the `create_group` frames of a member, and the handler checks it before it calls `create`. The eleventh frame of a member in one minute gets an `error` frame with the code `rate_limited` and the status 429, whatever the first ten frames created.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-44: a creator that the kind does not permit is refused` | `tests/group-kinds.test.ts` | A device of `a1` that creates a `device` group for `a2`, and a device of `a1` that creates a `service` group for `a2` and the service `p1`, each get an `error` frame with the code `forbidden`. |
| `ENC-45: a second group for the same purpose is refused` | same | A second `device` group for `a1` gets an `error` frame with the code `conflict`, and a `service` group for `a1` and `p1` is accepted. |
| `ENC-46: the eleventh group in a minute is refused` | same | With a manual clock, a member that sends ten `create_group` frames in one minute gets no `rate_limited` answer, and the eleventh frame gets an `error` frame with the code `rate_limited`. |

**Acceptance**

```sh
bun test tests/group-kinds.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The accounts of a conversation group are stored in the order of their names.
- [ ] A service creates a `service` group only for an account that its publish policy permits.

### M1-S3-T06 Read a commit and check its sender

- Size: medium
- Depends on: M1-S3-T04, M1-S3-T01
- Implements: ENC-50, ENC-51, ENC-52, ENC-53, ENC-55, ENC-61
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.4 "Commits"; docs/specs/connection/connection.md section 4.8 "The frames of a session"
- Files: create `src/groups/commits.ts`; change `tests/mls-client.ts`; create `tests/commits.test.ts`
- Gives:
  - `CommitProposal` in `src/groups/commits.ts`: `type CommitProposal = { kind: "add"; ref: string; signatureKey: string; token: string } | { kind: "remove"; leaf: number } | { kind: "update"; signatureKey: string; token: string }`
  - `CommitView` in `src/groups/commits.ts`: `interface CommitView { groupId: string; epoch: number; senderLeaf: number; proposals: CommitProposal[] }`
  - `CommitPlan` in `src/groups/commits.ts`: `interface CommitPlan { adds: { ref: string; member: MemberRef; welcomeIndex: number }[]; removes: number[]; updates: { leaf: number; signatureKey: string }[] }`
  - `readCommit` in `src/groups/commits.ts`: `readCommit(bytes: Uint8Array): Outcome<CommitView>`
  - `TestMember` in `tests/mls-client.ts`: `interface TestMember { key: TestKey; keyPackage(token: string, days?: number): Promise<Uint8Array>; group(groupId: Uint8Array): Promise<TestGroup> }`
  - `TestGroup` in `tests/mls-client.ts`: `interface TestGroup { create(): Promise<void>; commit(proposals: TestProposal[]): Promise<TestCommit>; message(text: string): Promise<Uint8Array>; join(welcome: Uint8Array): Promise<void>; process(message: Uint8Array): Promise<string | null> }`
  - `TestCommit` in `tests/mls-client.ts`: `interface TestCommit { commit: Uint8Array; welcome: Uint8Array | null; epoch: number }`
  - `TestProposal` in `tests/mls-client.ts`: `type TestProposal = { kind: "add"; keyPackage: Uint8Array } | { kind: "remove"; leaf: number } | { kind: "update" }`
  - `CommitDeps` in `src/groups/commits.ts`: `interface CommitDeps { config: Config; clock: Clock; limits: RateLimiter; keyPackages: KeyPackages; keys: IssuerKeys }`
  - `checkCommit` in `src/groups/commits.ts`: `checkCommit(view: CommitView, group: Group | undefined, session: Session, welcomes: unknown[], deps: CommitDeps): Promise<Outcome<CommitPlan>>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `decodeMessage` in `src/mls/codec.ts`: `decodeMessage(bytes: Uint8Array): Outcome<MlsMessage>` (M1-S3-T01)
  - `Group` in `src/groups/groups.ts`: `interface Group { id: string; kind: GroupKind; accounts: string[]; service: string | null; epoch: number; members: GroupMember[]; broken: boolean; lastEvent: number; createdAt: number }` (M1-S3-T04)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `KeyPackages` in `src/mls/key-packages.ts`: `interface KeyPackages extends KeyPackagePool, KeyPackageDirectory { available(member: MemberRef): Promise<StoredKeyPackage[]> }` (M1-S3-T02)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `Session` in `src/session/sessions.ts`: `interface Session { id: string; state: "waiting" | "open"; member: MemberRef | null; claims: TokenClaims | null; openedAt: number; lastFrameAt: number; lastBeatAt: number; socket: Socket }` (M1-S2-T04)
  - `TestKey` in `tests/issuer.ts`: `interface TestKey { kid: string; privateKey: CryptoKey; publicJwk: JsonWebKey; thumbprint: string }` (M1-S1-T06)

**Goal.** The gateway reads the epoch, the sender and the proposals of a commit and checks each one against the group and the session. It cannot verify the signature of a commit, because it holds no ratchet tree.

**Steps**
1. Create `src/groups/commits.ts` with `CommitProposal`, `CommitView`, `CommitPlan`, `readCommit` and `checkCommit`. `readCommit` decodes the message with `decodeMessage` and accepts only a public message with the content type commit: `failure("format", "The commit is not a public commit message.")`.
2. `readCommit` gives the group identifier, the epoch, the leaf of the sender and the proposals. A proposal that is not add, remove or update gives `failure("proposal", "The commit carries a proposal that the gateway does not permit.")`.
3. `checkCommit` needs the group of the identifier: `failure("group", "The group of the commit does not exist.")`. The epoch of the commit must be the current epoch of the group: `failure("epoch", "The epoch of the commit is not the current epoch of its group.")`.
4. The sender of the commit must be the leaf of the member of the session: `failure("sender", "The sender of the commit is not the leaf of the member of the session.")`.
5. A remove proposal must name the leaf of a member of the group: `failure("remove", "The commit removes a leaf that is not a member of the group.")`.
6. The member must not send more than `COMMITS_PER_MINUTE_PER_GROUP` commits per minute to the group: `failure("rate", "Too many commits for this group.")`.
7. The plan lists the adds with the reference of the key package and the index of the welcome, the removed leaves and the updated leaves. The checks of the adds and of the updates are in the next card.
8. Change `tests/mls-client.ts`: add `TestGroup`, `TestCommit`, `TestProposal` and the method `group` of `TestMember`. A test group sends each commit as a public message.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-53: a private commit message is refused` | `tests/commits.test.ts` | A commit that the test member sends as a private message gives the reason `format`. |
| `ENC-50: a commit for another epoch is refused` | same | A commit with the epoch 0 for a group at the epoch 1 gives the reason `epoch`. |
| `ENC-51: a commit for an unknown group is refused` | same | A commit whose group identifier is not the identifier of a group gives the reason `group`. |
| `ENC-52: a commit of another leaf is refused` | same | A commit whose sender is the leaf 1, checked for the session of the member at the leaf 0, gives the reason `sender`. |
| `ENC-53: a proposal other than add, remove or update is refused` | same | A commit that carries a pre-shared key proposal gives the reason `proposal`. |
| `ENC-55: a remove of a leaf that is not a member is refused` | same | A commit that removes the leaf 7 of a group with two members gives the reason `remove`. |
| `ENC-61: the eleventh commit in a minute is refused` | same | With a manual clock, ten commits of a member to a group in one minute pass the check and the next one gives the reason `rate`. |

**Acceptance**

```sh
bun test tests/commits.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/groups/commits.ts` verifies no signature of a commit.
- [ ] The first valid commit of an epoch wins, and a later commit for the same epoch is refused by the epoch check.

### M1-S3-T07 Check the proposals of a commit

- Size: medium
- Depends on: M1-S3-T06
- Implements: ENC-54, ENC-56, ENC-57, ENC-58, ENC-59, ENC-60
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.4 "Commits"; docs/specs/encryption/end-to-end-encryption.md section 4.2 "The kinds of groups"
- Files: change `src/groups/commits.ts`; create `tests/commit-proposals.test.ts`
- Gives: none
- Uses:
  - `checkCommit` in `src/groups/commits.ts`: `checkCommit(view: CommitView, group: Group | undefined, session: Session, welcomes: unknown[], deps: CommitDeps): Promise<Outcome<CommitPlan>>` (M1-S3-T06)

**Goal.** The gateway checks each proposal of a commit. It checks the key package of an add, the member that it adds, the credential of an update, the signature keys and the welcome messages.

**Steps**
1. Change `src/groups/commits.ts`: `checkCommit` checks each add proposal. The key package must be in the state `taken` by the committer, or the result is `failure("add", "The commit adds a key package that its committer has not taken.")`.
2. The member of an added key package must be a member that the kind of the group permits: a client device of the account for `device`, a client device of the account or the service for `service`, and a client device of one of the two accounts for `conversation`. Otherwise the result is `failure("member", "The kind of the group does not permit the added member.")`.
3. An update proposal must carry a credential that is a valid token of the committer with the `cnf.jkt` claim of the new signature key. The token is verified with the issuer keys. Otherwise the result is `failure("update", "The update of the commit does not carry a valid credential of its committer.")`.
4. The signature key of an update must not belong to another leaf of the group, and the signature key of an added leaf must not belong to another leaf. Otherwise the result is `failure("key", "The commit carries the signature key of another leaf of the group.")`.
5. The frame must carry a welcome message for each added member in the field `welcomes`, a list of objects with the keys `member` and `welcome`. Otherwise the result is `failure("welcome", "The commit adds a member without a welcome message for it.")`.
6. The group must not grow above `MAX_GROUP_MEMBERS` members: `failure("size", "The commit makes the group larger than the permitted number of members.")`.
7. The plan holds for each add the reference, the member and the index of its welcome. The leaf of a new member is the smallest leaf index that no member of the group has.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-54: a valid add passes the check` | `tests/commit-proposals.test.ts` | A commit of the leaf 0 that adds a taken key package of a device of `a1` with a welcome gives a plan with one add and the index 0 of its welcome. |
| `ENC-54: a member that the kind does not permit is refused` | same | A commit that adds a device of `a2` to the `device` group of `a1` gives the reason `member`. |
| `ENC-56: an update with another credential is refused` | same | A commit whose update carries a token of another member, and a commit whose update carries a token without the `cnf.jkt` claim of the new key, give the reason `update`. |
| `ENC-57: an update with the key of another leaf is refused` | same | A commit of the leaf 0 whose update carries the signature key of the leaf 1 gives the reason `key`. |
| `ENC-58: an add with the key of another leaf is refused` | same | A commit that adds a key package whose signature key is the key of the leaf 0 gives the reason `key`. |
| `ENC-59: an add without a welcome is refused` | same | A commit that adds a member with an empty list of welcomes gives the reason `welcome`. |
| `ENC-60: a group above 32 members is refused` | same | With `MAX_GROUP_MEMBERS` set to 2, a commit that adds the third member gives the reason `size`. |

**Acceptance**

```sh
bun test tests/commit-proposals.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The gateway reads the welcome messages of a commit without decrypting them.
- [ ] The check of an update compares the subject of the token with the member of the committer.

### M1-S3-T08 Accept a commit and send its events

- Size: medium
- Depends on: M1-S3-T07
- Implements: ENC-2, ENC-49, ENC-62, ENC-63, ENC-64, ENC-65
- Secondary: ENC-36, ENC-37, ENC-50, ENC-51, ENC-52, ENC-53
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.4 "Commits"; docs/specs/encryption/end-to-end-encryption.md section 4.6 "The order of the group events"
- Files: create `src/groups/events.ts`; change `src/groups/frames.ts`; change `src/server.ts`; create `tests/commit-accept.test.ts`
- Gives:
  - `GroupEvent` in `src/groups/events.ts`: `interface GroupEvent { groupId: string; number: number; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; createdAt: number; expiresAt: number; confirmedAt: number | null }`
  - `NewGroupEvent` in `src/groups/events.ts`: `interface NewGroupEvent { groupId: string; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; expiresAt: number }`
  - `GroupEventWriter` in `src/groups/events.ts`: `interface GroupEventWriter { append(event: NewGroupEvent): Promise<void>; confirm(groupId: string, member: MemberRef, number: number): Promise<boolean>; removeMember(member: MemberRef, groupId?: string): Promise<void> }`
  - `GroupEventReader` in `src/groups/events.ts`: `interface GroupEventReader { pending(member: MemberRef): Promise<GroupEvent[]>; ofGroup(groupId: string): Promise<GroupEvent[]> }`
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader {}`
  - `createGroupEvents` in `src/groups/events.ts`: `createGroupEvents(store: Store, clock: Clock): GroupEvents`
  - `groupFrameHandlers` in `src/groups/frames.ts`: `groupFrameHandlers(groups: Groups, events: GroupEvents, config: Config, limits: RateLimiter, clock: Clock, audit: Audit, metrics: Metrics, keys: IssuerKeys): FrameHandlers`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `FrameHandlers` in `src/session/sessions.ts`: `type FrameHandlers = Record<string, (session: Session, frame: Record<string, unknown>) => void>` (M1-S2-T04)
  - `Groups` in `src/groups/groups.ts`: `interface Groups { create(member: MemberRef, input: GroupInput): Promise<Outcome<Group>>; get(id: string): Promise<Group | undefined>; find(kind: GroupKind, accounts: string[], service: string | null): Promise<Group | undefined>; save(group: Group): Promise<void>; list(): Promise<Group[]> }` (M1-S3-T04)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** A commit arrives in a `commit` frame of a session. The gateway advances the epoch of the group and records the new members. It adds a commit event for every member of its epoch except the committer and a welcome event for each new member.

**Steps**
1. Create `src/groups/events.ts` with `GroupEvent`, `NewGroupEvent`, `GroupEventWriter`, `GroupEventReader`, `GroupEvents` and `createGroupEvents`. The records are in the collection `events` with the key of the group, the number and the member. `append` gives the event the next number of its group.
2. Change `src/groups/frames.ts`: the handler of the frame `commit` reads the fields `commit` and `welcomes`, decodes the commit and checks it for the member of the session. A frame that is not a JSON object with the keys `commit` and `welcomes`, and a frame whose `commit` is not a public MLS commit message, are malformed: each gets an `error` frame with the code `bad_request` and the status 400.
3. A commit for an unknown group gets an `error` frame with the code `not_found` and the status 404. A commit for a known group that fails a check gets a `commit_result` frame with the keys `group_id`, `accepted` and `code`, and `accepted` is false.
4. The code is `bad_request` for `proposal`, `remove` and `welcome`, `forbidden` for `sender`, `member` and `update`, `conflict` for `epoch`, `key`, `add` and `size`, and `rate_limited` for `rate`.
5. An accepted commit increases the epoch of the group by one, marks each added key package as used, adds the new members and replaces the signature key of an updated leaf. It removes the removed leaves and calls `removeMember` for each removed member with the identifier of the group.
6. The gateway adds a commit event for every member of its epoch except the committer, and a welcome event for each added member. Each event carries the epoch of the commit and the bytes of the commit or of the welcome in base64url.
7. The answer is the frame `commit_result` with the keys `group_id`, `epoch` and `accepted`, and `accepted` is true. The audit events `member_added`, `member_removed` and `device_key_changed` are written, and the metric `group_commits_total` increases.
8. Change `src/server.ts`: it creates the group events and passes them to the handlers.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-49 ENC-65: an accepted commit answers the new epoch` | `tests/commit-accept.test.ts` | A session of the leaf 0 that sends a `commit` frame with a valid commit receives `{"type":"commit_result","epoch":1,"accepted":true}` with the identifier of the group. |
| `ENC-62: the epoch of the group increases by one` | same | After the commit, the stored group has the epoch 1 and the new member at the leaf 1. |
| `ENC-63: every member except the committer gets a commit event` | same | With two members, the member of the leaf 1 has one pending commit event and the committer has none. |
| `ENC-64: an added member gets a welcome event` | same | After a commit that adds a device, that device has one pending event whose `kind` is `welcome` and whose payload is the base64url of its welcome. |
| `ENC-2: a new signature key of a device writes the audit event` | same | A commit with an update proposal writes the audit event `device_key_changed`. |
| `ENC-49: a commit outside a frame gets 404` | same | A `POST` request to `/v1/groups/<id>/commits` gets status 404. |
| `ENC-50 ENC-51 ENC-52 ENC-53: a rejected commit answers the code of its check` | same | A commit for another epoch gets a `commit_result` frame with `accepted` false and the code `conflict`, a commit of another leaf gets `forbidden`, a commit with a pre-shared key proposal gets `bad_request`, and a commit for an unknown group gets an `error` frame with the code `not_found`. |
| `ENC-36 ENC-37: a commit adds only a key package that its committer has taken` | same | A commit that adds a key package in the state `available` gets a `commit_result` frame with the code `conflict`. After the committer takes the key package, a commit that adds it is accepted, and `GET /v1/accounts/a1/key-packages` then gives `[]`. |

**Acceptance**

```sh
bun test tests/commit-accept.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The gateway changes the group and the key packages in one step, so a failure leaves no half applied commit.
- [ ] The commit event carries the commit as the committer sent it.

### M1-S3-T09 Order the events of a group

- Size: medium
- Depends on: M1-S3-T08
- Implements: ENC-78, ENC-79, ENC-80, ENC-81, ENC-82
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.6 "The order of the group events"
- Files: change `src/groups/events.ts`; create `src/groups/delivery.ts`; change `src/server.ts`; create `tests/group-events.test.ts`
- Gives:
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader { deliverable(member: MemberRef, inFlight: number): Promise<GroupEvent[]> }`
  - `deliverGroupEvents` in `src/groups/delivery.ts`: `deliverGroupEvents(events: GroupEvents, sessions: Sessions, member: MemberRef, inFlight: number): Promise<number>`
- Uses:
  - `GroupEvent` in `src/groups/events.ts`: `interface GroupEvent { groupId: string; number: number; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; createdAt: number; expiresAt: number; confirmedAt: number | null }` (M1-S3-T08)
  - `GroupEventReader` in `src/groups/events.ts`: `interface GroupEventReader { pending(member: MemberRef): Promise<GroupEvent[]>; ofGroup(groupId: string): Promise<GroupEvent[]> }` (M1-S3-T08)
  - `GroupEventWriter` in `src/groups/events.ts`: `interface GroupEventWriter { append(event: NewGroupEvent): Promise<void>; confirm(groupId: string, member: MemberRef, number: number): Promise<boolean>; removeMember(member: MemberRef, groupId?: string): Promise<void> }` (M1-S3-T08)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }` (M1-S2-T04)

**Goal.** Each event of a group has a number, and each member receives the events of a group in that order. A commit or a welcome reaches a member only after the member has confirmed every earlier event of the group.

**Steps**
1. Change `src/groups/events.ts`: `append` gives each event of a group the next number, which increases by one in the order of acceptance. Each group has its own numbers.
2. `deliverable` gives the pending events of a member that the gateway can send now, in the order of the group and of the number. It stops at the first commit or welcome of a group whose earlier events are not confirmed, and it stops when the member has `inFlight` events without a receipt.
3. Create `src/groups/delivery.ts` with `deliverGroupEvents`. It takes the events of `deliverable` and sends each one as an `event` frame with the keys `group_id`, `number`, `kind`, `epoch`, `sender` and `payload`. It gives the number of sent events.
4. `confirm` removes the pending event of the member and lets `deliverable` give the next events of the group. An event that was sent and has no receipt after `RECEIPT_TIMEOUT_SECONDS` is sent again at the next delivery.
5. A commit event stays in the store until its member confirms it or a commit removes that member from the group. The events of a member without a session stay in the store.
6. Change `src/server.ts`: the handler of the frame `receipt` confirms the event with its `group_id` and `number`, and the gateway delivers the events of a member when its session opens and after each accepted event.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-78: the events of a group are numbered in order` | `tests/group-events.test.ts` | Three accepted events of one group have the numbers 1, 2 and 3, and the first event of another group has the number 1. |
| `ENC-79: a member receives the events in the order of their numbers` | same | A member with three pending message events receives them in the order 1, 2 and 3. |
| `ENC-80: a barrier waits for the confirmation of the earlier events` | same | A member with a pending message 1 and a pending commit 2 receives the message 1 only, and after the receipt for 1 it receives the commit 2. |
| `ENC-81: an event after a commit waits for the commit` | same | A member with a pending commit 1 and a pending message 2 receives neither until the receipt for the commit 1 arrives. |
| `ENC-82: a commit stays until every member confirms it or is removed` | same | A commit for two members stays in the store after the first receipt, and after the second receipt `ofGroup` gives an empty list. A second commit stays in the store while its member sends no receipt, and after a commit removes that member from the group, `pending` gives no commit event for it. |

**Acceptance**

```sh
bun test tests/group-events.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A receipt for an event that is not pending is ignored.
- [ ] The events of two groups are independent: a barrier of one group does not hold the events of another group.

### M1-S3-T10 Send the pending changes of a group

- Size: medium
- Depends on: M1-S3-T08
- Implements: ENC-67, ENC-68, ENC-69, ENC-70, ENC-71, ENC-72, ENC-73
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.7 "The pending changes of a group"
- Files: create `src/groups/sync.ts`; change `src/groups/frames.ts`; change `src/server.ts`; create `tests/group-sync.test.ts`
- Gives:
  - `PendingChanges` in `src/groups/sync.ts`: `interface PendingChanges { additions: MemberRef[]; removals: number[] }`
  - `pendingChanges` in `src/groups/sync.ts`: `pendingChanges(group: Group, devices: DeviceReader, clock: Clock, idleDays: number): Promise<PendingChanges>`
  - `sendGroupSync` in `src/groups/sync.ts`: `sendGroupSync(group: Group, changes: PendingChanges, sessions: Sessions): number`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `closeCodes` in `src/session/close-codes.ts`: `const closeCodes = { normal: 1000, idle: 1001, internal: 1011, restart: 1012, slow: 1013, badFrame: 4400, tokenInvalid: 4401, forbidden: 4403, authTimeout: 4408, tooLarge: 4413, rateLimited: 4429 } as const` (M1-S2-T04)
  - `DeviceReader` in `src/devices/devices.ts`: `interface DeviceReader { get(account: string, deviceId: string): Promise<Device | undefined>; list(account: string): Promise<Device[]>; byToken(token: string): Promise<Device | undefined> }` (M1-S2-T01)
  - `Group` in `src/groups/groups.ts`: `interface Group { id: string; kind: GroupKind; accounts: string[]; service: string | null; epoch: number; members: GroupMember[]; broken: boolean; lastEvent: number; createdAt: number }` (M1-S3-T04)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }` (M1-S2-T04)

**Goal.** The members of a group do not always equal the client devices that the group permits. The gateway tells the members which devices they must add and which leaves they must remove.

**Steps**
1. Create `src/groups/sync.ts` with `PendingChanges`, `pendingChanges` and `sendGroupSync`. `pendingChanges` computes the client devices that the group permits and does not have: the client devices of the account for `device` and for `service`, and the client devices of both accounts for `conversation`.
2. `pendingChanges` computes the leaves of the members that the group must remove: a member whose device is no longer registered, and a client device whose `lastSeenAt`, the time of its last session, is more than `idleDays` days old.
3. `sendGroupSync` sends the frame `group_sync` to every open session of the members of the group. The frame has the keys `group_id`, `epoch`, `additions` and `removals`, and an addition is an object with the keys `account` and `device_id`.
4. Change `src/groups/frames.ts`: the gateway sends a `group_sync` frame to each member of a group when the pending changes of the group change. After a commit that adds a member, it names the new member in a `group_sync` frame to the other members.
5. Change `src/server.ts`: the function of a removed device closes the sessions of the device with `closeCodes.forbidden`, computes the pending changes of each group of the device and sends the `group_sync` frames. A removed device receives no group event from then on.
6. The `sweep` of the gateway computes the pending changes of each group and sends the `group_sync` frames when they differ from the last sent frames.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-71: the sync frame names the permitted devices that the group does not have` | `tests/group-sync.test.ts` | A `device` group of `a1` with one member, after the registration of a second client device of `a1`, sends a `group_sync` frame with one addition and an empty list of removals. |
| `ENC-72: the sync frame names the leaves that the group must remove` | same | After the removal of a device that is a member of the group, the `group_sync` frame has the leaf of the device in `removals`. |
| `ENC-69: a device without a session for 30 days is a removal` | same | With a manual clock, a member device that opened its last session 31 days ago is in `removals`, and a device that opened its last session 29 days ago is not. |
| `ENC-67: a removed device receives no group event` | same | After the removal of a device, its session is closed with code 4403 and no `event` frame arrives on it. |
| `ENC-68: a removed device is added to the removals of each of its groups` | same | A device that is a member of a `device` group and of a `service` group is in the `removals` of both groups after its removal. |
| `ENC-70: a change of the pending changes sends a sync frame` | same | A `group_sync` frame is sent to the member when a second device registers, and no second frame is sent when nothing changes. |
| `ENC-73: a commit that adds a member names it in a sync frame` | same | After a commit that adds a device, the other member receives a `group_sync` frame whose `additions` has the new device and whose `removals` is empty. |

**Acceptance**

```sh
bun test tests/group-sync.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A notifier is never an addition, because it holds no key and belongs to no group.
- [ ] The gateway sends a `group_sync` frame only when the additions or the removals differ from the last frame.

### M1-S3-T11 Mark a broken group and add the demonstration

- Size: medium
- Depends on: M1-S3-T09, M1-S3-T10
- Implements: ENC-83, ENC-84, ENC-85
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.9 "A broken group"
- Files: change `src/groups/groups.ts`; change `src/groups/frames.ts`; create `scripts/demo-s3.ts`; create `tests/group-broken.test.ts`
- Gives: none
- Uses: none

**Goal.** A member that finds a commit invalid reports it, and the gateway marks the group as broken. The members create a new group in its place, and a script shows the life of a group.

**Steps**
1. Change `src/groups/frames.ts`: the handler of the frame `commit_invalid` reads the field `group_id` and marks the group as broken when the member of the session is a member of the group.
2. Change `src/groups/groups.ts`: a broken group takes no commit and no application message. The handler of `commit` answers a `commit_result` frame with the code `conflict` for a broken group, and the handler of an application message uses the same check.
3. `create` accepts a new group of the same kind, accounts and service when the group of that purpose is broken. It removes the broken group and its pending events, and the new group starts at epoch 0.
4. Create `scripts/demo-s3.ts`. The script starts a test gateway, registers two client devices of the account `a1` with key packages, opens a session for each device, and creates the device group of `a1` from the first device.
5. The script adds the second device with a commit and prints `group at epoch 1 with 2 members`. The second device joins with the welcome of its `event` frame and prints `member joined from welcome`. The first device removes the second with a commit and prints `group at epoch 2 with 1 member`.
6. The script marks the group as broken with a `commit_invalid` frame, creates a new group in its place, prints `group replaced`, and stops the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-83: a commit_invalid frame marks the group as broken` | `tests/group-broken.test.ts` | A member that sends a `commit_invalid` frame with the identifier of its group makes the stored group broken. |
| `ENC-84: a broken group takes no commit` | same | After the group is broken, a `commit` frame for the group gets a `commit_result` frame with the code `conflict`, and the stored group still has its epoch. |
| `ENC-85: a new group replaces a broken group` | same | A `create_group` frame with the same kind and accounts and a new identifier is accepted while the group is broken, and the broken group is gone. |

**Acceptance**

```sh
bun test tests/group-broken.test.ts
bun run scripts/demo-s3.ts
bun run check
```

Expected: `3 pass`, `0 fail`; `group replaced`; exit code 0

**Done when**
- [ ] A member that is not a member of the group cannot mark it as broken.
- [ ] `scripts/demo-s3.ts` writes no token, no key and no secret.

## Carried

None.

## Not by test

None.

## Sprint check

```sh
bun run check
bun test tests/key-packages.test.ts tests/key-package-pool.test.ts tests/key-package-directory.test.ts tests/groups.test.ts tests/group-kinds.test.ts tests/commits.test.ts tests/commit-proposals.test.ts tests/commit-accept.test.ts tests/group-events.test.ts tests/group-sync.test.ts tests/group-broken.test.ts
```

Expected: exit code 0; `0 fail`

## Demonstration

A person runs the script of the sprint and watches a group from its creation to its replacement.

```sh
bun run scripts/demo-s3.ts
```

Expected: `group at epoch 1 with 2 members`, `member joined from welcome`, `group at epoch 2 with 1 member` and `group replaced`

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S3-T01 | none | The check of a key package uses the decoders and the encoders of the MLS package. |
| M1-S3-T02 | none | The pool is a plain module over the store. |
| M1-S3-T03 | none | The directory is a plain route over the pool. |
| M1-S3-T04 | none | The group record is a plain module over the store. |
| M1-S3-T05 | none | The rule of one group for each purpose is a lookup in the store. |
| M1-S3-T06 | none | The commit is read with the message decoder of the MLS package. |
| M1-S3-T07 | none | The proposals are plain checks over the key packages and the group. |
| M1-S3-T08 | none | The events of a commit are plain records over the store. |
| M1-S3-T09 | none | The order of the events is a plain function over the pending events. |
| M1-S3-T10 | none | The pending changes are a plain computation over the group and the devices. |
| M1-S3-T11 | none | The broken group and the demonstration script need no skill. |
