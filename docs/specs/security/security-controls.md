# Security controls

Domain: security
Identifier: SEC

## 1. Purpose

This specification gives the controls that protect the secrets, the accounts and the data of the product.
It tells how the gateway reads its secrets, what it writes to its logs and its audit events, and how it answers a rate limit.
It also gives the revocation of an account, the signature of operator requests, the transport and the headers of the answers.

## 2. Scope

This specification includes:

- the configuration of secrets and the checks at start
- the rules for logs and audit events
- the answers to rate limits and the revocation of an account
- the operator credential and the signature of operator requests
- the transport to providers, the answers, the headers and the size of a request body

This specification does not include:

- the check of the connection token and the limits of a session. Connection has them: CON-1 to CON-54.
- the publish policy, the grants and the limits of publishing. Messaging has them: MSG-1 to MSG-63.
- the device token and the web push subscription. Push notifications has them: PSH-1 to PSH-49.
- the encryption of the content of a message. End-to-end encryption has it: ENC-2 to ENC-90.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| application message | An application message is the encrypted message that a member sends in a group. |
| audit event | An audit event is a record of a security relevant action that holds no secret. |
| client | A client is the application on a client device. |
| client device | A client device is a device that holds a signature key and can be a member of a group. |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. |
| credential | A credential is the connection token that a leaf carries to prove the identity of its member. |
| device | A device is a client installation that is registered to an account. |
| device token | A device token is the identifier that a push provider assigns to one device. |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| grant | A grant is the permission that lets a sender send messages to an account. |
| member | A member is a client device or a service that belongs to a group. |
| message | A message is the unit of content that a sender sends to a recipient on a topic. |
| operator credential | An operator credential is the key pair that an operator uses to sign its requests. |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. |
| proof of possession | A proof of possession is the DPoP proof that the holder of a connection token sends with a request. |
| publish policy | The publish policy is the configured rules that tell which service may publish to which account and topic. |
| publisher | A publisher is anything that sends a notification on a channel that it has permission to publish to. |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| service | A service is a server-side sender that publishes notifications to accounts under the publish policy. |
| session | A session is the WebSocket connection of one member, from its upgrade to its close. |
| sign-in session | A sign-in session is the server-side record that links a browser cookie to the connection token of an account. |
| signature key | A signature key is the Ed25519 key pair that a member uses to sign its key packages, its commits, its messages and its proofs of possession. |
| topic settings | Topic settings are the lifetime that an operator sets for one account and topic. |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. |

## 4. Concepts

### 4.1 Secure by default

A feature that needs a decision of the project owner stays off until the configuration turns it on.
The gateway rejects every connection token until a token issuer is configured.
The gateway rejects every publish request of a service until the publish policy has a rule.
An empty origin allowlist permits no origin.
The gateway accepts no connection token that is not bound to the key of its member with the `cnf.jkt` claim.
The gateway accepts no key package without a connection token that is bound to the signature key of its leaf.
Thus a gateway with an empty configuration accepts no session and no message.

### 4.2 Secrets

A secret is a value that gives access to the product or to a provider.
A connection token, a proof of possession, a device token, the private key of an operator credential and the credentials of the providers are secrets.
The gateway reads its secrets from environment variables or from files that only the owner can read.
A secret does not appear in a log, in an audit event, in a metric or in an answer of the gateway.

### 4.3 Logs and audit events

The gateway writes each log line as one JSON object.
The object has the keys `time`, `level`, `event` and the fields of the event.
The gateway also writes an audit event for each security relevant action.
Table 1 gives the audit events.
An audit event holds the time, the event, the account, the address and the result.
It holds no secret and no content of a message.

Table 1: The audit events

| Event | Action |
| --- | --- |
| `session_opened` | The gateway accepts a connection token and opens a session. |
| `session_rejected` | The gateway closes a session because the connection token or the member is not permitted. |
| `account_revoked` | An operator revokes an account. |
| `device_registered` | A client registers a device or replaces its device token. |
| `device_key_changed` | A device replaces its signature key. |
| `topic_settings_changed` | An operator changes the settings of a topic. |
| `device_removed` | A client or the gateway removes a device. |
| `publish_rejected` | The gateway rejects a publish request. |
| `rate_limited` | The gateway answers with status 429 or closes a session with code 4429. |
| `grant_changed` | An account or an operator sets or removes a grant. |
| `group_created` | A member creates a group. |
| `member_added` | A commit adds a member to a group. |
| `member_removed` | A commit removes a member from a group. |

### 4.4 Rate limits

