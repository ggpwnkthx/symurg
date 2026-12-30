# Decisions

This file lists the decisions that the requirements contain.
The project owner answered the questions of the first draft and then asked for the `web-push` package and a Home Screen flow on iOS.
The rows with the basis `Statement of the project owner` come from those answers and that request.
The orchestrator made the rows with the basis `Decision of the orchestrator` and accepted the recommendations of the writer for the other rows.
The project owner can change each decision.

Each row gives the basis of its decision, thus a reader can see who made it.

The column "Status" has one of these values:

- "Decided", with the date of the decision.
- "Needs the project owner". Only the project owner can decide the question. The row names the requirement that holds until then.

If a decision changes, change the requirements that the row names, then write the new date in the last column.
A number in this file does not change. The next free number is D-56.

The column "Basis" gives the reason of each decision:

- "Statement of the project owner" tells that the project owner gave the answer.
- "Decision of the orchestrator" tells that the orchestrator selected the answer.
- "Recommendation of the writer of the specification" tells that the writer recommended the answer and the orchestrator accepted it.
- "Design rule" refers to the design rules in the [list of specifications](README.md).

## 1. Connection

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-1 | The client sends the connection token in the first frame of the session, and the token stays out of the URL. | Design rule 2. A URL can appear in the logs of proxies. | CON-6, CON-7 and CON-8 of Connection. | Decided 2026-12-30 |
| D-2 | The gateway accepts a session only on an encrypted connection and only from an origin in the allowlist. | Design rule 1. An empty allowlist then permits no origin. | CON-2 and CON-3 of Connection. | Decided 2026-12-30 |
| D-3 | The limits of a session are 30 sessions per minute per address, 1000 waiting sessions, 10 sessions per account, 64 KiB per frame, 120 frames per minute, 1 MiB of unsent data and a frame limit of 1 MiB in the runtime. | Recommendation of the writer of the specification. No load measurement exists, so each value is a first estimate. | CON-4, CON-5, CON-18, CON-19, CON-22 and CON-23 of Connection. | Decided 2026-12-30 |
| D-4 | The `authenticate` frame has 5 seconds to arrive, the heartbeat interval is 30 seconds and the idle timeout is 45 seconds. | Recommendation of the writer of the specification. A mobile network drops a connection silently, and these values find it in about one minute. | CON-7, CON-24 and CON-26 of Connection. | Decided 2026-12-30 |
| D-5 | The close codes are 1000, 1001, 1009, 1011, 1012, 1013 and the codes from 4400 to 4429 of Table 1 of Connection. | Recommendation of the writer of the specification. A code in the 4xxx range tells a client what to do next. | CON-7 to CON-23 of Connection. | Decided 2026-12-30 |
| D-6 | Every frame is a JSON text frame with a `type` field, and a binary frame is not valid. | Recommendation of the writer of the specification. A JSON frame is the same on every platform. | CON-20, CON-21 and CON-30 of Connection. | Decided 2026-12-30 |
| D-7 | The connection token is an OpenID Connect OAuth2 access token, and the issuer, the audience, the scope and the algorithms are settings. | Statement of the project owner. The project owner named OpenID OAuth2, and the issuer is a setting of the deployment. | CON-9 to CON-12, CON-31, CON-33 and CON-34 of Connection. | Decided 2026-12-30 |
| D-8 | The target is a proof of concept: one gateway process with its own data directory, and the limits of D-3 and D-13 are first estimates. | Statement of the project owner. The project owner named the proof of concept as the target. | CON-4, CON-5 and CON-18 of Connection and MSG-29 and MSG-30 of Messaging. | Decided 2026-12-30 |
| D-30 | The maximum lifetime of a connection token is 1 hour, and the gateway refreshes the public keys of the issuer at least every hour. | Recommendation of the writer of the specification. A short lifetime limits the use of a stolen token, and the value is a first estimate. | CON-32 and CON-33 of Connection. | Decided 2026-12-30 |
| D-31 | An open session closes when its token expires, and a client renews it with a new `authenticate` frame for the same device. | Recommendation of the writer of the specification. A session then never outlives the token that opened it. | CON-35 to CON-37 of Connection. | Decided 2026-12-30 |

