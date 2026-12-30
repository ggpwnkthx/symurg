# specs-internal: internal consistency review of `docs/specs/`

Read-only review of the specifications, done on 2026-12-30 at commit ccfe2b1.
Every location is `file:line` in `docs/specs/` at that commit.
Each finding was re-read in both cited places before it was written down, unless it is marked a judgement call.

## 1. Findings, most serious first

### Blocker

**B1. Two different paths for a device registration, and one of them is forbidden. Verified defect.**
- `push/push-notifications.md:221` PSH-1: "The gateway must accept a device registration only at the path `/v1/devices` with the method `POST`."
- `web-app/web-app.md:199` WEB-18: "The page must send its registration to the path `/v1/webapp/registration` with the cookie of its sign-in session." Same file `:176` WEB-36: "The gateway must register a notifier for the account of the sign-in session and answer with status 201 or 200." Concept 4.5, `:131`: "It sends the web push subscription, the device identifier and the platform `webpush` to the path `/v1/webapp/registration`."
- Push notifications never mentions `/v1/webapp/registration`; Web app never mentions `/v1/devices`.
- Two related conflicts in the same area: `push:222` PSH-2 "must answer a device registration without a valid connection token with status 401" versus `web-app:254` (WEB-18 procedure) "Make sure that the registration request has the cookie `__Host-session` and no `Authorization` header"; and `connection:215` CON-54 / `connection:222` CON-49 ("must answer a request with status 401" without `cnf.jkt` / without a proof of possession) apply to "a request", which the cookie-authenticated registration is not.
- Why it matters: a notifier is a device by the glossary, so PSH-1's "only" forbids the endpoint the web app depends on. A builder who implements Push notifications literally rejects the only registration the web app makes. The push spec also gives no rule for which checks (endpoint allowlist, `p256dh`/`auth` lengths, token storage) apply to the second path.

**B2. A broken group can and cannot be replaced. Verified defect.**
- `encryption/end-to-end-encryption.md:222` ENC-45: "The gateway must keep at most one group for each device account, account and service, and pair of accounts." Its procedure `:319`: "Send a second `create_group` frame for the device group of `a1`. Make sure that the gateway answers with an `error` frame with the code `conflict`."
- Same file `:284` ENC-85: "The gateway must accept a new group of the same kind and accounts in place of a broken group." Its procedure `:364`: "Mark a group as broken. Send a `create_group` frame for the same kind and accounts. Make sure that the gateway answers with a `group_created` frame."
- ENC-45 has no exception for a broken group, so both procedures cannot pass in one build. `decisions.md:77` D-64 ("a member creates a new group in its place") depends on ENC-85.
- Knock-on ambiguity: `messaging:245` MSG-51 "must find the group of a message from its channel, its sender and its recipient" and `:246` MSG-52 (409 if none exists) do not say which group wins when a broken group and its replacement both exist.

### Should fix

**S1. The 121st publish frame in a minute: close the session or keep it open? Verified defect.**
- `connection:230` CON-22: "The gateway must close a session with code 4429 when the member sends more than 120 frames per minute." Procedure `:298`: "Send 121 `publish` frames in one minute. Make sure that the gateway closes the session with code 4429."
- `messaging:312` MSG-41: "The gateway must answer a rejected `publish` frame with an `error` frame and keep the session open." `messaging:300` MSG-29: "must reject a message when its sender sends more than 120 messages per minute", procedure `:376`: "Send 121 publish requests from one member in one minute. Make sure that the last request gets status 429."
- Both limits are 120 per minute, so the same 121st publish frame triggers both. Neither has an exception for the other.

**S2. The `event` frame carries neither the group identifier nor the event number that a receipt needs; "event number" is not a glossary term. Verified defect.**
- `messaging:290` MSG-21: "The gateway must send each message in an `event` frame with its identifier, sender, topic, sequence number, message and expiry time." Procedure `:368`: keys "`id`, `from`, `topic`, `sequence`, `message` and `expires_at`".
- `messaging:172` (concept 4.8): "The member processes an event and then sends a receipt with the group identifier and the event number." Procedures `:370`/`:371`: "Send a `receipt` frame with the same group and event number." `decisions.md:55` D-10: "a member removes a duplicate by its event number."
- `glossary.md:65` defines `sequence number` ("orders the messages of one group and topic") but has no `event number`, although `messaging:167,171,289,367,370,371` and `encryption:338,357` rely on it. No requirement defines the fields of a `receipt` frame, or of an `event` frame that carries a commit or a welcome.
- Why it matters: the client cannot build the receipt the queue depends on, cannot detect duplicates, and cannot confirm the barrier rules (ENC-80, ENC-81).

