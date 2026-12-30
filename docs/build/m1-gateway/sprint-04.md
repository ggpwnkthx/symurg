# M1-S4 Messaging

Milestone: M1 gateway
Sprint: M1-S4
Depends on: M1-S3
Requirements: MSG 1-5, 7-63; ENC 7, 13-15, 66, 74-77; CON 27; OPS 15; PSH 26; SEC 27
Specifications: docs/specs/messaging/messaging.md, docs/specs/encryption/end-to-end-encryption.md
Tasks: 14
New dependencies: none

## Goal

A service sends a publish request and a member sends a publish frame, and the gateway applies the same checks to both.
Each accepted message gets an identifier, a sequence number and one pending event for each member of its group.
A member receives the events in their order and confirms them with receipts, and a script shows a message from one device to another.

## Prerequisites

The sprint M1-S3 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0

## Deliveries

- D1: An account and an operator set, revoke and read the grants, and an operator sets the settings of a topic (M1-S4-T01, M1-S4-T02)
- D2: A service sends a publish request that gets 202, and each failed check gives its status (M1-S4-T03, M1-S4-T04, M1-S4-T06, M1-S4-T06b, M1-S4-T10)
- D3: A message gets its identifier, its sequence number and one pending event for each member (M1-S4-T05, M1-S4-T07)
- D4: A member receives the events on its session, and its receipts remove them from the queue (M1-S4-T08, M1-S4-T09)
- D5: A member sends a publish frame and gets a published frame or an error frame (M1-S4-T11, M1-S4-T12)
- D6: The gateway keeps the application message opaque, and the demonstration script shows a message from one device to another (M1-S4-T13)

## Tasks

### M1-S4-T01 Keep the grants of an account

- Size: medium
- Depends on: none
- Implements: MSG-55, MSG-56, MSG-57, MSG-58
- Secondary: SEC-26
- Read: docs/specs/messaging/messaging.md section 4.4 "The grants"
- Files: create `src/messaging/grants.ts`; create `src/messaging/routes.ts`; change `src/server.ts`; create `tests/grants.test.ts`
- Gives:
  - `GrantState` in `src/messaging/grants.ts`: `type GrantState = "granted" | "replied" | "revoked"`
  - `Grant` in `src/messaging/grants.ts`: `interface Grant { account: string; sender: string; state: GrantState; changedAt: number }`
  - `Grants` in `src/messaging/grants.ts`: `interface Grants { set(account: string, sender: string, state: GrantState): Promise<void>; get(account: string, sender: string): Promise<GrantState | null>; list(account: string): Promise<Grant[]>; permits(account: string, sender: string): Promise<boolean> }`
  - `createGrants` in `src/messaging/grants.ts`: `createGrants(store: Store, clock: Clock): Grants`
  - `grantRoutes` in `src/messaging/routes.ts`: `grantRoutes(grants: Grants, deps: AuthDeps, verifyOperator: (request: Request) => Promise<Outcome<string>>): Route[]`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** An account or an operator gives a sender the permission to send messages to the account. The account takes the permission back and reads its grants.

**Steps**
1. Create `src/messaging/grants.ts` with `GrantState`, `Grant`, `Grants` and `createGrants`. The records are in the collection `grants` with the key of the account and the sender. The sender is an account identifier or a service identifier.
2. `set` writes the state, `get` gives the state or null, and `list` gives the grants of the account. `permits` is true for the state `granted` or `replied`, and false for `revoked` and for a missing record.
3. Create `src/messaging/routes.ts` with `grantRoutes`. The routes are `PUT /v1/accounts/{account}/grants/{sender}`, `DELETE /v1/accounts/{account}/grants/{sender}` and `GET /v1/accounts/{account}/grants`.
4. Each route accepts a connection token of the account or an operator credential. A failed check of the request gets the status of `authStatus`, so a token of a revoked account gets status 403. A connection token for another account gets status 403.
5. `PUT` sets the state `granted`, `DELETE` sets the state `revoked`, and both answer status 204 and write the audit event `grant_changed`. `GET` answers status 200 with the list of the grants, and each element has the keys `sender` and `state`.
6. Change `src/server.ts`: it creates the grants and adds their routes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-55: an account sets a grant with PUT` | `tests/grants.test.ts` | A `PUT` request to `/v1/accounts/a1/grants/a2` with a token of `a1` gets status 204, and the grant has the state `granted`. |
| `MSG-55: an account revokes a grant with DELETE` | same | A `DELETE` request to `/v1/accounts/a1/grants/a2` gets status 204, and the grant has the state `revoked`. |
| `MSG-56: a grant request without a credential gets 401` | same | A `PUT` request without an `Authorization` header gets status 401. |
| `MSG-56: an operator sets a grant` | same | A signed `PUT` request for `/v1/accounts/a1/grants/a2` gets status 204. |
| `MSG-57: a token of another account gets 403` | same | A `PUT` request to `/v1/accounts/a1/grants/a2` with a token of `a2` gets status 403. |
| `MSG-58: the list gives the grants of the account` | same | After a grant for `a2` and a grant for `p1`, `GET /v1/accounts/a1/grants` gives two elements with the keys `sender` and `state`. |
| `SEC-26: a grant for a revoked account gets 403` | same | After `gateway.revocations.revoke("a1")`, a `PUT` request to `/v1/accounts/a1/grants/a2` with a valid token of `a1` gets status 403. |

**Acceptance**

```sh
bun test tests/grants.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A revoked grant stays in the store, so a later message of the sender does not open it again.
- [ ] The routes of the grants accept no token of a revoked account.

### M1-S4-T02 Set the lifetime of a topic

- Size: medium
- Depends on: M1-S4-T01
- Implements: MSG-31, MSG-32, MSG-33, MSG-34, MSG-37, MSG-44, MSG-63
- Read: docs/specs/messaging/messaging.md section 4.5 "Topic settings"
- Files: create `src/messaging/topics.ts`; change `src/messaging/routes.ts`; change `src/server.ts`; create `tests/topics.test.ts`
- Gives:
  - `TopicSettings` in `src/messaging/topics.ts`: `interface TopicSettings { account: string; topic: string; ttlSeconds: number }`
  - `Topics` in `src/messaging/topics.ts`: `interface Topics { set(account: string, topic: string, ttlSeconds: number): Promise<Outcome<TopicSettings>>; get(account: string, topic: string): Promise<TopicSettings>; lifetime(account: string, topic: string, ttlSeconds?: number): Promise<number> }`
  - `createTopics` in `src/messaging/topics.ts`: `createTopics(store: Store, config: Config): Topics`
  - `topicRoutes` in `src/messaging/routes.ts`: `topicRoutes(topics: Topics, deps: AuthDeps, verifyOperator: (request: Request) => Promise<Outcome<string>>): Route[]`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** An operator sets the lifetime of a topic, and the account reads it. The lifetime of a message follows the settings of its topic.

**Steps**
1. Create `src/messaging/topics.ts` with `TopicSettings`, `Topics` and `createTopics`. The records are in the collection `topics` with the key of the account and the topic.
2. `set` refuses a lifetime above `MAX_TOPIC_TTL_SECONDS`: `failure("ttl", "The lifetime of the topic is longer than the permitted maximum.")`. A topic without settings has the lifetime `TOPIC_TTL_SECONDS`.
3. `lifetime` gives the lifetime of the topic when the sender gives no time to live, and the shorter of the two when the sender gives one.
4. Change `src/messaging/routes.ts`: add `topicRoutes` with the routes `PUT /v1/accounts/{account}/topics/{topic}` and `GET /v1/accounts/{account}/topics/{topic}`.
5. `PUT` needs an operator credential and answers status 204 after the audit event `topic_settings_changed`. `GET` needs a connection token of the account and answers status 200 with the key `ttl_seconds`.
6. A `PUT` without a valid operator credential gets status 401, a `GET` without a valid connection token gets status 401, a lifetime above the maximum gets status 400, and a body with a key other than `ttl_seconds` gets status 400.
7. Change `src/server.ts`: it creates the topics and adds their routes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-31 MSG-63: an operator sets the lifetime and an unknown key gets 400` | `tests/topics.test.ts` | A signed `PUT` request to `/v1/accounts/a1/topics/alerts` with the body `{"ttl_seconds":3600}` gets status 204, and the same request with the key `history` gets status 400. |
| `MSG-32: a PUT without an operator credential gets 401` | same | A `PUT` request with a connection token of `a1`, and a `PUT` request without a header, get status 401. |
| `MSG-33: a lifetime above 7 days gets 400` | same | A signed `PUT` request with `ttl_seconds` 604801 gets status 400. |
| `MSG-34: a topic without settings has 24 hours` | same | For a topic without settings, `GET /v1/accounts/a1/topics/alerts` gives `{"ttl_seconds":86400}`. |
| `MSG-37: a GET gives the settings of the topic` | same | After a signed `PUT` with the body `{"ttl_seconds":3600}`, the `GET` gives `{"ttl_seconds":3600}`. |
| `MSG-44: a GET without a connection token gets 401` | same | A `GET` request without an `Authorization` header gets status 401. |

**Acceptance**

```sh
bun test tests/topics.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The settings of the recipient account apply to each message.
- [ ] A `GET` for the settings of another account gets status 403.

