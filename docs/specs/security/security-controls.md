# Security controls

Domain: security
Identifier: SEC

## 1. Purpose

This specification gives the controls that protect the secrets, the accounts and the data of the product.
It tells how the gateway reads its secrets, what it writes to its logs and its audit events, and how it answers a rate limit.
It also gives the revocation of an account, the storage of credentials and the protection of data at rest.

## 2. Scope

This specification includes:

- the configuration of secrets and the checks at start
- the rules for logs and audit events
- the answers to rate limits and the revocation of an account
- the storage of credentials and the encryption of data at rest
- the transport to providers, the cross-origin answers and the size of a request body

This specification does not include:

- the check of the connection token and the limits of a session. Connection has them: CON-1 to CON-37.
- the publish policy and the limits of publishing. Messaging has them: MSG-1 to MSG-44.
- the device token and the web push subscription. Push notifications has them: PSH-1 to PSH-45.
- the encryption of the content of a message. End-to-end encryption has it: ENC-1 to ENC-25.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| audit event | An audit event is a record of a security relevant action that holds no secret. |
| connection token | A connection token is the short-lived credential that a client presents to open a session. |
| device | A device is a client installation that is registered to an account. |
| device token | A device token is the identifier that a push provider assigns to one device. |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| message | A message is the unit of content that a sender sends to an account on a topic. |
| operator credential | An operator credential is the credential that an operator presents to manage accounts and topic settings. |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. |
| publish credential | A publish credential is the credential that a publisher presents to send a message. |
| publish policy | The publish policy is the configured rules that tell which publish credential may send to which account and topic. |
| publisher | A publisher is a server-side service that sends messages to accounts with a publish credential. |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| session | A session is the WebSocket connection of one device, from authentication to its close. |
| topic settings | Topic settings are the lifetime and the history flag that an operator sets for one account and topic. |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. |

## 4. Concepts

### 4.1 Secure by default

A feature that needs a decision of the project owner stays off until the configuration turns it on.
The gateway rejects every connection token until a token issuer is configured.
The gateway rejects every publish request until the publish policy has a rule.
An empty origin allowlist permits no origin.
Thus a gateway with an empty configuration accepts no session and no message.

### 4.2 Secrets

A secret is a value that gives access to the product or to a provider.
A connection token, a publish credential, an operator credential, a device token and the credentials of the providers are secrets.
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
| `session_rejected` | The gateway closes a session because the connection token or the device is not permitted. |
| `account_revoked` | An operator revokes an account. |
| `device_registered` | A client registers a device or replaces its device token. |
| `device_key_changed` | A device replaces its device public key. |
| `topic_settings_changed` | An operator changes the settings of a topic. |
| `device_removed` | A client or the gateway removes a device. |
| `publish_rejected` | The gateway rejects a publish request. |
| `rate_limited` | The gateway answers with status 429 or closes a session with code 4429. |

### 4.4 Rate limits

A rate limit protects a resource from too many operations in a time window.
Connection has the limits of sessions, and Messaging has the limits of publishing.
Every rate limit is a configured value with a default.
When a limit is reached, the gateway answers with status 429 or closes the session with code 4429.
An answer with status 429 carries the `Retry-After` header.

### 4.5 Revocation of an account

An operator revokes an account with an HTTP `POST` request to the path `/v1/accounts/{account}/revocation`.
The request carries the operator credential in the `Authorization` header.
A revoked account cannot open a session.
The gateway removes the revocation with an HTTP `DELETE` request to the same path.

### 4.6 Credentials of publishers and operators

A publish credential or an operator credential is a random value of 32 bytes in hexadecimal form.
The configuration holds the SHA-256 hash of each credential and not the credential.
The gateway hashes the presented credential and compares the hash with the configuration.

## 5. Requirements

### Configuration and secrets

- **SEC-1** The gateway must read its secrets only from environment variables or from files with mode `0600`.
- **SEC-2** The gateway must refuse to start when a secret file has a mode other than `0600`.
- **SEC-3** The gateway must refuse to start when the publish policy or the origin allowlist is not valid.

### Logs

