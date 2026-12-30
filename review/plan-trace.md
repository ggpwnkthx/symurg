# Review of the symurg build plan: traceability and structure

Read-only review of `docs/build/` against the requirement lists of `docs/specs/`, done on 2026-12-30 at commit ccfe2b1.
Every location is `file:line` under `docs/` at that commit.
No blocker was found. The first four are the ones to fix before the build starts.

## 1. Findings, most serious first

### 1.1 Two cards need a type that a later card of the same sprint gives. Should fix. Verified defect.

- `build/m1-gateway/sprint-04.md:300-301`, card M1-S4-T06, `Gives`: `createPublisher(deps: PublishDeps, extras: PublishExtras): Publisher` and `acceptMessage(sender: MemberRef, input: PublishInput, deps: PublishDeps, extras: PublishExtras): Promise<Outcome<AcceptedMessage>>`. `PublishExtras` is first given by M1-S4-T07 at `build/m1-gateway/sprint-04.md:398`: `interface PublishExtras { idempotency: IdempotencyKeys }`. Step 7 of M1-S4-T06 (line 314) says "Change `src/server.ts`: it creates the publisher and adds the route of the messages." The card as written cannot compile until T07 runs.
- `build/m1-gateway/sprint-03.md:55`, card M1-S3-T01, `Gives`: `interface TestGroup { create(): Promise<void>; commit(proposals: TestProposal[]): Promise<TestCommit>; message(text: string): Promise<Uint8Array>; join(welcome: Uint8Array): Promise<void>; process(message: Uint8Array): Promise<string | null> }`. `TestCommit` and `TestProposal` are first given by M1-S3-T06 at `build/m1-gateway/sprint-03.md:298-299`.
- Related, same card: step 1 of M1-S4-T06 (`build/m1-gateway/sprint-04.md:308`) says "The checks run in this order: format, lifetime, device of the recipient, permission, group, epoch." The permission check is added by M1-S4-T06b.
- The yardstick (`references/build-plan.md` section 6.4) says "A card depends only on cards that exist and come before it." Either the earlier card gives the type, or the later card owns the signature.

### 1.2 The plan's field names differ from the verification procedures of the messaging spec. Should fix. Verified mismatch.

- `specs/messaging/messaging.md:329` (MSG-9): "Make sure that the gateway answers with status 202 and a JSON object with the keys `id` and `sequence`." Line 330 (MSG-10): "the two answers have different `id` values." Line 349 (MSG-11): "the second answer has status 202 and the same `id`." Line 351 (MSG-13): "the second answer has a new `id`."
- The plan answers with `message_id` and `sequence`: `build/m1-gateway/sprint-04.md:314` (M1-S4-T06 step 6), the test at line 321, and line 416 (M1-S4-T07 test `MSG-11`).
- `specs/messaging/messaging.md:368` (MSG-21): "the `event` frame has the keys `id`, `from`, `topic`, `sequence`, `message` and `expires_at`." The plan sends `message_id` and `sender`: `build/m1-gateway/sprint-04.md:454` (M1-S4-T08 step 3) and the test at line 465.
- The spec is not consistent with itself: `specs/messaging/messaging.md:382` (MSG-42) names `message_id` for the `published` frame, and the plan matches there (`build/m1-gateway/sprint-04.md:593,605`).

### 1.3 Two metrics of table 1 are never updated. Should fix. Verified defect.

- `specs/operations/service-operations.md:72`: "`messages_expired_total` | counter | The number of pending events that expired." Line 79: "`key_packages_available` | gauge | The number of key packages in the state `available`."
- `build/m1-gateway/sprint-01.md:547` (M1-S1-T11 step 1) registers all twelve. No card in the plan calls `add` or `set` for these two names. The natural places are `build/m1-gateway/sprint-04.md:261` (M1-S4-T05 step 6, the sweep of expired messages) and `build/m1-gateway/sprint-03.md:122` (M1-S3-T02 step 4, the pool of key packages).

### 1.4 M1-S4 Sprint check omits one suite of the sprint. Should fix. Verified defect.

- `build/m1-gateway/sprint-04.md:719-723`: the `bun test` line lists thirteen suites and omits `tests/publish-policy.test.ts`, which is created by M1-S4-T06b at line 349 and run by its acceptance at line 377.

### 1.5 Two `Done when` items describe what a later card delivers. Minor. Verified defect.