**S3. `not_found` (404) and 409 for a missing group. Verified defect.**
- `messaging:213` (Table 4): "| `not_found` | 404 | The recipient has no device, or the group does not exist. |"
- `messaging:246` MSG-52: "The gateway must answer with status 409 if no group exists for the channel, the sender and the recipient." Procedure `:339` expects 409.
- ENC-51 uses `not_found` for a commit on an unknown group, so both readings are in use.

**S4. Platform `none`: accepted, but also rejected. Verified defect.**
- `push:232` PSH-47: "The gateway must accept a device registration with the platform `none` and no token." Procedure `:309` expects 201.
- `push:233` PSH-48: "The gateway must answer a device registration with status 400 if the platform has no configured adapter." Concept 4.3, `:100`ff: "The first release has adapters for APNs, FCM and Web Push... A platform without a configured adapter is not permitted at registration."
- `none` has no adapter, so PSH-48 as written rejects what PSH-47 requires. Related, as a judgement call: `messaging:299` MSG-27 asks for a push notification "for every device of the recipient without a session", and `push:236` PSH-10 requires an adapter for every push notification, but a `none` device has neither a token nor an adapter. `decisions.md:89` D-22 names PSH-3, PSH-47 and PSH-48 together.

**S5. MSG-19's procedure cannot hold together with MSG-27. Judgement call.**
- `messaging:285` MSG-19: "The gateway must not send a push notification for an expired message." Procedure `:366`: "Publish a message with a time to live of 1 second to account `a1` without an open session. Advance the clock by 2 seconds. Make sure that the gateway sends no push notification."
- `messaging:299` MSG-27: "For each new message, the gateway must request a push notification for every device of the recipient without a session."
- The message is live at publish time, so MSG-27 requires a push; the procedure requires none at all. Nothing says the gateway delays or cancels a push request.

**S6. One push per message, or one per newest pending message? Judgement call.**
- `messaging:299` MSG-27 (one push request per new message and device) against `push:240` PSH-13: "The gateway must send one push notification for the newest pending message of each device and topic." Procedure `:314` expects one push for three messages on one topic.
- Neither D-12 nor D-18 states the reconciliation.

**S7. CON-5 and CON-15 procedures cannot be executed as written. Verified defect.**
- `connection:258` (CON-5): "Open 1000 sessions and send no `authenticate` frame. Send one more upgrade request. Make sure that the request gets status 503."
- `connection:196` CON-7: "If the first frame does not arrive in 5 seconds, the gateway must close the session with code 4408." `connection:190` CON-4: status 429 for an address that "starts more than 30 sessions per minute."
- A session without an `authenticate` frame leaves `waiting` after 5 seconds, and one address may start only 30 sessions per minute, so 1000 waiting sessions cannot be held as the procedure describes.
- `connection:269` (CON-15): "Open a session and send no `authenticate` frame. Publish a message to the account of its token." A session that sent no `authenticate` frame has no token, and it closes after 5 seconds.

**S8. A 48 KiB application message may not fit a 64 KiB JSON frame. Judgement call.**
- `encryption:254` ENC-7: "must reject an application message that is larger than 48 KiB." `connection:229` CON-19: close with 4413 "when a frame is larger than 64 KiB and at most 1 MiB". `decisions.md:39` D-6: "Every frame is a JSON text frame".
- `decisions.md:108` D-25 gives the rationale: "a frame of 64 KiB holds the application message." 48 KiB of bytes as base64 is exactly 65536 characters, so with the other fields the frame exceeds 64 KiB. The specs do not say how the application message is encoded in JSON.

**S9. D-9's status list does not match the requirements it names. Verified defect.**
- `decisions.md:54` D-9: "the gateway answers 202, 400, 401, 403, 404, 409, 413 or 429", naming "MSG-1 to MSG-9 of Messaging".
- `messaging:345` (MSG-1 procedure): "Send a `GET` request to `/v1/messages`. Make sure that the gateway answers with status 405." `security:213` SEC-22 requires 405 for an unsupported method. 413 comes from ENC-7 and SEC-19, which D-9 does not name; MSG-1 to MSG-9 produce no 413.

### Minor

**M1. Glossary points at the wrong table. Verified defect.** `glossary.md:85`: "The states of a key package are `available`, `taken` and `used`. Table 1 of End-to-end encryption gives the definitions." In `encryption/end-to-end-encryption.md` Table 1 is "The kinds of groups and their members"; the key package states are Table 2.