A rate limit protects a resource from too many operations in a time window.
Connection has the limits of sessions, Messaging has the limits of publishing, and End-to-end encryption has the limits of groups.
Every rate limit is a configured value with a default.
When a limit is reached, the gateway answers with status 429 or closes the session with code 4429.
An answer with status 429 carries the `Retry-After` header.

### 4.5 Revocation of an account

An operator revokes an account with an HTTP `POST` request to the path `/v1/accounts/{account}/revocation`.
The request carries the key identifier of the operator credential in the `Authorization` header.
A revoked account cannot open a session, register a device, publish a key package or set a grant.
The gateway accepts no message from a revoked account and no message for it.
The gateway sends no push notification to the devices of a revoked account.
The gateway removes the revocation with an HTTP `DELETE` request to the same path.

### 4.6 The operator credential

An operator credential is an Ed25519 key pair that an operator uses to sign its requests.
The configuration holds the public keys of the operators with a key identifier.
The operator signs each request with the scheme of HTTP Message Signatures.
The headers `Signature-Input` and `Signature` cover the method, the target URI, the authority and the digest of the body.
The signature carries the key identifier, the algorithm `ed25519`, the time of creation and a nonce.
The gateway rejects a signature that is older than 60 seconds or that uses a nonce for the second time.
The `Authorization` header of an operator request carries the key identifier.

## 5. Requirements

### Configuration and secrets

- **SEC-1** The gateway must read its secrets only from environment variables or from files with mode `0600`.
- **SEC-2** The gateway must refuse to start when a secret file has a mode other than `0600`.
- **SEC-3** The gateway must refuse to start when the publish policy or the origin allowlist is not valid.
- **SEC-36** The gateway must store the public keys of the operators and no private key of an operator.
- **SEC-35** The gateway must keep the sign-in sessions in memory and not in the data directory.

### Logs

- **SEC-4** The gateway must write each log line as one JSON object with the keys `time`, `level` and `event`.
- **SEC-5** The gateway must not write a connection token or a proof of possession to a log.
- **SEC-6** The gateway must not write a device token or a web push subscription to a log.
- **SEC-7** The gateway must not write the content of a message to a log.
- **SEC-8** The gateway must not write an `Authorization` header to a log.
- **SEC-23** The gateway must not write the display text of a message to a log.

### Audit events

- **SEC-9** The gateway must write an audit event for each action in table 1.
- **SEC-10** An audit event must hold the time, the event, the account, the address and the result.
- **SEC-11** An audit event must not hold a secret or the content of a message.

### Answers to rate limits

- **SEC-12** The gateway must answer a request with the header `Retry-After` when the answer has status 429.

### Revocation of an account

- **SEC-13** The gateway must accept a revocation only at the path `/v1/accounts/{account}/revocation` with the method `POST`.
- **SEC-14** The gateway must answer a revocation request without a valid operator credential with status 401.
- **SEC-15** The gateway must keep a revocation until an operator removes it with the method `DELETE`.
- **SEC-26** The gateway must not accept a session, a device registration, a key package or a grant for a revoked account.
- **SEC-27** The gateway must not accept a message from a revoked account or a message for a revoked account.

### The operator credential

- **SEC-24** The gateway must reject an operator request whose signature is not valid for its method, target and body digest.
- **SEC-25** The gateway must reject an operator request whose signature is older than 60 seconds or whose nonce was used before.

The numbers SEC-16, SEC-20 and SEC-28 are out of use.

### Transport, origins, headers and sizes