- `build/m2-web-app/sprint-01.md:74`, card M2-S1-T01 (heading at line 39): "The manifest is served with the content type `application/manifest+json`." T01 writes `src/webapp/public/manifest.json` and the icons only. The files are served by M2-S1-T06 (heading at line 256).
- `build/m1-gateway/sprint-05.md:179`, card M1-S5-T03 (heading at line 135): "Each attempt runs the check of the endpoint again for a Web Push device." The check before each send is added by M1-S5-T05 (heading at line 230).

### 1.6 PSH-21 is in Checks by a person but not in the Not by test table of its sprint. Minor. Verified asymmetry.

- `build/roadmap.md:150` lists PSH-21 under Checks by a person. `build/m1-gateway/sprint-05.md:366-368` says "Not by test: None." The other nine rows of the table each have a matching row in the `Not by test` table of their sprint. PSH-21 is also implemented with tests by M1-S5-T06 (`build/m1-gateway/sprint-05.md:277`), so it is not lost.

### 1.7 Three requirements are tested below the level of their verification procedure. Minor. Judgement call.

- SEC-26: "The gateway must not accept a session, a device registration, a key package or a grant for a revoked account." Placed on M1-S1-T10 (`build/m1-gateway/sprint-01.md:481`). Its only test refuses a token at `/test/whoami`. The device, key package and grant routes arrive in M1-S2, M1-S3 and M1-S4, and no later card names SEC-26.
- OPS-14: "The gateway must keep the members, the epoch and the pending events of each group in the data directory." Placed on M1-S1-T04 (`build/m1-gateway/sprint-01.md:184`), whose test writes a synthetic group record through the store. The restart with a real group and pending events is not named by any later card.
- ENC-36: "The gateway must reject a commit that adds a key package that its committer has not taken." Placed on M1-S3-T02 (`build/m1-gateway/sprint-03.md:97`), whose test checks `markUsed`. The procedure wants a `commit_result` frame with the code `conflict`, which only T07 and T08 produce.

### 1.8 M1-S3-T02 adds a parameter that nothing in M1-S3 fills. Minor. Judgement call.

- `build/m1-gateway/sprint-03.md:111-112`, card M1-S3-T02 (heading at line 97): `interface DeviceChecks { subscription(value: unknown): Outcome<unknown>; endpoint(endpoint: string): Promise<Outcome<void>> }` and `deviceRoutes(devices: Devices, deps: AuthDeps, keyPackages: KeyPackages, checks: DeviceChecks, onRemoved: (member: MemberRef) => Promise<void>): Route[]`. Step 8 says only: "Change `src/server.ts`: it creates the key packages and adds their routes." The checks arrive in M1-S5-T04 (`build/m1-gateway/sprint-05.md:181`, steps 6 and 7). Until then the implementer must invent a value.

### 1.9 ENC-84's application-message half has no test. Minor. Judgement call.

- `build/m1-gateway/sprint-03.md:548`, card M1-S3-T11 (heading at line 534), step 2: "a broken group takes no commit and no application message." The application message handler arrives in M1-S4. The test of ENC-84 covers a commit only. M1-S4-T04 returns "The group of the message is broken." from the lookup, and no test names ENC-84 there.

### 1.10 The `rate_limited` audit event is not mentioned for two 429 paths. Minor. Judgement call.

- `specs/security/security-controls.md` table 1 defines `rate_limited` as "The gateway answers with status 429 or closes a session with code 4429." The plan writes it for a session close (`build/m1-gateway/sprint-02.md:473`, M1-S2-T10 step 5) and for a publish 429 (`build/m1-gateway/sprint-04.md:553`, M1-S4-T10 step 3), but not for the upgrade 429 (M1-S2-T03, heading at `build/m1-gateway/sprint-02.md:142`, step 6) or the key package 429 (M1-S3-T02 step 6, M1-S3-T03 step 5). M1-S5-T07's audit test (`build/m1-gateway/sprint-05.md:322`) would surface this at the end of M1.

### 1.11 T06b and T07b use part letters although nothing was split. Minor. Judgement call.

- M1-S4-T06 (`build/m1-gateway/sprint-04.md:288`) and M2-S1-T07 (`build/m2-web-app/sprint-01.md:302`) are both inside the card limits: 7 and 8 steps, 6 and 8 requirements, 6 and 8 test rows, 3 source files each. Both remain whole, and M1-S4-T06b (`build/m1-gateway/sprint-04.md:343`) and M2-S1-T07b follow them. The convention reserves `b`, `c` and `d` for a card that was split. The numbering is otherwise correct: 13 numbered cards plus one part in M1-S4, 8 plus one in M2-S1.