**M2. The glossary's claim about section 3 is false for several terms. Verified defect.** `glossary.md:4`: "Section 3 of each specification has the names that the specification uses, with the same definitions." Counter-examples: `connection:205` CON-39 uses `publish policy`, which Connection's section 3 lacks and whose glossary row (`glossary.md:54`) lists only "Messaging, End-to-end encryption, Security controls"; `encryption:246` ENC-2 uses `audit event`, absent from its section 3 and listed (`glossary.md:19`) only for "Security controls, Service operations"; `security:95,98` (Table 1) uses `client`, absent from its section 3.

**M3. `session` is defined from authentication, but exists before it. Verified defect.** `glossary.md:69`: "A session is the WebSocket connection of one member, from authentication to its close." `connection:68` (4.2): "A session is `waiting` from the upgrade until the gateway accepts the connection token... Thus a session in the state `waiting` carries no member."

**M4. `push notification` is defined for devices without a session, but is also sent to open sessions. Verified defect.** `glossary.md:56`: "the notice that a provider shows on a device that has no active session." `messaging:300` MSG-28: "If a receipt does not arrive in 30 seconds, the gateway must request a push notification for the message." `decisions.md:56` D-12: "A session on a mobile network can be open and unusable."

**M5. D-74's Basis and Status disagree. Verified defect.** `decisions.md:145`: Basis "Question of the orchestrator", Status "Decided 2026-12-30", text "The project owner accepted these times on 2026-12-30." The file defines "Question of the orchestrator" as "the orchestrator asks the project owner to decide"; a decided row on the owner's answer belongs under "Statement of the project owner".

**M6. D-5 names a range that omits requirements which fix close codes. Verified defect.** `decisions.md:41` names "CON-7 to CON-23 of Connection", but 1012 comes from CON-28, 1001 from CON-26, 4401 from CON-35, CON-37, CON-41, CON-44, CON-45 and CON-53, and 4403 from CON-39, CON-40 and CON-50.

**M7. Decision rows name retired requirement numbers. Judgement call.** `decisions.md:143` D-72 (Decided) names "ENC-16 to ENC-20, ENC-66, ENC-86 to ENC-88, MSG-31 to MSG-37, MSG-63, OPS-15, PSH-27 and SEC-28"; ENC-16 to ENC-20, ENC-86 to ENC-88, PSH-27 and SEC-28 are out of use. D-16 and D-33 (Superseded) name the same history numbers; D-9, D-21, D-36 and D-47 name ranges that contain out-of-use numbers (MSG-6, PSH-27, WEB-19, WEB-22). It reads as deliberate, but a reader cannot open the named requirements.

**M8. ENC-26's procedure does not test ENC-26. Verified defect.** `encryption:207` ENC-26: "must accept the key packages of a service only at the path `/v1/services/{service}/key-packages` with the method `POST`." Procedure `:294`: "Send a `POST` request to `/v1/services/p1/key-packages` with a token whose subject is `a1`. Make sure that the gateway answers with status 403." It checks a subject mismatch (a rule no requirement states) and checks neither the path nor the method.

**M9. ENC-3 and ENC-89 answer with different sets. Judgement call.** `encryption:208` ENC-3: "must answer the path `/v1/accounts/{account}/key-packages` with the key packages of the client devices of the account." `:210` ENC-89: "with the available key packages of the service." ENC-35's procedure `:303` expects a taken package to disappear from the account directory.

**M10. ENC-82's procedure passes without ENC-82. Judgement call.** `encryption:278` ENC-82: "must keep a commit until every member of its epoch has sent a receipt or has been removed." Procedure `:361`: "Create a group with `d1` and add `d2` with a commit that `d1` does not confirm... Make sure that the queue of `d1` holds no commit event." `d1` is the committer, and ENC-63 (`:243`) adds no commit event for the committer, so the assertion holds whatever ENC-82 does.

**M11. MSG-20 defines no order across groups. Judgement call.** `messaging:289` MSG-20: "must send the pending events of a member on its session in the order of the event numbers." `encryption:274` ENC-78 numbers the events of one group, so two groups can both hold event number 1. `decisions.md:67` D-59 says "the events of a group have their own order."

**M12. Does a new member also get a commit event? Judgement call.** `encryption:243` ENC-63: "must add a commit event for every member except the committer." `:244` ENC-64: "must add a welcome event for that member." ENC-64's procedure `:338` expects the welcome to be event number 1, which leaves no number for a commit event for the same member, and 4.6 makes both a barrier.

**M13. Design rule 5 is not met by the sign-in token request. Judgement call.** `README.md:41`: "Every call to another system has a defined result and a defined retry." `web-app:170` WEB-30 makes the gateway call the token endpoint; no requirement says what happens when the token endpoint does not answer, and nothing retries it.