### M1-S4-T03 Check the permission to send

- Size: medium
- Depends on: M1-S4-T01
- Implements: MSG-46, MSG-47, MSG-48, MSG-49, MSG-62
- Read: docs/specs/messaging/messaging.md section 4.2 "The channels of a message"; docs/specs/messaging/messaging.md section 4.3 "The publish policy"; docs/specs/messaging/messaging.md section 4.4 "The grants"
- Files: create `src/messaging/permission.ts`; create `tests/permission.test.ts`
- Gives:
  - `SendContext` in `src/messaging/permission.ts`: `interface SendContext { sender: MemberRef; recipient: string; channel: string; topic: string }`
  - `isService` in `src/messaging/permission.ts`: `isService(subject: string, config: Config): boolean`
  - `policyPermits` in `src/messaging/permission.ts`: `policyPermits(config: Config, service: string, account: string, topic: string): boolean`
  - `checkPermission` in `src/messaging/permission.ts`: `checkPermission(ctx: SendContext, grants: Grants, config: Config): Promise<Outcome<void>>`
- Uses:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Grants` in `src/messaging/grants.ts`: `interface Grants { set(account: string, sender: string, state: GrantState): Promise<void>; get(account: string, sender: string): Promise<GrantState | null>; list(account: string): Promise<Grant[]>; permits(account: string, sender: string): Promise<boolean> }` (M1-S4-T01)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)

**Goal.** A client device sends to its own account at any time. It sends to another account only with a grant or a reply, and to a service that the account permits. A service sends only on the channel `service`.

**Steps**
1. Create `src/messaging/permission.ts` with `SendContext`, `isService`, `policyPermits` and `checkPermission`. `isService` is true when a rule of the publish policy names the subject.
2. A publisher is anything that sends a notification on a channel that it has permission to publish to: a service or a client device with the permission of its recipient.
3. `policyPermits` is true when a rule names the service and its account is the account or `*`, and one of its topics is the topic or `*`. An empty policy permits nothing.
4. The channel must be `device`, `service` or `conversation`: `failure("channel", "The channel of the message is not valid.")`. A service sends only on the channel `service`: `failure("service_channel", "A service sends only on the channel service.")`.
5. A device message on the channel `device` needs a recipient that is its own account: `failure("recipient", "A device sends on the channel device only to its own account.")`.
6. A device message on the channel `service` needs a recipient service that the account permits. The account permits a service if the policy has a rule for the service and the account, or if the grant of the account for the service is `replied`. Otherwise the result is `failure("recipient", "The account does not permit the service.")`.
7. A device message on the channel `conversation` needs a grant of the recipient for the account of the sender in the state `granted` or `replied`. A missing grant gives `failure("grant", "The recipient has no grant for the sender.")`, and a revoked grant gives `failure("grant", "The grant of the recipient for the sender is revoked.")`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-46: a service on another channel is refused` | `tests/permission.test.ts` | The service `p1` that sends on the channel `device`, and on the channel `conversation`, gets the reason `service_channel`. |
| `MSG-47: a device sends on the channel device only to its own account` | same | A device of `a1` that sends on the channel `device` to `a2` gets the reason `recipient`, and to `a1` gets a success. |
| `MSG-48: a device sends to a service that the account permits` | same | A device of `a1` that sends on the channel `service` to `p1` gets a success with a rule for `p1` and `a1`, and the reason `recipient` without a rule. |
| `MSG-48: a reply to a service is permitted` | same | With a grant of `a1` for `p1` in the state `replied` and no rule, a device of `a1` that sends to `p1` gets a success. |
| `MSG-49: a device sends to another account only with a grant` | same | A device of `a1` that sends on the channel `conversation` to `a2` gets the reason `grant` without a grant, and a success with a grant in the state `granted` or `replied`. |
| `MSG-62: a revoked grant refuses the message` | same | With the grant of `a2` for `a1` in the state `revoked`, a device of `a1` that sends to `a2` gets the reason `grant`. |
| `MSG-46: a rule must permit the service, the account and the topic` | same | A rule for `p1`, the account `a1` and the topic `alerts` permits the service `p1` for `a1` and `alerts`, and refuses `p1` for `a2` and `p1` for `a1` and `news`. |

**Acceptance**

```sh
bun test tests/permission.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/messaging/permission.ts` reads no session and no group.
- [ ] A subject that the policy does not name opens no session without a device and publishes nothing over HTTP.

### M1-S4-T04 Find the group of a message

- Size: medium
- Depends on: M1-S4-T01, M1-S4-T03
- Implements: MSG-51, MSG-52, MSG-53, MSG-54, MSG-60
- Read: docs/specs/messaging/messaging.md section 4.2 "The channels of a message"; docs/specs/encryption/end-to-end-encryption.md section 4.2 "The kinds of groups"
- Files: create `src/messaging/group-lookup.ts`; change `src/groups/frames.ts`; change `src/server.ts`; create `tests/message-group.test.ts`
- Gives:
  - `findMessageGroup` in `src/messaging/group-lookup.ts`: `findMessageGroup(ctx: SendContext, epoch: number, groups: Groups): Promise<Outcome<Group>>`
  - `groupFrameHandlers` in `src/groups/frames.ts`: `groupFrameHandlers(groups: Groups, events: GroupEvents, grants: Grants, config: Config, limits: RateLimiter, clock: Clock, audit: Audit, metrics: Metrics, keys: IssuerKeys): FrameHandlers`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `FrameHandlers` in `src/session/sessions.ts`: `type FrameHandlers = Record<string, (session: Session, frame: Record<string, unknown>) => void>` (M1-S2-T04)
  - `Grants` in `src/messaging/grants.ts`: `interface Grants { set(account: string, sender: string, state: GrantState): Promise<void>; get(account: string, sender: string): Promise<GrantState | null>; list(account: string): Promise<Grant[]>; permits(account: string, sender: string): Promise<boolean> }` (M1-S4-T01)
  - `Group` in `src/groups/groups.ts`: `interface Group { id: string; kind: GroupKind; accounts: string[]; service: string | null; epoch: number; members: GroupMember[]; broken: boolean; lastEvent: number; createdAt: number }` (M1-S3-T04)
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader { deliverable(member: MemberRef, inFlight: number): Promise<GroupEvent[]> }` (M1-S3-T09)
  - `Groups` in `src/groups/groups.ts`: `interface Groups { create(member: MemberRef, input: GroupInput): Promise<Outcome<Group>>; get(id: string): Promise<Group | undefined>; find(kind: GroupKind, accounts: string[], service: string | null): Promise<Group | undefined>; save(group: Group): Promise<void>; list(): Promise<Group[]> }` (M1-S3-T04)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `SendContext` in `src/messaging/permission.ts`: `interface SendContext { sender: MemberRef; recipient: string; channel: string; topic: string }` (M1-S4-T03)

**Goal.** The gateway finds the group of a message from its channel, its sender and its recipient. The sender must be a member of that group, and the epoch of the message must be the current epoch.

**Steps**
1. Create `src/messaging/group-lookup.ts` with `findMessageGroup`. The group follows from the channel, the sender and the recipient: the `device` group of the recipient account, the `service` group of the account and the service, and the `conversation` group of the two accounts.
2. On the channel `service` the recipient is an account or a service. A message of a device to a service uses the `service` group of the account of the device and the service. A message of a service to an account uses the `service` group of the account and the service.
3. A message without a group gives `failure("group", "There is no group for the channel, the sender and the recipient.")`. A broken group gives `failure("group", "The group of the message is broken.")`.
4. The sender must be a member of the group: `failure("member", "The sender is not a member of the group of the message.")`.
5. The epoch of the message must be the current epoch of the group: `failure("epoch", "The epoch of the message is not the current epoch of its group.")`.
6. Change `src/groups/frames.ts`: the handler of `create_group` checks a `conversation` group against the grants. The recipient account must have a grant for the account of the creator in the state `granted` or `replied`, or the answer is an `error` frame with the code `forbidden`.
7. Change `src/server.ts`: it passes the grants to the handlers of the groups.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-51: the group follows from the channel, the sender and the recipient` | `tests/message-group.test.ts` | For a device of `a1` and the recipient `a1` on `device` the group is the device group of `a1`, for the service `p1` and the recipient `a1` on `service` it is the service group of `a1` and `p1`, and for a device of `a1` and the recipient `a2` on `conversation` it is the conversation group of `a1` and `a2`. |
| `MSG-52: a message without a group gets the reason group` | same | A message on the channel `conversation` from a device of `a1` to `a2` without a conversation group gives the reason `group`. |
| `MSG-53: a sender that is not a member is refused` | same | A device of `a1` that sends on the channel `device` to `a1`, with a device group whose only member is another device of `a1`, gives the reason `member`. |
| `MSG-54: a message of another epoch is refused` | same | A message with the epoch 0 for a group at the epoch 1 gives the reason `epoch`. |
| `MSG-60: a conversation group needs a grant` | same | A `create_group` frame of a device of `a1` for the kind `conversation` and the accounts `["a1","a2"]` gets an `error` frame with the code `forbidden` without a grant, and a `group_created` frame with a grant. |