## 2. Messaging

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-9 | A publisher sends a message with `POST /v1/messages`, and the gateway answers 202, 400, 401, 403, 404, 409, 413 or 429. | Recommendation of the writer of the specification. A REST request fits a server-side publisher. | MSG-1 to MSG-9 of Messaging. | Decided 2026-12-30 |
| D-10 | The delivery is at least one time: at most 32 messages without a receipt are in flight, and the gateway sends a message again after 30 seconds. | Recommendation of the writer of the specification. A receipt can be lost, and a client removes a duplicate by identifier. | MSG-22 and MSG-25 of Messaging. | Decided 2026-12-30 |
| D-11 | The gateway keeps each idempotency key of a sender for 24 hours. | Recommendation of the writer of the specification. A sender repeats a message after a network error, not after a day. | MSG-11 to MSG-13 of Messaging. | Decided 2026-12-30 |
| D-12 | The gateway requests a push notification if a device has no open session or if a receipt does not arrive in 30 seconds. | Recommendation of the writer of the specification. A session on a mobile network can be open and unusable. | MSG-27 and MSG-28 of Messaging. | Decided 2026-12-30 |
| D-13 | The rate limits of sending are 120 messages per minute for one sender and 600 messages per minute for one recipient account. | Recommendation of the writer of the specification. No load measurement exists, so each value is a first estimate. | MSG-29 and MSG-30 of Messaging. | Decided 2026-12-30 |
| D-14 | A publisher sends with a publish credential and a rule of the publish policy, and a client with an open session can send a message to any account and topic. | Statement of the project owner. The project owner named servers and clients as senders and accepted the open rule for the proof of concept. | MSG-3, MSG-4 and MSG-38 of Messaging. | Decided 2026-12-30 |
| D-15 | The default lifetime of a topic is 7 days, an operator sets the lifetime of each topic, and the maximum is 30 days. | Statement of the project owner. The project owner named 7 days and a setting per topic, and the maximum is a recommendation of the writer. | MSG-7, MSG-31 to MSG-37 and MSG-44 of Messaging. | Decided 2026-12-30 |
| D-16 | History is off by default, and an operator sets the history flag of each topic. | Statement of the project owner. The project owner named the default and a setting per topic. | MSG-16 of Messaging and ENC-16 to ENC-25 of End-to-end encryption. | Decided 2026-12-30 |
| D-32 | A client sends a message with a `publish` frame, and the gateway answers with a `published` frame or an `error` frame. | Recommendation of the writer of the specification. A frame keeps the session open after a rejected message. | MSG-38 to MSG-43 of Messaging. | Decided 2026-12-30 |

## 3. End-to-end encryption

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-26 | Every message is encrypted on the sender with a fresh content key, and the sender wraps the content key with HPKE for each device of the recipient account. | Statement of the project owner. The project owner required end-to-end encryption always and accepted the scheme that the writer recommended. | ENC-1 to ENC-25 of End-to-end encryption. | Decided 2026-12-30 |
| D-29 | The gateway gives the public keys of an account to every client with a valid token and writes an audit event when a key changes. A log of keys is not in the product, and two persons verify keys outside the product. | Recommendation of the writer of the specification. A sender needs the keys of the recipient, and a false key from the gateway stays a risk. | ENC-2 and ENC-3 of End-to-end encryption. | Decided 2026-12-30 |
| D-33 | A client reads the history copies through `/v1/history`, at most 100 in one answer, and adds a wrapped key through `/v1/history/{message_id}/keys`. | Recommendation of the writer of the specification. The gateway cannot give a content key to a device that registers later. | ENC-18 to ENC-25 of End-to-end encryption. | Decided 2026-12-30 |

