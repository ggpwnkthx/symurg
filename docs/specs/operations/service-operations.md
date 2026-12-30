# Service operations

Domain: operations
Identifier: OPS

## 1. Purpose

This specification tells how an operator starts, watches and stops the gateway.
It gives the configuration, the health and readiness answers, the metrics, the shutdown and the clock of the gateway.
It also gives the data that the gateway keeps in its data directory.
An operator and the tests of the build use these behaviors.

## 2. Scope

This specification includes:

- the configuration from environment variables and the checks at start
- the health, readiness and metrics paths
- the shutdown of the gateway
- the clock that the gateway uses for expiry, retries and rate limits
- the data that the gateway keeps in its data directory

This specification does not include:

- the secrets and the rules for logs. Security controls has them: SEC-1 to SEC-36.
- the limits of sessions, messages and groups. Connection, Messaging and End-to-end encryption have them.
- the deployment, the packaging and the backup of the data directory. No specification includes them.

## 3. Terms

| Term | Definition |
| --- | --- |
| adapter | An adapter is the gateway component that sends push notifications to one platform. |
| audit event | An audit event is a record of a security relevant action that holds no secret. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| group | A group is the set of members that share one set of encryption keys. |
| heartbeat | A heartbeat is a frame that one side sends at a fixed interval to prove that the session is alive. |
| platform | A platform is the push service family of a device, for example APNs, FCM or Web Push. |
| provider | A provider is the push service of a platform that delivers push notifications to devices. |
| queue | The queue is the store of pending events, with one list for each member. |
| session | A session is the WebSocket connection of one member, from its upgrade to its close. |

## 4. Concepts

### 4.1 Configuration

The gateway reads its configuration from environment variables.
Each setting has a default or is necessary.
Every limit of the gateway is a setting with a default, and the maximum lifetime of a key package is a limit.
The window of a rate limit is one minute and is not a setting, and the frame limit of the runtime is not a setting.
If a necessary setting is missing or a setting is not valid, the gateway prints the name of the setting and stops.

### 4.2 Health and readiness

The path `/healthz` tells that the process is alive.
The path `/readyz` tells that the gateway accepts sessions and requests.
The gateway answers `/readyz` with status 503 during the start and during the shutdown.
It also answers with status 503 if it cannot read the metadata of the token issuer.

### 4.3 Metrics

The path `/metrics` gives the metrics of Table 1 in the Prometheus text format.
The answer carries no account identifier, no device identifier and no address.
Thus a metric tells how the gateway works and nothing about a person.

Table 1: The metrics of the gateway

| Metric | Type | Meaning |
| --- | --- | --- |
| `sessions_open` | gauge | The number of open sessions. |
| `sessions_rejected_total` | counter | The number of sessions that the gateway closed with a code of the 4xxx range. |
| `messages_published_total` | counter | The number of accepted publish requests. |
| `messages_delivered_total` | counter | The number of receipts that the gateway received. |
| `messages_expired_total` | counter | The number of pending events that expired. |
| `queue_pending` | gauge | The number of pending events in the queue. |
| `push_attempts_total` | counter | The number of attempts to send a push notification, by platform. |
| `push_sent_total` | counter | The number of push notifications that a provider accepted, by platform. |
| `push_failed_total` | counter | The number of push notifications that the gateway gave up, by platform. |
| `groups_active` | gauge | The number of groups, by kind. |
| `group_commits_total` | counter | The number of accepted commits. |
| `key_packages_available` | gauge | The number of key packages in the state `available`. |

### 4.4 Shutdown

On a stop signal, the gateway stops accepting new sessions and requests.
It closes the open sessions with code 1012 and finishes the requests that are in flight.
Then it stops.

### 4.5 The clock

The gateway reads the time from one clock for the expiry, the retries and the rate limits.
A test can replace that clock.
Thus a test can show the expiry and the retries without a real wait.

### 4.6 The data directory