**M14. Design rule 4 promises a configured default for every limit. Judgement call.** `README.md:40`. Only rate limits are described as configured values (`security:110`); the size and count limits (48 KiB, 128 KiB, 3993 bytes, 64 KiB, 32 members, 5 key packages, 32 events) have no statement that an operator can change them.

**M15. What the idempotency record keeps is unstated. Judgement call.** `messaging:262` MSG-11 requires the gateway to tell whether a repeated key carries "the same application message", and `:264` MSG-13 keeps the key for 1 hour, while `encryption:270` ENC-66 and `operations:134` OPS-15 require that no copy of the message remains once its pending events are gone. Nothing says the record holds a digest.

**M16. D-29 is narrower than the requirements it names. Judgement call.** `decisions.md:71`: "gives the key packages ... to every member with a valid connection token." ENC-3, ENC-4, ENC-89 and ENC-90 require only a valid connection token, and ENC-3's procedure (`encryption:308`) uses the token of another account.

**M17. `deliver` is used outside the word decision. Judgement call.** `glossary.md:101`: "`deliver` ... A provider delivers a push notification to a device. The gateway never delivers to a device." Uses for gateway-to-session delivery: `messaging:158` state `delivered`, `messaging:169,287` "Delivery and receipts" / "Delivery on a session", `operations:71` metric `messages_delivered_total` ("The number of receipts that the gateway received").

**M18. MSG-30's procedure needs several senders. Judgement call.** `messaging:377`: "Send 601 publish requests to account `a1` in one minute." MSG-29 caps one sender at 120 per minute, so the procedure needs at least six senders and does not say so.

**M19. Cross-reference ranges that miss their subject. Verified defect.**
- `connection:23`: "the groups, the commits and the application messages. End-to-end encryption has them: ENC-26 to ENC-90." The application message requirements ENC-7 and ENC-13 to ENC-15 lie below 26.
- `push:26` and `web-app:22` cite "CON-1 to CON-52" while Connection has CON-53 and CON-54.
- `web-app:23`: "the check of the connection token. Connection has it: CON-6 to CON-12." The token checks are CON-9 to CON-12, CON-31 to CON-34 and CON-41 to CON-54.

**M20. `id` means two things and `from` is not `sender`. Judgement call.** `messaging:345` (MSG-9) answers a publish request with "`id` and `sequence`" (the message identifier), while `messaging:380` (MSG-42) gives the `published` frame "`id` `r1`, a `message_id` and a `sequence`" (the request identifier). `messaging:368` names the sender field `from`, while 4.1 calls it "a sender".

**M21. "Operator credential in the `Authorization` header" is loose. Judgement call.** `messaging` 4.4 and 4.5 say the request "carries the operator credential in the `Authorization` header"; `security` 4.6 says the header "carries the key identifier" and the credential is a key pair.

## 2. Found consistent, do not break

- **Identifiers.** 322 requirements. Each identifier is unique in its file, no number is missing except those a file declares out of use (MSG-6, ENC-1, ENC-8 to ENC-12, ENC-16 to ENC-25, ENC-86 to ENC-88, PSH-27, WEB-19, WEB-22, SEC-16, SEC-20, SEC-28), every requirement has exactly one verification entry and every verification entry names an existing requirement.
- **Glossary.** 64 terms. Every section 3 row has the glossary definition word for word, every glossary term appears in at least one section 3, and the glossary's third column matches section 3 in both directions.
- **Decisions.** 74 rows, D-1 to D-74, no duplicates, "The next free number is D-75" is correct. Every status is one of the three the README claims (72 Decided, 2 Superseded). The numbers in D-3, D-4, D-10 to D-13, D-15, D-25, D-30, D-41 to D-43, D-50, D-52, D-62, D-65 and D-74 match the requirements they name.
- **Numbers and names.** Repeated values agree everywhere they appear: session, frame, message, key package and push limits, timers, lifetimes, retries, key lengths, close codes, status codes, header names, frame type names and identifier patterns.
- **Structure.** All seven files have the six sections in order, a `Domain:` and an `Identifier:` line, unique prefixes, captioned tables numbered in reading order and each referred to by number.
- **README claims.** The file table, reading sequence, state claims and the three rules hold.

## 3. Not checked

- The RFC numbers cited in `decisions.md` (9068, 9449, 9420, 9421, 9530, 9457, 8030, and in particular 9852 in D-69 and 10017 in D-38). There was no network access, and the last two looked unusual.
- Whether the `web-push` package behaves as the push spec assumes.
- Whether the verification procedures run in practice.