- **SEC-17** The gateway must verify the certificate of every connection to a provider.
- **SEC-18** The gateway must send the header `Access-Control-Allow-Origin` only for an origin in the allowlist.
- **SEC-19** The gateway must answer a request with status 413 if the body is larger than 128 KiB.
- **SEC-21** The gateway must answer a request for an unknown path with status 404.
- **SEC-22** The gateway must answer a request with a method that the path does not support with status 405.
- **SEC-29** The gateway must not offer a TLS version below 1.3.
- **SEC-30** The gateway must send the header `Strict-Transport-Security` with every answer on an encrypted connection.
- **SEC-31** The gateway must send the header `Cache-Control: no-store` with every answer to a request that carries a connection token.
- **SEC-32** The gateway must answer an error with the content type `application/problem+json` and the keys `type`, `title`, `status` and `detail`.
- **SEC-33** The gateway must send the headers `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer` with every file of the web app.
- **SEC-34** The gateway must send the header `Content-Security-Policy` with `default-src 'self'` with the page of the web app.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| SEC-1 | Start the gateway with a provider credential in an environment variable. Register a device of that platform and publish a message. Make sure that the test provider receives the credential from the gateway. |
| SEC-2 | Create a secret file with mode `0644` and start the gateway with it. Make sure that the gateway does not start and the output names the file. |
| SEC-3 | Start the gateway with a publish policy that is not valid JSON. Make sure that the gateway does not start and the output names the setting. |
| SEC-36 | Read the configuration and the data directory of the gateway. Make sure that the configuration holds the public keys of the operators and no private key. |
| SEC-35 | Sign in. Stop the gateway and start it again. Send a `POST` request to `/v1/webapp/registration` with the old cookie. Make sure that the gateway answers with status 401. |
| SEC-4 | Start the gateway, open a session and close it. Read the log. Make sure that each line is a JSON object with the keys `time`, `level` and `event`. |
| SEC-5 | Open a session with the connection token `token-marker-1` and a proof of possession that contains `proof-marker-1`. Read the log. Make sure that the log does not contain `token-marker-1` or `proof-marker-1`. |
| SEC-6 | Register a device with the token `token-marker-2` and a web push subscription with the endpoint `https://endpoint-marker-1.example/push`. Read the log. Make sure that the log does not contain `token-marker-2` or `endpoint-marker-1`. |
| SEC-7 | Publish a message with the marker `message-marker-2` in its application message. Read the log. Make sure that the log does not contain `message-marker-2`. |
| SEC-8 | Send a publish request with an `Authorization` header. Read the log. Make sure that no line has the key `authorization` or the key `headers`. |
| SEC-23 | Publish a message with the display text `display-marker-2`. Read the log. Make sure that the log does not contain `display-marker-2`. |
| SEC-9 | Do each action of table 1 one time. Read the audit events. Make sure that the audit events have one event of each kind of table 1. |
| SEC-10 | Open a session for account `a1`. Read the audit event `session_opened`. Make sure that the event has the keys `time`, `event`, `account`, `address` and `result`. |
| SEC-11 | Open a session with the connection token `token-marker-3`. Read the audit event `session_opened`. Make sure that the event does not contain `token-marker-3`. |
| SEC-12 | Send 31 upgrade requests from one address in one minute. Make sure that the answer with status 429 has the header `Retry-After`. |
| SEC-13 | Send a `GET` request to `/v1/accounts/a1/revocation`. Make sure that the gateway answers with status 405. |
| SEC-14 | Send a revocation request without an `Authorization` header. Make sure that the gateway answers with status 401. |
| SEC-15 | Revoke account `a1`. Send a signed `DELETE` request to `/v1/accounts/a1/revocation`. Open a session for account `a1`. Make sure that the gateway opens the session. |
| SEC-26 | Revoke account `a1`. Register a device for `a1`, publish a key package for `a1` and set a grant for `a1` with a token of `a1`. Make sure that each request gets status 403. |
| SEC-27 | Revoke account `a1`. Send a publish request with a token of `a1` and a publish request to `a1` from service `p1`. Make sure that both requests get status 403. |
| SEC-24 | Send a signed `PUT` request for topic settings whose body was changed after the signature. Make sure that the gateway answers with status 401. |
| SEC-25 | Send a signed `PUT` request for topic settings. Send the same request again. Send a request whose `created` parameter is 61 seconds old. Make sure that the second and the third request get status 401. |
| SEC-17 | Configure the test provider with a self-signed certificate. Publish a message to a device of that provider. Make sure that the gateway records the result `unknown` and the provider receives nothing. |
| SEC-18 | Send a request with the `Origin` header of an origin that is not in the allowlist. Make sure that the answer has no `Access-Control-Allow-Origin` header. |
| SEC-19 | Send a publish request with a body of 131073 bytes. Make sure that the gateway answers with status 413. |
| SEC-21 | Send a `GET` request to `/v1/unknown`. Make sure that the gateway answers with status 404. |
| SEC-22 | Send a `PUT` request to `/v1/messages`. Make sure that the gateway answers with status 405. |
| SEC-29 | Connect to the gateway with TLS 1.2. Make sure that the handshake fails. |
| SEC-30 | Send a `GET` request to `/` over HTTPS. Make sure that the answer has the header `Strict-Transport-Security` with `max-age=31536000`. |
| SEC-31 | Read `/v1/accounts/a1/key-packages` with a token. Make sure that the answer has the header `Cache-Control: no-store`. |
| SEC-32 | Send a publish request without a token. Make sure that the answer has the content type `application/problem+json` and a body with the keys `type`, `title`, `status` and `detail`. |
| SEC-33 | Send a `GET` request to `/`. Make sure that the answer has the headers `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`. |
| SEC-34 | Send a `GET` request to `/`. Make sure that the answer has the header `Content-Security-Policy` with `default-src 'self'`. |