The gateway keeps its data in one data directory.
The data directory holds the devices, the key packages, the groups, the pending events and the idempotency keys.
A restart of the gateway keeps the groups, their epoch and their members, and the pending events of each member.
The data directory holds no connection token and no sign-in session.
It holds no copy of a message after the pending events of the message are gone.

## 5. Requirements

### Configuration

- **OPS-1** The gateway must read its configuration from environment variables.
- **OPS-2** The gateway must stop at start if a necessary setting is missing or not valid.
- **OPS-3** The gateway must print the name of each setting that is missing or not valid.
- **OPS-13** The gateway must stop at start if the operator keys are not valid.

### Health and readiness

- **OPS-4** The gateway must answer the path `/healthz` with status 200 when the process is alive.
- **OPS-5** The gateway must answer the path `/readyz` with status 200 when it accepts sessions and requests.
- **OPS-6** The gateway must answer the path `/readyz` with status 503 during the start and the shutdown.
- **OPS-11** The gateway must answer the path `/readyz` with status 503 if it cannot read the metadata of the token issuer.
- **OPS-12** The gateway must refresh the metadata of the token issuer at least every hour.

### Metrics

- **OPS-7** The gateway must answer the path `/metrics` with the metrics of table 1 in the Prometheus text format.
- **OPS-8** The gateway must not put an account identifier, a device identifier or an address in a metric.

### Shutdown

- **OPS-9** On a stop signal, the gateway must finish the in-flight requests before it stops.

### The clock

- **OPS-10** The gateway must read the time for expiry, retries and rate limits from one replaceable clock.

### The data directory

- **OPS-14** The gateway must keep the members, the epoch and the pending events of each group in the data directory.
- **OPS-15** The gateway must keep no copy of a message in the data directory after its pending events are gone.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| OPS-1 | Start the gateway with the environment variable `ORIGIN_ALLOWLIST=https://app.example`. Send an upgrade request with that origin. Make sure that the gateway upgrades the request. |
| OPS-2 | Start the gateway without the setting for the data directory. Make sure that the gateway stops with a non-zero exit code. |
| OPS-3 | Start the gateway without the setting for the data directory. Make sure that the output names the setting `DATA_DIR`. |
| OPS-13 | Start the gateway with `OPERATOR_KEYS` set to a public key of 31 bytes. Make sure that the gateway stops and the output names the setting. |
| OPS-4 | Start the gateway. Send a `GET` request to `/healthz`. Make sure that the answer has status 200. |
| OPS-5 | Start the gateway and wait for the start. Send a `GET` request to `/readyz`. Make sure that the answer has status 200. |
| OPS-6 | Start the shutdown of the gateway. Send a `GET` request to `/readyz`. Make sure that the answer has status 503. |
| OPS-11 | Start the gateway with an issuer address that does not answer. Send a `GET` request to `/readyz`. Make sure that the answer has status 503. |
| OPS-12 | Start the gateway with a test issuer. Change the JWKS address in the metadata of the test issuer. Advance the clock by 1 hour. Send an `authenticate` frame with a token that the new key signed. Make sure that the gateway opens the session. |
| OPS-7 | Open a session, publish a message and read `/metrics`. Make sure that the answer has the lines `sessions_open 1`, `messages_published_total 1` and `queue_pending 1`. |
| OPS-8 | Open a session for account `a1` and device `d1`. Read `/metrics`. Make sure that the answer does not contain `a1` or `d1`. |
| OPS-9 | Start a publish request and send a stop signal to the gateway during the request. Make sure that the publish request gets status 202 and the gateway then stops. |
| OPS-10 | Replace the clock with a clock that is one hour ahead. Publish a message with a time to live of 1 second. Make sure that the message expires at once. |
| OPS-14 | Create a group, add a member with a commit and publish a message. Restart the gateway. Make sure that the group has epoch 1, two members and one pending event. |
| OPS-15 | Publish a message in the device group of `a1`. Let the device send a receipt. Read the data directory. Make sure that no file contains the application message of the publish request. |