**Acceptance**

```sh
bun test tests/message-group.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The lookup compares the accounts of a conversation group as a sorted pair.
- [ ] The gateway creates no group for a message: a member creates the group with a commit.

### M1-S4-T05 Create the pending events of a message

- Size: medium
- Depends on: none
- Implements: MSG-10, MSG-14, MSG-15, MSG-16, MSG-17, MSG-18, MSG-61
- Secondary: OPS-14
- Read: docs/specs/messaging/messaging.md section 4.6 "The states of a pending event"; docs/specs/messaging/messaging.md section 4.7 "The queue"; docs/specs/messaging/messaging.md section 4.9 "Sequence numbers"
- Files: create `src/messaging/ids.ts`; create `src/messaging/sequence.ts`; create `src/messaging/messages.ts`; change `src/groups/events.ts`; create `tests/pending-events.test.ts`
- Gives:
  - `newMessageId` in `src/messaging/ids.ts`: `newMessageId(clock: Clock, random: (bytes: number) => Uint8Array): string`
  - `Sequences` in `src/messaging/sequence.ts`: `interface Sequences { next(groupId: string, topic: string): Promise<number> }`
  - `createSequences` in `src/messaging/sequence.ts`: `createSequences(store: Store): Sequences`
  - `MessageRecord` in `src/messaging/messages.ts`: `interface MessageRecord { id: string; groupId: string; sender: MemberRef; recipient: string; channel: string; topic: string; sequence: number; message: string; displayText: string | null; createdAt: number; expiresAt: number }`
  - `Messages` in `src/messaging/messages.ts`: `interface Messages { add(record: MessageRecord): Promise<void>; get(id: string): Promise<MessageRecord | undefined>; ofGroup(groupId: string): Promise<MessageRecord[]>; sweep(): Promise<MessageRecord[]> }`
  - `createMessages` in `src/messaging/messages.ts`: `createMessages(store: Store, metrics: Metrics): Messages`
  - `enqueueMessage` in `src/messaging/messages.ts`: `enqueueMessage(events: GroupEvents, group: Group, record: MessageRecord): Promise<number>`
  - `MessageRef` in `src/groups/events.ts`: `interface MessageRef { id: string; topic: string; sequence: number }`
  - `GroupEvent` in `src/groups/events.ts`: `interface GroupEvent { groupId: string; number: number; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; message: MessageRef | null; createdAt: number; expiresAt: number; confirmedAt: number | null }`
  - `NewGroupEvent` in `src/groups/events.ts`: `interface NewGroupEvent { groupId: string; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; message: MessageRef | null; expiresAt: number }`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Group` in `src/groups/groups.ts`: `interface Group { id: string; kind: GroupKind; accounts: string[]; service: string | null; epoch: number; members: GroupMember[]; broken: boolean; lastEvent: number; createdAt: number }` (M1-S3-T04)
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader { deliverable(member: MemberRef, inFlight: number): Promise<GroupEvent[]> }` (M1-S3-T09)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** Each accepted message gets an identifier of version 7 and the next sequence number of its group and topic. It gets one pending event for each member of the group.

**Steps**
1. Create `src/messaging/ids.ts` with `newMessageId`. The identifier is a UUID of version 7: 48 bits of the time in milliseconds, the version, 12 random bits, the variant and 62 random bits.
2. Create `src/messaging/sequence.ts` with `Sequences` and `createSequences`. The numbers of a group and topic start at 1 and increase by 1 for each accepted message. The records are in the collection `sequences` with the key of the group and the topic.
3. Create `src/messaging/messages.ts` with `MessageRecord`, `Messages`, `createMessages` and `enqueueMessage`. The records are in the collection `messages` with the identifier as key, and the `message` field is the base64url of the application message.
4. Change `src/groups/events.ts`: an event of the kind `message` carries the identifier, the topic and the sequence number of its message in the field `message`.
5. `enqueueMessage` adds one pending event of the kind `message` for each member of the group, with the sender, the application message and the expiry time of the message. It gives the number of pending events.
6. `sweep` of the messages removes the pending events and the records of the messages that expired and gives the expired messages. The metric `messages_expired_total` increases with the number of pending events that expired. A member that joins the group after the gateway accepts a message gets no pending event for it.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-10 MSG-61: each message gets an identifier of version 7` | `tests/pending-events.test.ts` | Two messages get different identifiers that match the pattern of a UUID of version 7, and the time of the second is not before the time of the first. |
| `MSG-14: the sequence numbers of a group and topic increase by one` | same | The first message of a group and topic gets the sequence 1, the second gets 2, and the first message of another topic gets 1. |
| `MSG-15: each member of the group gets a pending event` | same | A message in a group with two members creates two pending events with the same `messageId` and the same `sequence`. |
| `MSG-16: a member that joins later gets no pending event` | same | A message accepted before a commit that adds a member creates no pending event for the new member, and `pending` gives an empty list for it. |
| `MSG-17: the event carries the fields of the message` | same | The pending event has the `messageId`, the `sender`, the `topic`, the `sequence`, the `payload` and the `expiresAt` of the message. |
| `MSG-17: a pending event stays until the receipt or the expiry` | same | After `sweep` before the expiry time the pending event is still there, and after a receipt it is gone. |
| `MSG-18: an expired message removes its pending events` | same | With a manual clock, after the expiry time `sweep` removes the two pending events and the record of the message and gives the message, and the metric `messages_expired_total` is 2. |
| `OPS-14: a group with a pending event survives a restart` | same | After a commit that adds a second member and a message in the group, a gateway that starts again on the same data directory has the group at epoch 1 with two members and one pending event for each member. |

**Acceptance**