- **SEC-4** The gateway must write each log line as one JSON object with the keys `time`, `level` and `event`.
- **SEC-5** The gateway must not write a connection token, a publish credential or an operator credential to a log.
- **SEC-6** The gateway must not write a device token or a web push subscription to a log.
- **SEC-7** The gateway must not write the content of a message to a log.
- **SEC-8** The gateway must not write an `Authorization` header to a log.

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

### Credentials

- **SEC-16** The gateway must store only the SHA-256 hash of each publish credential and operator credential.

### Transport, origins and sizes

- **SEC-17** The gateway must verify the certificate of every connection to a provider.
- **SEC-18** The gateway must send the header `Access-Control-Allow-Origin` only for an origin in the allowlist.
- **SEC-19** The gateway must answer a request with status 413 if the body is larger than 128 KiB.
- **SEC-21** The gateway must answer a request for an unknown path with status 404.
- **SEC-22** The gateway must answer a request with a method that the path does not support with status 405.

### Data at rest

- **SEC-23** The gateway must not write the display text of a message to a log.

The number SEC-20 is out of use.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| SEC-1 | Start the gateway with a provider credential in an environment variable. Register a device of that platform and publish a message. Make sure that the test provider receives the credential from the gateway. |
| SEC-2 | Create a secret file with mode `0644` and start the gateway with it. Make sure that the gateway does not start and the output names the file. |
| SEC-3 | Start the gateway with a publish policy that is not valid JSON. Make sure that the gateway does not start and the output names the setting. |
| SEC-4 | Start the gateway, open a session and close it. Read the log. Make sure that each line is a JSON object with the keys `time`, `level` and `event`. |
| SEC-5 | Open a session with the connection token `token-marker-1`. Send a publish request with the credential `credential-marker-1`. Read the log. Make sure that the log does not contain `token-marker-1` or `credential-marker-1`. |
| SEC-6 | Register a device with the token `token-marker-2` and a web push subscription with the endpoint `https://endpoint-marker-1.example/push`. Read the log. Make sure that the log does not contain `token-marker-2` or `endpoint-marker-1`. |
| SEC-7 | Publish a message with the envelope `envelope-marker-2`. Read the log. Make sure that the log does not contain `envelope-marker-2`. |
| SEC-8 | Send a publish request with an `Authorization` header. Read the log. Make sure that no line has the key `authorization` or the key `headers`. |
| SEC-9 | Do each action of table 1 one time. Read the audit events. Make sure that the audit events have one event of each kind of table 1. |
| SEC-10 | Open a session for account `a1`. Read the audit event `session_opened`. Make sure that the event has the keys `time`, `event`, `account`, `address` and `result`. |
| SEC-11 | Open a session with the connection token `token-marker-3`. Read the audit event `session_opened`. Make sure that the event does not contain `token-marker-3`. |
| SEC-12 | Send 31 upgrade requests from one address in one minute. Make sure that the answer with status 429 has the header `Retry-After`. |
| SEC-13 | Send a `GET` request to `/v1/accounts/a1/revocation`. Make sure that the gateway answers with status 405. |
| SEC-14 | Send a revocation request without an `Authorization` header. Make sure that the gateway answers with status 401. |
| SEC-15 | Revoke account `a1`. Send a `DELETE` request to `/v1/accounts/a1/revocation`. Open a session for account `a1`. Make sure that the gateway opens the session. |
| SEC-16 | Read the configuration of the gateway. Make sure that it holds a SHA-256 hash for each credential and no credential in clear text. |
| SEC-17 | Configure the test provider with a self-signed certificate. Publish a message to a device of that provider. Make sure that the gateway records the result `unknown` and the provider receives nothing. |
| SEC-18 | Send a request with the `Origin` header of an origin that is not in the allowlist. Make sure that the answer has no `Access-Control-Allow-Origin` header. |
| SEC-19 | Send a publish request with a body of 131073 bytes. Make sure that the gateway answers with status 413. |
| SEC-21 | Send a `GET` request to `/v1/unknown`. Make sure that the gateway answers with status 404. |
| SEC-22 | Send a `PUT` request to `/v1/messages`. Make sure that the gateway answers with status 405. |
| SEC-23 | Publish a message with the display text `display-marker-2`. Read the log. Make sure that the log does not contain `display-marker-2`. |