## 4. Push notifications

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-17 | The gateway tries a push notification again after 1, 2, 4, 8 and 16 seconds and stops after five attempts. | Design rule 5. A provider can fail for a short time. | PSH-15 to PSH-18 of Push notifications. | Decided 2026-12-30 |
| D-18 | The gateway sends one push notification for the newest pending message of each device and topic. | Recommendation of the writer of the specification. A device without a session can have many pending messages. | PSH-13 and PSH-22 of Push notifications. | Decided 2026-12-30 |
| D-19 | The gateway accepts a web push endpoint only from a host in the allowlist and never from a private, loopback or link-local address. | Design rule 1. The endpoint comes from the client, and the gateway sends a request to it. | PSH-19 and PSH-20 of Push notifications. | Decided 2026-12-30 |
| D-20 | The gateway stores device tokens in encrypted form. | Design rule 2. A copy of the data directory then gives no device token. | PSH-23 of Push notifications. | Decided 2026-12-30 |
| D-21 | The push payload shows a generic text by default, and a sender can give a display text of at most 128 characters for a message. | Statement of the project owner. The project owner named the default and the option for each message. | PSH-11, PSH-12 and PSH-24 to PSH-27 of Push notifications. | Decided 2026-12-30 |
| D-22 | The platforms are APNs, FCM and Web Push. | Statement of the project owner. The project owner named iOS, Android and Web Push. | PSH-3 of Push notifications. | Decided 2026-12-30 |
| D-34 | The gateway sends every Web Push notification with the `web-push` package, which encrypts the payload and signs the VAPID request. | Statement of the project owner. The project owner asked for the npm package `web-push`. | PSH-21 and PSH-35 of Push notifications. | Decided 2026-12-30 |
| D-39 | The gateway accepts a web push subscription as a token with `endpoint` and `keys`, and it stores the token in that shape. It accepts `expirationTime` and ignores it. | Recommendation of the writer of the specification. The package rejects the flat shape of the first draft, and a browser sends the standard shape. | PSH-28 to PSH-30 of Push notifications. | Decided 2026-12-30 |
| D-40 | The gateway checks a web push endpoint at registration and again before each send: the scheme is `https`, the host is in the allowlist and is not an IP address, and no resolved address is private, loopback or link-local. | Recommendation of the writer of the specification. The package checks none of these, and a host can resolve to another address after the registration. | PSH-19, PSH-20 and PSH-31 to PSH-34 of Push notifications. | Decided 2026-12-30 |
| D-41 | The gateway maps each answer of a Web Push request to a result as table 2 of Push notifications gives it, takes the wait time of `rate_limited` from the `Retry-After` header of the answer and ends a request that is inactive for 10 seconds. | Recommendation of the writer of the specification. The package classifies no answer, and the mapping follows RFC 8030 and the status table of Apple. | PSH-39 and PSH-43 to PSH-44 of Push notifications. | Decided 2026-12-30 |
| D-42 | The gateway sends the seconds until the expiry of the message as the `TTL` header, the urgency `high` and a payload of at most 3993 bytes. | Recommendation of the writer of the specification. The package checks no size and sends a default time to live of four weeks. A push notification tells a person about a new message, so it goes out with the highest urgency. | PSH-36 to PSH-38 of Push notifications. | Decided 2026-12-30 |
| D-43 | The gateway sends the topic as the `Topic` header of a Web Push notification only if the topic matches `[A-Za-z0-9_-]{1,32}`. Otherwise it sends no `Topic` header, and two topics never share one header. | Recommendation of the writer of the specification. A topic of Messaging can contain a dot and can be longer than 32 characters, and the package refuses such a header. | PSH-22, PSH-41 and PSH-42 of Push notifications. | Decided 2026-12-30 |
| D-44 | The gateway stops at start if the VAPID subject is not an `https` or `mailto` URL with a host other than `localhost`. | Recommendation of the writer of the specification. The package refuses another subject, and Apple refuses a subject on `localhost`. | PSH-40 of Push notifications. | Decided 2026-12-30 |
| D-50 | The gateway rejects a web push subscription with status 400 if the `p256dh` does not decode to 65 bytes or the `auth` decodes to fewer than 16 bytes. | Decision of the orchestrator. The package refuses such a token at every send, so the gateway refuses it at registration. | PSH-28 of Push notifications. | Decided 2026-12-30 |
| D-51 | If the check of a web push endpoint before a send fails, the gateway records the result `unknown`, sends no request and keeps the device registered. | Decision of the orchestrator. The retries then run the check again. | PSH-34 of Push notifications. | Decided 2026-12-30 |
| D-52 | The gateway stops at start if the VAPID public key or private key is not base64url without padding, or if the public key does not decode to 65 bytes or the private key does not decode to 32 bytes. | Decision of the orchestrator. The package refuses a key with padding or with a character outside the base64url alphabet. | PSH-40 of Push notifications. | Decided 2026-12-30 |

## 5. Security controls

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-23 | The audit events are the nine events of Table 1 of Security controls. | Recommendation of the writer of the specification. An operator needs to see who opened a session and who changed a device or a topic. | SEC-9 of Security controls. | Decided 2026-12-30 |
| D-24 | An operator revokes an account with `POST /v1/accounts/{account}/revocation` and an operator credential. | Recommendation of the writer of the specification. A revocation must not depend on the issuer of the connection token. | SEC-13 to SEC-15 of Security controls. | Decided 2026-12-30 |
| D-25 | The body of a request is at most 128 KiB, and the envelope of a message is at most 48 KiB. | Design rule 4. A limit protects the memory of the gateway, and a frame of 64 KiB holds the envelope. | SEC-19 of Security controls and ENC-7 of End-to-end encryption. | Decided 2026-12-30 |