```sh
bun test tests/pending-events.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The record of a message holds the application message in base64url and no decoded form.
- [ ] A sequence number is never given twice for a group and topic.

### M1-S4-T06 Check a message before the gateway accepts it

- Size: medium
- Depends on: M1-S4-T02, M1-S4-T03, M1-S4-T04, M1-S4-T05
- Implements: MSG-3, MSG-4, MSG-5, MSG-7, MSG-8, MSG-35, MSG-36, MSG-45
- Read: docs/specs/messaging/messaging.md section 4.1 "The message"; docs/specs/messaging/messaging.md section 4.2 "The channels of a message"; docs/specs/messaging/messaging.md section 4.3 "The publish policy"
- Files: create `src/messaging/publish.ts`; create `tests/publish.test.ts`
- Gives:
  - `PublishInput` in `src/messaging/publish.ts`: `interface PublishInput { to: string; channel: string; topic: string; message: string; idempotencyKey: string; ttlSeconds?: number; displayText?: string; epoch: number; requestId?: string }`
  - `AcceptedMessage` in `src/messaging/publish.ts`: `interface AcceptedMessage { id: string; sequence: number; expiresAt: number; groupId: string }`
  - `PublishDeps` in `src/messaging/publish.ts`: `interface PublishDeps { config: Config; clock: Clock; grants: Grants; topics: Topics; groups: Groups; messages: Messages; sequences: Sequences; events: GroupEvents; revocations: Revocations; metrics: Metrics; audit: Audit; random: (bytes: number) => Uint8Array }`
  - `Publisher` in `src/messaging/publish.ts`: `interface Publisher { send(sender: MemberRef, input: PublishInput): Promise<Outcome<AcceptedMessage>> }`
  - `createPublisher` in `src/messaging/publish.ts`: `createPublisher(deps: PublishDeps): Publisher`
  - `acceptMessage` in `src/messaging/publish.ts`: `acceptMessage(sender: MemberRef, input: PublishInput, deps: PublishDeps): Promise<Outcome<AcceptedMessage>>`
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number`
- Uses:
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Grants` in `src/messaging/grants.ts`: `interface Grants { set(account: string, sender: string, state: GrantState): Promise<void>; get(account: string, sender: string): Promise<GrantState | null>; list(account: string): Promise<Grant[]>; permits(account: string, sender: string): Promise<boolean> }` (M1-S4-T01)
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader { deliverable(member: MemberRef, inFlight: number): Promise<GroupEvent[]> }` (M1-S3-T09)
  - `Groups` in `src/groups/groups.ts`: `interface Groups { create(member: MemberRef, input: GroupInput): Promise<Outcome<Group>>; get(id: string): Promise<Group | undefined>; find(kind: GroupKind, accounts: string[], service: string | null): Promise<Group | undefined>; save(group: Group): Promise<void>; list(): Promise<Group[]> }` (M1-S3-T04)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `Messages` in `src/messaging/messages.ts`: `interface Messages { add(record: MessageRecord): Promise<void>; get(id: string): Promise<MessageRecord | undefined>; ofGroup(groupId: string): Promise<MessageRecord[]>; sweep(): Promise<MessageRecord[]> }` (M1-S4-T05)
  - `Metrics` in `src/ops/metrics.ts`: `interface Metrics { add(name: string, labels?: Record<string, string>, value?: number): void; set(name: string, labels?: Record<string, string>, value?: number): void; text(): string }` (M1-S1-T11)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Sequences` in `src/messaging/sequence.ts`: `interface Sequences { next(groupId: string, topic: string): Promise<number> }` (M1-S4-T05)
  - `Topics` in `src/messaging/topics.ts`: `interface Topics { set(account: string, topic: string, ttlSeconds: number): Promise<Outcome<TopicSettings>>; get(account: string, topic: string): Promise<TopicSettings>; lifetime(account: string, topic: string, ttlSeconds?: number): Promise<number> }` (M1-S4-T02)

**Goal.** The gateway checks the format, the channel, the policy, the lifetime, the device of the recipient and the group of a message. An accepted message gets its identifier, its sequence number and its pending events.

**Steps**
1. Create `src/messaging/publish.ts` with `PublishInput`, `AcceptedMessage`, `PublishDeps`, `Publisher`, `createPublisher`, `acceptMessage` and `publishStatus`. The checks run in this order: format, channel, policy of a service, lifetime, device of the recipient, group, epoch.
2. The format check: the recipient must match its pattern, the topic must match `[a-z0-9][a-z0-9._-]{0,63}`, and the idempotency key must have 1 to 128 printable characters. The failures are `failure("to", "The recipient identifier is not valid.")`, `failure("topic", "The topic is not valid.")` and `failure("idempotency_key", "The idempotency key is not valid.")`.
3. The channel must be `device`, `service` or `conversation`: `failure("channel", "The channel of the message is not valid.")`. A service on another channel gets `failure("service_channel", "A service sends only on the channel service.")`. A service needs a rule of the publish policy for the service, the account and the topic: `failure("policy", "No rule of the publish policy permits the service.")`.
4. The time to live must not exceed the lifetime of the topic: `failure("ttl", "The time to live is longer than the lifetime of the topic.")`. A recipient that is an account must have a registered device: `failure("no_device", "The recipient has no registered device.")`. A recipient that is a service needs no registered device.
5. The lifetime of the message is the lifetime of the topic of the recipient account, or the shorter time to live of the sender. The group lookup gives its own failure.
6. `publishStatus` gives 400 for the format, the channel and the lifetime, 403 for the service channel, the policy and the member, 404 for a recipient without a device, and 409 for the group and the epoch.
7. An accepted message gets the next sequence number, the identifier, the expiry time, its record and its pending events. The metric `messages_published_total` increases.
8. A rejected message writes the audit event `publish_rejected` with the reason as its result.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-3: a service without a rule gets the reason policy` | `tests/publish.test.ts` | With a rule for `p1` and the account `a1`, a message of `p1` to `a2` gives the reason `policy`, and `publishStatus("policy")` gives 403. |
| `MSG-4: an empty publish policy refuses every service` | same | With an empty publish policy, a message of `p1` to `a1` gives the reason `policy`. |
| `MSG-5: an invalid recipient or topic gets its reason` | same | The recipient `a b` gives the reason `to`, the topic `Alerts` gives the reason `topic`, and `publishStatus` gives 400 for both reasons. |
| `MSG-7: a time to live above the lifetime of the topic gets the reason ttl` | same | With the lifetime 86400 for the topic, a message with `ttl_seconds` 86401 gives the reason `ttl`, and `publishStatus("ttl")` gives 400. |
| `MSG-8: a recipient without a device gets the reason no_device` | same | A message to the account `a9` without a device gives the reason `no_device`, and `publishStatus("no_device")` gives 404. |
| `MSG-35: a message without a time to live expires after the lifetime of the topic` | same | With the lifetime 86400 for the topic, a message without a time to live has an expiry time 86400 seconds after its creation. |
| `MSG-36: a message with a shorter time to live expires after that time` | same | With the lifetime 86400 for the topic, a message with 3600 seconds expires after 3600 seconds, and a message with 172800 seconds expires after 86400 seconds. |
| `MSG-45: a channel that is not permitted gets the reason channel` | same | A message with the channel `sms` gives the reason `channel`, and `publishStatus("channel")` gives 400. |

**Acceptance**

```sh
bun test tests/publish.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `acceptMessage` takes the sender from its parameter and reads no session and no request.
- [ ] A rejected message creates no record and no pending event.

**Out of scope.** The route of the messages and the permission of a device. The card M1-S4-T06b has them. The publish frame of a member. The card M1-S4-T11 has it.

### M1-S4-T06b Add the publish route and the permission check

- Size: medium
- Depends on: M1-S4-T06, M1-S4-T03
- Implements: MSG-1, MSG-2, MSG-9, MSG-50
- Secondary: MSG-3, MSG-5, MSG-7, MSG-8, MSG-45, MSG-46
- Read: docs/specs/messaging/messaging.md section 4.2 "The channels of a message"; docs/specs/messaging/messaging.md section 4.3 "The publish policy"; docs/specs/messaging/messaging.md section 4.12 "The answers to a member"
- Files: change `src/messaging/publish.ts`; change `src/messaging/routes.ts`; change `src/server.ts`; create `tests/publish-policy.test.ts`
- Gives:
  - `messageRoutes` in `src/messaging/routes.ts`: `messageRoutes(publisher: Publisher, deps: AuthDeps, keyPackages: KeyPackages): Route[]`
- Uses:
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `authStatus` in `src/auth/request.ts`: `authStatus(reason: string): 401 | 403` (M1-S1-T08)
  - `checkPermission` in `src/messaging/permission.ts`: `checkPermission(ctx: SendContext, grants: Grants, config: Config): Promise<Outcome<void>>` (M1-S4-T03)
  - `KeyPackages` in `src/mls/key-packages.ts`: `interface KeyPackages extends KeyPackagePool, KeyPackageDirectory { available(member: MemberRef): Promise<StoredKeyPackage[]> }` (M1-S3-T02)
  - `Publisher` in `src/messaging/publish.ts`: `interface Publisher { send(sender: MemberRef, input: PublishInput): Promise<Outcome<AcceptedMessage>> }` (M1-S4-T06)
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number` (M1-S4-T06)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)

**Goal.** A sender sends a publish request to the path `/v1/messages`. The gateway takes the sender from the connection token and checks the permission of a device. It answers 202 or the status of the failed check.

**Steps**
1. Change `src/messaging/publish.ts`: a device sender needs the permission of `checkPermission` after the device of the recipient and before the group lookup: `failure("permission", "The sender has no permission for the recipient.")`. `publishStatus` gives 403 for that reason.
2. Change `src/messaging/routes.ts`: add `messageRoutes`. The route `POST /v1/messages` authenticates the request and takes the sender from the connection token.
3. A subject that a rule of the publish policy names is the service member. Any other subject is an account, and the sender is the client device of the account whose key package has the signature key of the `jkt` claim of the token. A token whose `jkt` names no device of its account gets status 403.
4. The route calls the publisher and answers status 202 with the keys `message_id` and `sequence`. A failure gives the status of `publishStatus`, and a failed check of the request gives the status of `authStatus`.
5. Change `src/server.ts`: it creates the publisher and adds the route of the messages.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-1 MSG-9: a valid publish request gets 202` | `tests/publish-policy.test.ts` | With a rule for `p1`, `a1` and the topic `alerts`, a `POST` request to `/v1/messages` from the service `p1` to `a1` on the channel `service` gets status 202 and a body with the keys `message_id` and `sequence` set to 1. |
| `MSG-1: another path or method is refused` | same | A `POST` request to `/v1/message` gets status 404, and a `GET` request to `/v1/messages` gets status 405. |
| `MSG-2: a publish request without a token gets 401` | same | A `POST` request without an `Authorization` header gets status 401. |
| `MSG-3: a service without a rule gets 403` | same | With a rule for `p1` and the account `a1`, a request of `p1` to `a2` gets status 403. |
| `MSG-50: a member without permission gets 403` | same | A publish request with a token of the account `a1` and a device of `a1` to `a2` on the channel `conversation` without a grant gets status 403, and with a grant of `a2` for `a1` and a conversation group it gets status 202. A token whose `jkt` names no device of `a1` gets status 403. |
| `MSG-5 MSG-7 MSG-8 MSG-45: each failed check of a request gives its status` | same | A request with the recipient `a b`, with the topic `Alerts`, with `ttl_seconds` 86401 or with the channel `sms` gets status 400, and a request to the account `a9` without a device gets status 404. |
| `MSG-46: a service on another channel gets 403` | same | With a rule for `p1`, `a1` and the topic `alerts`, a `POST` request of the service `p1` to `a1` with the channel `device` gets status 403, and the same request with the channel `conversation` gets status 403. |

**Acceptance**

```sh
bun test tests/publish-policy.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The route of the messages takes the sender from the connection token and from no field of the body.
- [ ] The audit event `publish_rejected` carries the reason of the refusal.