### 1.12 M2-S1 lists seven requirements as "Not by test" that cards also test. Minor. Judgement call.

- `build/m2-web-app/sprint-01.md`, `Not by test` table: WEB-7, WEB-8, WEB-12, WEB-13, WEB-14, WEB-24, WEB-27. Cards T02 (WEB-7, WEB-8, WEB-13), T03 (WEB-12), T04 (WEB-14) and T05 (WEB-24, WEB-27) have tests named after the same IDs. The table reads as if no test covers them.

### 1.13 M1-S4-T06b changes behaviour that T06's test depends on. Minor. Judgement call.

- `build/m1-gateway/sprint-04.md:321` (M1-S4-T06 test `MSG-1 MSG-9`): "A `POST` request to `/v1/messages` from the service `p1` to `a1` on the channel `service` gets status 202". M1-S4-T06b step 2 then requires a rule of the publish policy for every service ("An empty policy refuses every service."). The `Files` line of T06b (line 349) does not include `tests/publish.test.ts`, so nothing in the plan says who adds the rule to that test.

### 1.14 Spec-side, outside the plan. Minor. Verified.

- `specs/push/push-notifications.md`: the label `PSH-43` appears twice, once as a requirement (line 268) and once as a verification bullet (line 348).
- `specs/messaging/messaging.md:26` and `specs/security/security-controls.md:27` say "ENC-1 to ENC-90", although `specs/encryption/end-to-end-encryption.md:213` declares ENC-1 out of use.

## 2. Coverage result, found consistent

| Specification | Requirement IDs | Placed |
| --- | --- | --- |
| `connection/connection.md` | 54 | 54 |
| `encryption/end-to-end-encryption.md` | 71 | 71 |
| `messaging/messaging.md` | 62 | 62 |
| `operations/service-operations.md` | 15 | 15 |
| `push/push-notifications.md` | 48 distinct (49 labels, PSH-43 twice) | 48 |
| `security/security-controls.md` | 33 | 33 |
| `web-app/web-app.md` | 39 | 39 |
| **Total** | **322** | **322** |

- Unplaced: none. Doubled across sprints: none. Misplaced: none. Only in Checks by a person: none. Deferred and Partly deferred: both empty, which is correct because everything is placed.
- Per sprint, header count equals the Summary row of `build/roadmap.md`: M1-S1 58, M1-S2 49, M1-S3 62, M1-S4 75, M1-S5 36, M2-S1 42, total 322.
- The numbering gaps (ENC-1, ENC-8 to ENC-12, ENC-16 to ENC-25, ENC-86 to ENC-88, MSG-6, PSH-27, SEC-16, SEC-20, SEC-28, WEB-19, WEB-22) are declared out of use in the specs.
- Header sets: the `Requirements` line of every roadmap entry equals the header of its sprint file as a set, and the `Specifications` and `Depends on` lines match.
- Tracing: every header ID is in the `Implements` line of a card or in `Not by test`, and every header ID has at least one test name or a `Not by test` row. The only card ID outside its sprint header is CON-53 as `Secondary` on M1-S1-T07, which the rules allow.
- Structure: card counts are 12, 12, 11, 14, 7 and 9, equal to `Tasks`; every delivery names existing cards; `Carried: None` is true in all six sprints; the Skills table has one row per card in order.
- Order: every `Depends on` and `Uses` entry cites an existing earlier card, every `Uses` entry is a character-for-character copy of the giving card, and no step or test names a symbol first given later. The only forward references are the two in finding 1.1.
- Card limits: no card exceeds the limits of section 6.7.
- References: every `Read` citation resolves to a section with the same title.
- Claims: the M1 and M2 exit demonstrations and their expected lines are exactly the `Demonstration` sections of M1-S5 and M2-S1; all thirteen audit events of security table 1 are written somewhere; every `Expected:` has one result per command and the stated pass counts equal the test rows.

## 3. Not checked

- Nothing was executed. All findings come from reading the files and from small scripts over the repository text.
- Whether the proposed interfaces exist as described (`ts-mls`, `web-push`, Bun server options) and whether the test helpers with fake browser objects can work.
- The person checks (iPhone, real browser subscription, `openssl s_client`).