## 6. Service operations

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-27 | The metrics are the nine metrics of Table 1 of Service operations, without an account identifier, a device identifier or an address. | Design rule 2. A metric is copied into dashboards and alerts. | OPS-7 and OPS-8 of Service operations. | Decided 2026-12-30 |
| D-28 | The gateway reads the time for expiry, retries and rate limits from one replaceable clock. | Recommendation of the writer of the specification. A test can then show an expiry without a real wait. | OPS-10 of Service operations. | Decided 2026-12-30 |

## 7. Web app

| Number | Decision | Basis | Requirements | Status |
| --- | --- | --- | --- | --- |
| D-35 | An iOS user adds the website to the Home Screen, opens the web app from there and grants the notification permission there. | Statement of the project owner. The project owner asked for an easy way for iOS users. | WEB-7 to WEB-13 of Web app. | Decided 2026-12-30 |
| D-36 | The web app is a minimal page for the proof of concept: install guidance, permission, subscription, device registration and the display of a notification. It is not a messaging client: no session, no message list and no sign-in. | Decision of the orchestrator. The proof of concept needs a page that receives one push notification and nothing more. | WEB-1 to WEB-27 of Web app. | Decided 2026-12-30 |
| D-37 | The gateway serves the static files of the web app from its own origin. | Decision of the orchestrator. A page on the origin of the gateway needs no second server and no cross-origin request. | WEB-1 to WEB-3 of Web app. | Decided 2026-12-30 |
| D-38 | The page gets its connection token from a field in which the person pastes one. | Decision of the orchestrator. The proof of concept has no sign-in. | WEB-18 and WEB-22 of Web app. | Decided 2026-12-30 |
| D-45 | The gateway serves the page at `/`, the web app manifest at `/manifest.json`, the service worker at `/sw.js` with the scope `/`, two PNG icons and the VAPID public key at `/vapid-public-key.json`. The manifest has `display` `standalone`. | Recommendation of the writer of the specification. A service worker at the root covers the page, and a manifest with `display` `standalone` makes a Home Screen web app. | WEB-1 to WEB-6 of Web app. | Decided 2026-12-30 |
| D-46 | The page finds iOS in the User-Agent string, treats `navigator.standalone` or the display mode `standalone` as installed, and shows the steps for the Home Screen in the state `install`. | Recommendation of the writer of the specification. iOS has no `beforeinstallprompt` event, so the page must find the state itself. | WEB-7 to WEB-9 of Web app. | Decided 2026-12-30 |
| D-55 | The page also treats a device as iOS when `navigator.platform` is `MacIntel` and `navigator.maxTouchPoints` is greater than 1. | Decision of the orchestrator. Safari on an iPad reports a Macintosh User-Agent, and an iPad user needs the steps for the Home Screen. | WEB-8 of Web app. | Decided 2026-12-30 |
| D-47 | A tap on the control `Enable notifications` asks for the notification permission and then subscribes and registers the device. The page shows the message of its state, and table 2 of Web app gives the seven states. | Recommendation of the writer of the specification. Apple asks for a gesture, and a page that fails in silence gives the person no way to continue. | WEB-10 to WEB-23 of Web app. | Decided 2026-12-30 |
| D-48 | The page subscribes and registers the device again each time it opens. It removes a subscription that the browser refuses or that has expired, and then it subscribes again. | Recommendation of the writer of the specification. iOS has no `pushsubscriptionchange` event, and iOS can delete the data of a site that the person does not open for some time. | WEB-14, WEB-16 and WEB-20 of Web app. | Decided 2026-12-30 |
| D-49 | The service worker shows a notification with the title `New message` for every push and focuses or opens the web app when the person taps it. | Recommendation of the writer of the specification. iOS revokes the permission of a web app that shows no notification. | WEB-24 to WEB-27 of Web app. | Decided 2026-12-30 |
| D-53 | The page keeps its device key pair in the local storage of the browser and sends the same device public key with every registration as long as the stored key exists. | Decision of the orchestrator. A new key pair on every open would write a `device_key_changed` audit event each time. | WEB-19 of Web app. | Decided 2026-12-30 |
| D-54 | The page shows the token field in the states `ready`, `token` and `failed`. In the states `token` and `failed` it also shows the control `Enable notifications`, and a tap on the control registers the device again. | Decision of the orchestrator. The person can paste the token before the first tap and can try again without a reload. | WEB-10, WEB-22 and WEB-23 of Web app. | Decided 2026-12-30 |