### M1-S4-T07 Keep the idempotency keys

- Size: medium
- Depends on: M1-S4-T06
- Implements: MSG-11, MSG-12, MSG-13
- Read: docs/specs/messaging/messaging.md section 4.11 "Idempotency"
- Files: create `src/messaging/idempotency.ts`; change `src/messaging/publish.ts`; change `src/server.ts`; create `tests/idempotency.test.ts`
- Gives:
  - `IdempotencyRecord` in `src/messaging/idempotency.ts`: `interface IdempotencyRecord { messageId: string; digest: string; createdAt: number }`
  - `IdempotencyKeys` in `src/messaging/idempotency.ts`: `interface IdempotencyKeys { find(senderKey: string, key: string): Promise<IdempotencyRecord | undefined>; save(senderKey: string, key: string, messageId: string, digest: string): Promise<void>; sweep(): Promise<void> }`
  - `createIdempotencyKeys` in `src/messaging/idempotency.ts`: `createIdempotencyKeys(store: Store, clock: Clock, ttlSeconds: number): IdempotencyKeys`
  - `PublishExtras` in `src/messaging/publish.ts`: `interface PublishExtras { idempotency: IdempotencyKeys }`
  - `createPublisher` in `src/messaging/publish.ts`: `createPublisher(deps: PublishDeps, extras: PublishExtras): Publisher`
  - `acceptMessage` in `src/messaging/publish.ts`: `acceptMessage(sender: MemberRef, input: PublishInput, deps: PublishDeps, extras: PublishExtras): Promise<Outcome<AcceptedMessage>>`
- Uses:
  - `AcceptedMessage` in `src/messaging/publish.ts`: `interface AcceptedMessage { id: string; sequence: number; expiresAt: number; groupId: string }` (M1-S4-T06)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `PublishDeps` in `src/messaging/publish.ts`: `interface PublishDeps { config: Config; clock: Clock; grants: Grants; topics: Topics; groups: Groups; messages: Messages; sequences: Sequences; events: GroupEvents; revocations: Revocations; metrics: Metrics; audit: Audit; random: (bytes: number) => Uint8Array }` (M1-S4-T06)
  - `Publisher` in `src/messaging/publish.ts`: `interface Publisher { send(sender: MemberRef, input: PublishInput): Promise<Outcome<AcceptedMessage>> }` (M1-S4-T06)
  - `PublishInput` in `src/messaging/publish.ts`: `interface PublishInput { to: string; channel: string; topic: string; message: string; idempotencyKey: string; ttlSeconds?: number; displayText?: string; epoch: number; requestId?: string }` (M1-S4-T06)
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number` (M1-S4-T06)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** A sender that repeats a message after a network error gets the first message again. The same key with another message is a conflict, and a key is kept for 1 hour.

**Steps**
1. Create `src/messaging/idempotency.ts` with `IdempotencyRecord`, `IdempotencyKeys` and `createIdempotencyKeys`. The records are in the collection `idempotency` with the key of the sender and the idempotency key, and the sender key is the account or the publisher of the sender.
2. The record holds the identifier of the first message and the SHA-256 hash of its application message. `sweep` removes the records that are older than `IDEMPOTENCY_TTL_SECONDS`.
3. Change `src/messaging/publish.ts`: `acceptMessage` takes the extras, and before the group lookup it looks the idempotency key up. A known key with the same hash gives the first message identifier and its sequence number.
4. A known key with another hash gives `failure("idempotency", "The idempotency key was used with another message.")`, and `publishStatus` gives 409 for that reason. After an accepted message, `acceptMessage` saves the key with the identifier and the hash.
5. Change `src/server.ts`: it creates the idempotency keys, passes them to the publisher and adds `idempotency.sweep()` to the sweep of the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-11: the same key with the same message gives the first identifier` | `tests/idempotency.test.ts` | Two publish requests with the same idempotency key and the same message give the same `message_id` and the same `sequence`, and the group has one pending event for each member. |
| `MSG-12: the same key with another message gets 409` | same | A second request with the same idempotency key and another message gets status 409. |
| `MSG-13: a key is kept for 1 hour` | same | With a manual clock, a repeat after 59 minutes gives the first identifier, and after 61 minutes and the sweep of the gateway the key is gone and the message is accepted again with a new identifier. |

**Acceptance**

```sh
bun test tests/idempotency.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A repeated message creates no second record and no second pending event.
- [ ] The hash covers the application message only.

### M1-S4-T08 Deliver the events and handle the receipts

- Size: medium
- Depends on: M1-S4-T05
- Implements: ENC-66, MSG-20, MSG-21, MSG-22, MSG-23, MSG-24, MSG-25, MSG-26
- Read: docs/specs/messaging/messaging.md section 4.8 "Delivery and receipts"; docs/specs/encryption/end-to-end-encryption.md section 4.6 "The order of the group events"
- Files: change `src/groups/events.ts`; change `src/messaging/messages.ts`; change `src/groups/delivery.ts`; change `src/server.ts`; create `tests/delivery.test.ts`
- Gives:
  - `Messages` in `src/messaging/messages.ts`: `interface Messages { add(record: MessageRecord): Promise<void>; get(id: string): Promise<MessageRecord | undefined>; ofGroup(groupId: string): Promise<MessageRecord[]>; remove(id: string): Promise<void>; sweep(): Promise<MessageRecord[]> }`
  - `GroupEvent` in `src/groups/events.ts`: `interface GroupEvent { groupId: string; number: number; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; message: MessageRef | null; createdAt: number; expiresAt: number; sentAt: number | null; confirmedAt: number | null }`
  - `GroupEventWriter` in `src/groups/events.ts`: `interface GroupEventWriter { append(event: NewGroupEvent): Promise<void>; confirm(gid: string, n: number, member: MemberRef): Promise<boolean>; markSent(gid: string, n: number, member: MemberRef): Promise<void>; removeMember(member: MemberRef, gid?: string): Promise<void> }`
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader { deliverable(member: MemberRef, inFlight: number, clock: Clock, timeoutSeconds: number): Promise<GroupEvent[]> }`
  - `deliverGroupEvents` in `src/groups/delivery.ts`: `deliverGroupEvents(events: GroupEvents, sessions: Sessions, member: MemberRef, inFlight: number, clock: Clock): Promise<number>`
  - `createGroupEvents` in `src/groups/events.ts`: `createGroupEvents(store: Store, clock: Clock, messages: Messages): GroupEvents`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `GroupEventReader` in `src/groups/events.ts`: `interface GroupEventReader { pending(member: MemberRef): Promise<GroupEvent[]>; ofGroup(groupId: string): Promise<GroupEvent[]> }` (M1-S3-T08)
  - `MemberRef` in `src/session/sessions.ts`: `type MemberRef = { kind: "device"; account: string; deviceId: string } | { kind: "service"; service: string }` (M1-S2-T04)
  - `MessageRecord` in `src/messaging/messages.ts`: `interface MessageRecord { id: string; groupId: string; sender: MemberRef; recipient: string; channel: string; topic: string; sequence: number; message: string; displayText: string | null; createdAt: number; expiresAt: number }` (M1-S4-T05)
  - `MessageRef` in `src/groups/events.ts`: `interface MessageRef { id: string; topic: string; sequence: number }` (M1-S4-T05)
  - `NewGroupEvent` in `src/groups/events.ts`: `interface NewGroupEvent { groupId: string; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; message: MessageRef | null; expiresAt: number }` (M1-S4-T05)
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }` (M1-S2-T04)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** A member receives the pending events on its session in the order of their numbers, at most 32 without a receipt. A receipt removes the event from the queue, and an event without a receipt is sent again.

**Steps**
1. Change `src/groups/events.ts`: an event keeps the time of its last sending in `sentAt`, and `markSent` sets it. `deliverable` gives an event again when its `sentAt` is more than `timeoutSeconds` old.
2. `confirm` removes the pending event of the member for the group and the number, and gives false for an event that is not in the queue. When no pending event of a message is left, the gateway removes the record of the message.
3. Change `src/groups/delivery.ts`: the `event` frame of a message has the keys `group_id`, `number`, `kind`, `epoch`, `sender`, `message_id`, `topic`, `sequence`, `message` and `expires_at`. The frame of a commit or a welcome has the keys `group_id`, `number`, `kind`, `epoch`, `sender` and `payload`.
4. The events of a member go out in the order of the event numbers of each group. The gateway sends at most `EVENTS_IN_FLIGHT` events without a receipt on one session, and it counts the events in flight for each session.
5. The handler of the frame `receipt` reads the fields `group_id` and `number` and confirms the event. A receipt for an event that is not in the queue is ignored, and the session stays open.
6. After a receipt, the gateway delivers the next events of the member. The metric `messages_delivered_total` increases with each receipt for a message, and the gauge `queue_pending` is the number of pending events.
7. Change `src/server.ts`: it passes the number of events in flight of the session to the delivery.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-20: the events of a member go out in the order of their numbers` | `tests/delivery.test.ts` | A member with two pending events of one group receives the event 1 before the event 2. |
| `MSG-21: the event frame carries the keys of a message, a commit and a welcome` | same | The `event` frame of a message has the keys `group_id`, `number`, `kind`, `epoch`, `sender`, `message_id`, `topic`, `sequence`, `message` and `expires_at`, and the `event` frame of a commit and of a welcome has the keys `group_id`, `number`, `kind`, `epoch`, `sender` and `payload`. |
| `MSG-22: at most 32 events are in flight` | same | With `EVENTS_IN_FLIGHT` set to 2, a member with three pending events receives two events, and the third after the receipt for the first. |
| `MSG-23 MSG-24: a receipt removes the pending event` | same | After the member sends a `receipt` frame with the number 1, the pending event 1 is gone and the event 2 arrives. |
| `MSG-25: an event without a receipt is sent again after 30 seconds` | same | With a manual clock, an event that was sent and has no receipt is sent again after the clock advances 30 seconds and the gateway sweeps. |
| `MSG-26: a receipt for an event that is not in the queue is ignored` | same | A receipt for the number 9 of a group with two events is ignored, the session stays open and the two events are still pending. |
| `ENC-66: the record goes with the last pending event` | same | After the receipt for the last pending event of a message, `get` gives `undefined` for the identifier of the message. |

**Acceptance**

```sh
bun test tests/delivery.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A member can receive one event more than one time, and the gateway sends no copy of an event that it has not sent.
- [ ] The number of events in flight is counted for each session and not for each member.

### M1-S4-T09 Request a push and refuse a revoked account

- Size: medium
- Depends on: M1-S4-T06, M1-S4-T07, M1-S4-T08
- Implements: MSG-19, MSG-27, MSG-28, MSG-59, CON-27, SEC-27
- Read: docs/specs/messaging/messaging.md section 4.10 "Push fallback"; docs/specs/security/security-controls.md section 4.5 "Revocation of an account"
- Files: create `src/messaging/push-requests.ts`; change `src/messaging/publish.ts`; change `src/groups/events.ts`; change `src/server.ts`; create `tests/push-fallback.test.ts`
- Gives:
  - `PushRequests` in `src/messaging/push-requests.ts`: `interface PushRequests { request(device: Device, message: MessageRecord): void; cancel(messageId: string): void }`
  - `PublishExtras` in `src/messaging/publish.ts`: `interface PublishExtras { idempotency: IdempotencyKeys; push: PushRequests; sessions: Sessions; devices: DeviceReader }`
  - `GroupEventWriter` in `src/groups/events.ts`: `interface GroupEventWriter { append(event: NewGroupEvent): Promise<void>; confirm(gid: string, n: number, member: MemberRef): Promise<boolean>; markSent(gid: string, n: number, member: MemberRef): Promise<void>; removeMember(member: MemberRef, gid?: string): Promise<void>; sweep(): Promise<void> }`
  - `createGroupEvents` in `src/groups/events.ts`: `createGroupEvents(store: Store, clock: Clock, messages: Messages, push: PushRequests, devices: DeviceReader, sessions: Sessions): GroupEvents`
- Uses:
  - `acceptMessage` in `src/messaging/publish.ts`: `acceptMessage(sender: MemberRef, input: PublishInput, deps: PublishDeps, extras: PublishExtras): Promise<Outcome<AcceptedMessage>>` (M1-S4-T07)
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Device` in `src/devices/devices.ts`: `interface Device { account: string; deviceId: string; platform: "apns" | "fcm" | "webpush" | "none"; token: string; kind: "client" | "notifier"; registeredAt: number; lastSeenAt: number }` (M1-S2-T01)
  - `DeviceReader` in `src/devices/devices.ts`: `interface DeviceReader { get(account: string, deviceId: string): Promise<Device | undefined>; list(account: string): Promise<Device[]>; byToken(token: string): Promise<Device | undefined> }` (M1-S2-T01)
  - `GroupEvents` in `src/groups/events.ts`: `interface GroupEvents extends GroupEventWriter, GroupEventReader { deliverable(member: MemberRef, inFlight: number, clock: Clock, timeoutSeconds: number): Promise<GroupEvent[]> }` (M1-S4-T08)
  - `IdempotencyKeys` in `src/messaging/idempotency.ts`: `interface IdempotencyKeys { find(senderKey: string, key: string): Promise<IdempotencyRecord | undefined>; save(senderKey: string, key: string, messageId: string, digest: string): Promise<void>; sweep(): Promise<void> }` (M1-S4-T07)
  - `MessageRecord` in `src/messaging/messages.ts`: `interface MessageRecord { id: string; groupId: string; sender: MemberRef; recipient: string; channel: string; topic: string; sequence: number; message: string; displayText: string | null; createdAt: number; expiresAt: number }` (M1-S4-T05)
  - `Messages` in `src/messaging/messages.ts`: `interface Messages { add(record: MessageRecord): Promise<void>; get(id: string): Promise<MessageRecord | undefined>; ofGroup(groupId: string): Promise<MessageRecord[]>; remove(id: string): Promise<void>; sweep(): Promise<MessageRecord[]> }` (M1-S4-T08)
  - `NewGroupEvent` in `src/groups/events.ts`: `interface NewGroupEvent { groupId: string; member: MemberRef; kind: "commit" | "welcome" | "message"; epoch: number; sender: MemberRef | null; payload: string; message: MessageRef | null; expiresAt: number }` (M1-S4-T05)
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number` (M1-S4-T06)
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }` (M1-S2-T04)
  - `Store` in `src/store/store.ts`: `interface Store { put<T>(collection: string, key: string, value: T): Promise<void>; get<T>(collection: string, key: string): Promise<T | undefined>; list<T>(collection: string): Promise<T[]>; delete(collection: string, key: string): Promise<void>; close(): Promise<void> }` (M1-S1-T04)

**Goal.** A device without a session gets a push request for each new message, and a message whose receipt is missing gets one too. A revoked account neither sends nor receives a message.

**Steps**
1. Create `src/messaging/push-requests.ts` with `PushRequests`. The composition root passes an implementation that records the requests and sends nothing until the push module of the next sprint replaces it.
2. Change `src/messaging/publish.ts`: `acceptMessage` refuses a message from a revoked account and a message for a revoked account: `failure("revoked", "The account of the message is revoked.")`. `publishStatus` gives 403 for that reason.
3. For each new message, `acceptMessage` requests a push notification for every device of the recipient without an open session. An accepted message between two accounts sets the grant of the recipient for the sender to `replied`.
4. A message that expires gets no push notification. The sweep of the gateway removes the pending events of the expired messages and calls `push.cancel` for each of them before it runs the sweep of the events.
5. Change `src/groups/events.ts`: `sweep` requests a push notification for a message whose receipt does not arrive in `RECEIPT_TIMEOUT_SECONDS`. The request is made one time for each message and device.
6. When a session closes, the pending events of its member stay in the queue, and the member receives them on its next session.
7. Change `src/server.ts`: it passes the push requests, the sessions and the devices to the publisher, and the messages, the push requests, the sessions and the devices to the events. Its sweep calls `messages.sweep()`, cancels the push requests of the expired messages and then calls `events.sweep()`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-27: a device without a session gets a push request` | `tests/push-fallback.test.ts` | A message to an account with two devices, one with an open session and one without, makes one push request, and the `deviceId` of that request is the device without a session. |
| `MSG-19: an expired message makes no push request` | same | With a manual clock, a message with a time to live of 1 second to a device without a session makes one push request, and after the clock advances 2 seconds and the gateway sweeps, the list of requests has the length 0 and the pending events are gone. |
| `MSG-28: a missing receipt makes a push request` | same | With a manual clock, a message whose receipt does not arrive in 30 seconds makes one push request for the device of the session after the gateway sweeps. |
| `CON-27: the pending events stay when the session closes` | same | After the session of a member closes, `pending` still gives its events, and a new session of the member receives them. |
| `SEC-27: a message from or for a revoked account gets 403` | same | A publish request of a revoked service gets status 403, and a publish request to a revoked account gets status 403. |
| `MSG-59: an accepted message sets the grant to replied` | same | After a message from a device of `a1` to `a2`, the grant of `a2` for `a1` has the state `replied` and `permits` is true. |

**Acceptance**

```sh
bun test tests/push-fallback.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The push request carries the device and the message record, and no content of the message.
- [ ] A notifier gets a push request, and a client device with the platform `none` gets none.

### M1-S4-T10 Limit the rate of sending

- Size: small
- Depends on: M1-S4-T06, M1-S4-T06b, M1-S4-T07, M1-S4-T09
- Implements: MSG-29, MSG-30
- Read: docs/specs/messaging/messaging.md section 4.1 "The message"; docs/specs/security/security-controls.md section 4.4 "Rate limits"
- Files: change `src/messaging/publish.ts`; change `src/messaging/routes.ts`; change `src/server.ts`; create `tests/publish-limits.test.ts`
- Gives:
  - `PublishExtras` in `src/messaging/publish.ts`: `interface PublishExtras { idempotency: IdempotencyKeys; push: PushRequests; sessions: Sessions; devices: DeviceReader; limits: RateLimiter }`
  - `messageRoutes` in `src/messaging/routes.ts`: `messageRoutes(publisher: Publisher, deps: AuthDeps, keyPackages: KeyPackages, limits: RateLimiter, audit: Audit): Route[]`
- Uses:
  - `acceptMessage` in `src/messaging/publish.ts`: `acceptMessage(sender: MemberRef, input: PublishInput, deps: PublishDeps, extras: PublishExtras): Promise<Outcome<AcceptedMessage>>` (M1-S4-T07)
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `AuthDeps` in `src/auth/request.ts`: `interface AuthDeps { config: Config; keys: IssuerKeys; clock: Clock; nonces: NonceStore; revocations: Revocations }` (M1-S1-T10)
  - `DeviceReader` in `src/devices/devices.ts`: `interface DeviceReader { get(account: string, deviceId: string): Promise<Device | undefined>; list(account: string): Promise<Device[]>; byToken(token: string): Promise<Device | undefined> }` (M1-S2-T01)
  - `IdempotencyKeys` in `src/messaging/idempotency.ts`: `interface IdempotencyKeys { find(senderKey: string, key: string): Promise<IdempotencyRecord | undefined>; save(senderKey: string, key: string, messageId: string, digest: string): Promise<void>; sweep(): Promise<void> }` (M1-S4-T07)
  - `KeyPackages` in `src/mls/key-packages.ts`: `interface KeyPackages extends KeyPackagePool, KeyPackageDirectory { available(member: MemberRef): Promise<StoredKeyPackage[]> }` (M1-S3-T02)
  - `Publisher` in `src/messaging/publish.ts`: `interface Publisher { send(sender: MemberRef, input: PublishInput): Promise<Outcome<AcceptedMessage>> }` (M1-S4-T06)
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number` (M1-S4-T06)
  - `PushRequests` in `src/messaging/push-requests.ts`: `interface PushRequests { request(device: Device, message: MessageRecord): void; cancel(messageId: string): void }` (M1-S4-T09)
  - `RateLimiter` in `src/session/limits.ts`: `interface RateLimiter { allow(bucket: string, limit: number, windowSeconds: number): { allowed: boolean; retryAfter: number }; sweep(): void }` (M1-S2-T03)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Sessions` in `src/session/sessions.ts`: `interface Sessions extends SessionReader { open(socket: Socket): void; message(socket: Socket, data: string | Uint8Array): void; closed(socket: Socket): void; send(member: MemberRef, frame: unknown): boolean; close(member: MemberRef, code: number): void; closeAll(code: number): void; sweep(): void }` (M1-S2-T04)

**Goal.** The gateway refuses a publish request when its sender sends more than 120 publish requests per minute. It refuses a message when its recipient account receives more than 600 messages per minute.

**Steps**
1. Change `src/messaging/routes.ts`: `messageRoutes` takes the limit module and the audit function. The bucket of the limit is the sender member of the token, the service or the client device, so the devices of one account do not share it. A request above `PUBLISH_REQUESTS_PER_MINUTE_PER_SENDER` in one minute gets `failure("rate", "The sender exceeds the limit of publish requests per minute.")`.
2. The limit of the sender counts the publish requests over HTTP only. A `publish` frame is limited by the frames of its session.
3. Change `src/messaging/publish.ts`: `acceptMessage` refuses a message when the recipient account receives more than `MESSAGES_PER_MINUTE_PER_ACCOUNT` messages per minute: `failure("rate", "The recipient exceeds the limit of messages per minute.")`.
4. `publishStatus` gives 429 for that reason. The route answers status 429 for both limits and writes the audit event `rate_limited` with the subject, the address and the result `429`.
5. Change `src/server.ts`: it passes the limit module and the audit function to the route of the messages and the limit module to the publisher.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-29: the 121st publish request of a sender in a minute gets 429` | `tests/publish-limits.test.ts` | With a manual clock, 120 publish requests of a service in one minute are accepted and the next one gets status 429 with the header `Retry-After`. |
| `MSG-29: the limit of the sender counts publish requests only` | same | With `PUBLISH_REQUESTS_PER_MINUTE_PER_SENDER` set to 1, a second `publish` frame of a member on its session gets a `published` frame, and the second publish request of the same member over HTTP gets status 429. |
| `MSG-29: the devices of one account do not share the limit` | same | With `PUBLISH_REQUESTS_PER_MINUTE_PER_SENDER` set to 1, a publish request of the device `d1` of `a1` gets status 202, and a publish request of the device `d2` of `a1` in the same minute also gets status 202. |
| `MSG-30: a message above the limit of the recipient gets 429` | same | With `MESSAGES_PER_MINUTE_PER_ACCOUNT` set to 2, the third message from two services to one account gets status 429. |

**Acceptance**

```sh
bun test tests/publish-limits.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A message that the limit refuses creates no record and no pending event.
- [ ] The limit of the recipient counts the accepted messages of all senders.

### M1-S4-T11 Accept the publish frame of a member

- Size: medium
- Depends on: M1-S4-T06, M1-S4-T06b
- Implements: MSG-38, MSG-39, MSG-40, MSG-41, MSG-42, MSG-43
- Secondary: ENC-84, MSG-8
- Read: docs/specs/messaging/messaging.md section 4.2 "The channels of a message"; docs/specs/messaging/messaging.md section 4.12 "The answers to a member"
- Files: create `src/messaging/frames.ts`; change `src/server.ts`; create `tests/publish-frame.test.ts`
- Gives:
  - `publishFrameHandlers` in `src/messaging/frames.ts`: `publishFrameHandlers(publisher: Publisher): FrameHandlers`
- Uses:
  - `FrameHandlers` in `src/session/sessions.ts`: `type FrameHandlers = Record<string, (session: Session, frame: Record<string, unknown>) => void>` (M1-S2-T04)
  - `Publisher` in `src/messaging/publish.ts`: `interface Publisher { send(sender: MemberRef, input: PublishInput): Promise<Outcome<AcceptedMessage>> }` (M1-S4-T06)
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number` (M1-S4-T06)

**Goal.** A member sends a message with a `publish` frame on its session. The gateway applies the same checks as for a publish request and answers with a `published` frame or an `error` frame.

**Steps**
1. Create `src/messaging/frames.ts` with `publishFrameHandlers`. The handler of the frame `publish` reads the keys `id`, `to`, `channel`, `topic`, `message`, `idempotency_key`, `ttl_seconds` and `display_text`.
2. The sender is the member of the session, and the handler calls the publisher, so the format, lifetime, device, idempotency, group and permission checks are the same as for a publish request.
3. An accepted frame gets the answer `published` with the keys `id`, `message_id` and `sequence`.
4. A rejected frame gets the answer `error` with the keys `id`, `code` and `status`, and the session stays open. The status is the status of `publishStatus`, and the code follows the status: 400 is `bad_request`, 403 `forbidden`, 404 `not_found`, 409 `conflict`, 413 `too_large` and 429 `rate_limited`.
5. Change `src/server.ts`: it adds the handler of `publish` to the frame handlers.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `MSG-38 MSG-40: an accepted publish frame gets a published frame` | `tests/publish-frame.test.ts` | A session of a device of `a1` that sends a `publish` frame to `a1` on the channel `device` receives a `published` frame with the `id` of the request and the `sequence` 1. |
| `MSG-38: the sender is the member of the session` | same | A `publish` frame on the session of a device of `a1` creates a message whose sender is that device. |
| `MSG-39: the frame goes through the same checks` | same | A `publish` frame with an invalid topic gets an `error` frame with the code `bad_request`, and a frame to another account without a grant gets the code `forbidden`. |
| `MSG-41: a rejected frame keeps the session open` | same | After an `error` frame, the session is still open and a second `publish` frame is accepted. |
| `MSG-42: the published frame carries the request identifier` | same | The `published` frame has the keys `id`, `message_id` and `sequence`. |
| `MSG-43: the error frame carries the request identifier, a code and a status` | same | The `error` frame has the `id` of the request, the code `forbidden` and the status 403. |
| `ENC-84: a broken group takes no application message` | same | A `publish` frame for a group that a `commit_invalid` frame marked as broken gets an `error` frame with the code `conflict` and the status 409. |
| `MSG-8: a reply to a service needs no device of the recipient` | same | A `publish` frame of a device of `a1` to the service `p1` on the channel `service`, where `a1` permits `p1`, gets a `published` frame. |

**Acceptance**

```sh
bun test tests/publish-frame.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] A `publish` frame of a waiting session is not read, and the session closes with code 4400.
- [ ] The handler of `publish` sends its answer to the session of the sender and to no other session.

### M1-S4-T12 Check the application message

- Size: medium
- Depends on: M1-S4-T06, M1-S4-T07, M1-S4-T11
- Implements: ENC-7, ENC-74, ENC-75, ENC-76, ENC-77, PSH-26
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.5 "The application messages"; docs/specs/push/push-notifications.md section 4.4 "The push payload"
- Files: create `src/mls/messages.ts`; change `src/messaging/publish.ts`; create `tests/application-message.test.ts`
- Gives:
  - `checkApplicationMessage` in `src/mls/messages.ts`: `checkApplicationMessage(bytes: Uint8Array, text: string, group: Group, senderLeaf: number, maxChars: number): Outcome<void>`
- Uses:
  - `acceptMessage` in `src/messaging/publish.ts`: `acceptMessage(sender: MemberRef, input: PublishInput, deps: PublishDeps, extras: PublishExtras): Promise<Outcome<AcceptedMessage>>` (M1-S4-T07)
  - `decodeMessage` in `src/mls/codec.ts`: `decodeMessage(bytes: Uint8Array): Outcome<MlsMessage>` (M1-S3-T01)
  - `Group` in `src/groups/groups.ts`: `interface Group { id: string; kind: GroupKind; accounts: string[]; service: string | null; epoch: number; members: GroupMember[]; broken: boolean; lastEvent: number; createdAt: number }` (M1-S3-T04)
  - `publishStatus` in `src/messaging/publish.ts`: `publishStatus(reason: string): number` (M1-S4-T06)

**Goal.** The gateway checks the size of the base64url text of an application message, its wire format, its group, its epoch and its sender. It reads the header of the message and never its content.

**Steps**
1. Create `src/mls/messages.ts` with `checkApplicationMessage`. The base64url text must not have more than `maxChars` characters: `failure("size", "The application message is too large.")`.
2. The function decodes the bytes with `decodeMessage` and accepts only a private message with the content type application: `failure("format", "The application message is not a private message.")`.
3. The group identifier of the message must be the identifier of the group, and its epoch must be the current epoch of the group. The failures are `failure("group", "The application message belongs to another group.")` and `failure("epoch", "The epoch of the application message is not the current epoch of its group.")`.
4. The sender leaf of the message must be the leaf of the member that sends it: `failure("sender", "The sender of the application message is not the member that sends it.")`.
5. The function reads the header of the private message and never its ciphertext, so the gateway reads no content of an application message.
6. Change `src/messaging/publish.ts`: after the group lookup, `acceptMessage` decodes the base64url text of `message` and applies the check with the text and `MAX_APPLICATION_MESSAGE_CHARS`. It refuses a display text above `MAX_DISPLAY_TEXT_CHARS` characters: `failure("display_text", "The display text is too long.")`.
7. `publishStatus` gives 413 for `size`, 400 for `format` and `display_text`, 409 for `group` and `epoch`, and 403 for `sender`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-7: an application message above 49152 base64url characters gets 413` | `tests/application-message.test.ts` | A publish request whose `message` value has 49153 base64url characters gets status 413, and one with 49152 characters gets status 202. A `publish` frame whose `message` value has 49153 base64url characters gets an `error` frame with the code `too_large` and the status 413, and the session stays open. |
| `ENC-74: a public message gets bad_request` | same | A `publish` frame whose message is a public message gets an `error` frame with the code `bad_request` and the status 400. |
| `ENC-75: a message of another epoch gets conflict` | same | A `publish` frame with a message of the epoch 0 in a group at the epoch 1 gets an `error` frame with the code `conflict` and the status 409. |
| `ENC-76: a message of another member gets forbidden` | same | A `publish` frame with a message that the member of the leaf 1 sent, on the session of the leaf 0, gets an `error` frame with the code `forbidden` and the status 403. |
| `ENC-77: the gateway does not read the content` | same | Two `publish` frames with the same header and different ciphertext both get a `published` frame, and the `message` field of each stored record holds the bytes as the member sent them. |
| `PSH-26: a display text above 128 characters gets 400` | same | A publish request with a display text of 129 characters gets status 400, and a text of 128 characters gets status 202. |

**Acceptance**

```sh
bun test tests/application-message.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/mls/messages.ts` keeps no part of the ciphertext after the check.
- [ ] The check measures the base64url text of the message and not the decoded bytes.

### M1-S4-T13 Keep the application message opaque and add the demonstration

- Size: medium
- Depends on: M1-S4-T08, M1-S4-T11, M1-S4-T12
- Implements: ENC-13, ENC-14, ENC-15, OPS-15
- Read: docs/specs/encryption/end-to-end-encryption.md section 4.10 "What the gateway cannot do"; docs/specs/encryption/end-to-end-encryption.md section 4.5 "The application messages"
- Files: change `src/messaging/messages.ts`; create `scripts/demo-s4.ts`; create `tests/opaque.test.ts`
- Gives: none
- Uses: none

**Goal.** The gateway stores and sends an application message without any change to its bytes, and it holds no key that can decrypt the content. A script shows a message from one device to another.

**Steps**
1. Change `src/messaging/messages.ts`: the record keeps the application message exactly as the member sent it, in base64url, and no field of the record holds a decoded form.
2. The pending event and the `event` frame carry the same bytes, so the gateway stores and sends an application message without any change to its bytes.
3. The gateway holds no key that can decrypt the content of a message. No module of the gateway imports a group secret, and the data directory holds no key of a group.
4. The gateway keeps no copy of a message in the data directory after its pending events are gone: the record of a message goes with its last pending event.
5. Create `scripts/demo-s4.ts`. The script starts a test gateway, registers two client devices of the account `a1` with key packages, creates the device group of `a1` and adds the second device with a commit.
6. The script sends a `publish` frame from the first device to `a1` on the channel `device` with the topic `alerts` and the text `hello`, and prints `published sequence 1`. The second device decrypts the `event` frame with the test client, prints `message received: hello`, and the script stops the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `ENC-13: the stored message has the bytes of the sender` | `tests/opaque.test.ts` | The record of a message holds the base64url of the bytes that the test member sent, and the decoded bytes equal those bytes. |
| `ENC-14: the event frame has the bytes of the sender` | same | The `message` field of the `event` frame decodes to the bytes that the test member sent. |
| `ENC-15: the gateway holds no key of a group` | same | No file of the data directory contains the exporter secret of the test group, and no module below `src` other than `src/mls/codec.ts` and `src/mls/messages.ts` imports the MLS package. |
| `OPS-15: no file holds a delivered message` | same | After the receipt for the last pending event of a message, no file of the data directory contains `message-marker-2`, the application message of the publish request. |

**Acceptance**

```sh
bun test tests/opaque.test.ts
bun run scripts/demo-s4.ts
bun run check
```

Expected: `4 pass`, `0 fail`; `message received: hello`; exit code 0

**Done when**
- [ ] No log line and no metric contains a part of an application message.
- [ ] `scripts/demo-s4.ts` writes no token, no key and no secret.

## Carried

None.

## Not by test

None.

## Sprint check

```sh
bun run check
bun test tests/grants.test.ts tests/topics.test.ts tests/permission.test.ts tests/message-group.test.ts tests/pending-events.test.ts tests/publish.test.ts tests/publish-policy.test.ts tests/idempotency.test.ts tests/delivery.test.ts tests/push-fallback.test.ts tests/publish-limits.test.ts tests/publish-frame.test.ts tests/application-message.test.ts tests/opaque.test.ts
```

Expected: exit code 0; `0 fail`

## Demonstration

A person runs the script of the sprint and watches a message go from one device to another.

```sh
bun run scripts/demo-s4.ts
```

Expected: `published sequence 1` and `message received: hello`

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M1-S4-T01 | none | The grants are a plain module over the store. |
| M1-S4-T02 | none | The topic settings are a plain module over the store. |
| M1-S4-T03 | none | The permission rules are plain functions over the grants and the policy. |
| M1-S4-T04 | none | The lookup of the group is a plain function over the groups. |
| M1-S4-T05 | none | The identifier uses the random bytes of the runtime. |
| M1-S4-T06 | none | The checks of a message are plain functions over the grants, the topics and the store. |
| M1-S4-T06b | none | The publish route and the permission check are plain functions over the publisher. |
| M1-S4-T07 | none | The idempotency keys are a plain module over the store. |
| M1-S4-T08 | none | The delivery extends the delivery of the group events. |
| M1-S4-T09 | none | The push request is an interface that the next sprint implements. |
| M1-S4-T10 | none | The limits use the limit module of the sessions. |
| M1-S4-T11 | none | The publish frame is a handler over the publisher. |
| M1-S4-T12 | none | The check of the application message uses the message decoder of the MLS package. |
| M1-S4-T13 | none | The opacity of the message and the demonstration script need no skill. |
