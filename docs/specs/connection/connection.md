# Connection

Domain: connection
Identifier: CON

## 1. Purpose

This specification tells how a client opens, keeps and closes a session with the gateway.
It gives the handshake, the check of the connection token, the heartbeat and the limits of a session.
It also gives the close codes that a client uses to decide what to do next.

## 2. Scope

This specification includes:

- the WebSocket upgrade and the origin check
- the check of the connection token and the binding of a session to an account and a device
- the heartbeat, the idle timeout and the limits of a session
- the close codes and the shutdown of the gateway

This specification does not include:

- the format, the queue and the delivery of messages. Messaging has it: MSG-1 to MSG-44.
- the device public key and the envelope. End-to-end encryption has them: ENC-1 to ENC-25.
- the registration of a device. Push notifications has it: PSH-1 to PSH-9.
- the revocation of an account and the rules for logs and secrets. Security controls has them: SEC-1 to SEC-23.
- the health endpoint and the metrics. Service operations has them: OPS-1 to OPS-10.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| client | A client is the application on a device that opens a session with the gateway. |
| close code | A close code is the number that tells why a session ended. |
| connection token | A connection token is the short-lived credential that a client presents to open a session. |
| device | A device is a client installation that is registered to an account. |
| frame | A frame is one unit of data that a session carries in one direction. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| heartbeat | A heartbeat is a frame that one side sends at a fixed interval to prove that the session is alive. |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| scope | A scope is a permission value in a connection token that the gateway compares with its configured scope. |
| session | A session is the WebSocket connection of one device, from authentication to its close. |
| token issuer | The token issuer is the OpenID Connect provider that signs the connection tokens. |

## 4. Concepts

### 4.1 The handshake

The client opens a session with an HTTP upgrade request to the path `/v1/connect`.
The gateway accepts the request only on an encrypted connection and only from an origin in its allowlist.
A browser sends the `Origin` header on every upgrade request, and a native client can omit it.
An empty allowlist permits no origin.
In a deployment with a reverse proxy, the proxy terminates TLS and sets the `X-Forwarded-Proto` header.
The gateway trusts that header only from the addresses of its configured proxies.

### 4.2 The states of a session

The states of a session are `waiting`, `open` and `closed`.
A session is `waiting` from the upgrade until the gateway accepts the connection token.
A session is `open` from that moment until its close.
A session is `closed` after the close.
The gateway reads no frame other than `authenticate` in the state `waiting`.
Thus a session in the state `waiting` carries no account and receives no message.

### 4.3 Authentication after the upgrade

The client sends its OpenID Connect access token in the first frame of the session.
The token does not appear in the URL of the upgrade request, because a URL can appear in the logs of proxies.
The gateway reads the public keys of the token issuer from the JWKS address of the issuer.
It checks the signature, the issuer, the audience, the algorithm, the scope and the validity times of the token.
It accepts only the asymmetric algorithms of its configuration.
The account of a session is the subject of the connection token.
The `authenticate` frame also carries the device identifier of the client.
If the check succeeds, the gateway answers with an `authenticated` frame and the session becomes `open`.
The `authenticated` frame carries the heartbeat interval and the session identifier.
If the check fails, the gateway closes the session with a close code.
An open session closes when its token expires, and the client sends a new `authenticate` frame before that moment.

### 4.4 The heartbeat

The gateway sends a `heartbeat` frame every 30 seconds on an open session.
The client answers each `heartbeat` frame with a `heartbeat_ack` frame.
A mobile network can drop a connection without a close frame, and the heartbeat finds such a session.
Thus the gateway closes a session that does not answer.

### 4.5 Close codes

Table 1 gives the close codes of a session.

Table 1: The close codes of a session

| Code | Meaning |
| --- | --- |
| 1000 | The session ends normally. |
| 1001 | The session does not answer the heartbeat. |
| 1009 | The runtime closes a frame that is larger than 1 MiB. |
| 1011 | The gateway meets an internal error. |
| 1012 | The gateway restarts. |
| 1013 | The session receives data too slowly. |
| 4400 | A frame is not valid. |
| 4401 | The connection token is absent or not valid. |
| 4403 | The account or the device is not permitted. |
| 4408 | The `authenticate` frame does not arrive in time. |
| 4413 | A frame is too large. |
| 4429 | The session exceeds a rate limit. |

The runtime of the gateway closes a session with code 1009 when a frame is larger than 1 MiB, before the gateway reads the frame.
A client can open a new session after the codes 1001, 1012, 1013 and 4429.
A client needs a new connection token after the code 4401.

### 4.6 Backpressure

A session that reads slowly makes the gateway buffer the frames that it sends.
The gateway limits the unsent data of a session to 1 MiB.
When the unsent data exceeds that limit, the gateway closes the session with code 1013.
The pending messages of the device stay in the queue, and the device receives them on its next session.

## 5. Requirements

### Handshake

- **CON-1** The gateway must accept a WebSocket upgrade request only at the path `/v1/connect`.
- **CON-2** The gateway must reject an upgrade request that does not arrive on an encrypted connection.
- **CON-3** If the `Origin` header is present, the gateway must reject the upgrade request when the origin is not in the allowlist.
- **CON-4** The gateway must answer with status 429 an upgrade request from an address that starts more than 30 sessions per minute.
- **CON-5** The gateway must answer with status 503 an upgrade request when 1000 sessions are in the state `waiting`.

### Authentication of a session

- **CON-6** The client must send the connection token in an `authenticate` frame as the first frame of the session.
- **CON-7** If the first frame does not arrive in 5 seconds, the gateway must close the session with code 4408.
- **CON-8** If a frame arrives before authentication and is not an `authenticate` frame, the gateway must close the session with code 4400.
- **CON-9** The gateway must close the session with code 4401 if the connection token is absent, malformed, expired or not yet valid.
- **CON-10** The gateway must close the session with code 4401 if the token signature, issuer or audience is not valid.
- **CON-11** The gateway must close the session with code 4401 if the connection token names another signing algorithm.
- **CON-12** If no token issuer is configured, the gateway must close every session with code 4401.
- **CON-13** The gateway must close the session with code 4403 if the device is not registered to the account of the token.
- **CON-14** The gateway must bind an open session to the account of the token and to the device of the `authenticate` frame.
- **CON-15** The gateway must not send a message to a session in the state `waiting`.
- **CON-16** If an account is revoked, the gateway must close every open session of the account with code 4403.
- **CON-17** The gateway must close the session with code 4403 if the connection token names a revoked account.
- **CON-31** The gateway must close the session with code 4401 if the token scope does not contain the configured scope.
- **CON-32** The gateway must close the session with code 4401 if the token lifetime exceeds 1 hour.
- **CON-33** The gateway must refresh the public keys of the token issuer at least every hour.
- **CON-34** The gateway must fetch the public keys again if a token names an unknown key identifier.
- **CON-35** The gateway must close an open session with code 4401 when its connection token expires.
- **CON-36** The gateway must replace the token of an open session that sends a valid `authenticate` frame for the same device.
- **CON-37** The gateway must close an open session with code 4401 if its `authenticate` frame has an invalid token or another device.

### Limits of a session

- **CON-18** The gateway must close a new session with code 4429 when the account already has 10 open sessions.
- **CON-19** The gateway must close a session with code 4413 when a frame is larger than 64 KiB and at most 1 MiB.
- **CON-20** The gateway must close a session with code 4400 if a frame is not a JSON object with a `type` field.
- **CON-21** The gateway must close a session with code 4400 if a frame is binary.
- **CON-22** The gateway must close a session with code 4429 when the client sends more than 120 frames per minute.
- **CON-23** The gateway must close a session with code 1013 when its unsent data exceeds 1 MiB.
- **CON-30** The gateway must close a session with code 4400 if a frame has an unknown type.

### Heartbeat

- **CON-24** The gateway must send a `heartbeat` frame every 30 seconds on every open session.
- **CON-25** The client must answer each `heartbeat` frame with a `heartbeat_ack` frame.
- **CON-26** If an open session sends no frame for 45 seconds, the gateway must close it with code 1001.

### End of a session

- **CON-27** When a session closes, the gateway must keep the pending messages of its device in the queue.
- **CON-28** On shutdown, the gateway must close every open session with code 1012.
- **CON-29** On shutdown, the gateway must stop accepting upgrade requests before it closes the sessions.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| CON-1 | Start the gateway. Send an upgrade request to `/v1/other`. Make sure that the gateway answers with status 404 and does not upgrade. |
| CON-2 | Send an upgrade request over plain HTTP to a gateway with no trusted proxy. Make sure that the gateway answers with status 403 and does not upgrade. |
| CON-3 | Configure an allowlist with one origin. Send an upgrade request with an `Origin` header of another origin. Make sure that the gateway answers with status 403 and does not upgrade. |
| CON-4 | Send 31 upgrade requests from one address in one minute. Make sure that the last request gets status 429. |
| CON-5 | Open 1000 sessions and send no `authenticate` frame. Send one more upgrade request. Make sure that the request gets status 503. |
| CON-6 | Open a session. Send an `authenticate` frame with a valid connection token and a registered device. Make sure that the gateway answers with an `authenticated` frame. |
| CON-7 | Open a session. Send no frame for 5 seconds. Make sure that the gateway closes the session with code 4408. |
| CON-8 | Open a session. Send a `heartbeat` frame as the first frame. Make sure that the gateway closes the session with code 4400. |
| CON-9 | Open a session. Send an `authenticate` frame with an expired connection token. Make sure that the gateway closes the session with code 4401. |
| CON-10 | Open a session. Send an `authenticate` frame with a connection token that another key signed. Make sure that the gateway closes the session with code 4401. |
| CON-11 | Configure the algorithm `EdDSA`. Send an `authenticate` frame with a token that names the algorithm `none`. Make sure that the gateway closes the session with code 4401. |
| CON-12 | Start the gateway without a token issuer. Send an `authenticate` frame with a well formed token. Make sure that the gateway closes the session with code 4401. |
| CON-13 | Open a session with a valid token for account `a1` and device `d9`, which is not registered to `a1`. Make sure that the gateway closes the session with code 4403. |
| CON-14 | Open a session for account `a1` and device `d1`. Publish a message to account `a2`. Make sure that the session of `d1` receives no message. |
| CON-15 | Open a session and send no `authenticate` frame. Publish a message to the account of its token. Make sure that the session receives no frame. |
| CON-16 | Open two sessions for account `a1`. Revoke account `a1`. Make sure that both sessions close with code 4403. |
| CON-17 | Revoke account `a1`. Open a session with a valid, unexpired token for account `a1`. Make sure that the gateway closes the session with code 4403. |
| CON-31 | Configure the scope `gateway`. Send an `authenticate` frame with a token whose scope is `openid`. Make sure that the gateway closes the session with code 4401. |
| CON-32 | Send an `authenticate` frame with a token whose `exp` is 2 hours after `iat`. Make sure that the gateway closes the session with code 4401. |
| CON-33 | Start the gateway with a test issuer. Rotate the key of the test issuer. Advance the clock by 1 hour. Send an `authenticate` frame with a token that the new key signed. Make sure that the gateway opens the session. |
| CON-34 | Start the gateway with a test issuer. Rotate the key of the test issuer. Send an `authenticate` frame with a token that the new key signed. Make sure that the gateway fetches the keys again and opens the session. |
| CON-35 | Open a session with a token that expires in 60 seconds. Advance the clock by 61 seconds. Make sure that the gateway closes the session with code 4401. |
| CON-36 | Open a session for account `a1` and device `d1` with a token that expires in 60 seconds. Send an `authenticate` frame for `a1` and `d1` with a token that expires in 1 hour. Advance the clock by 61 seconds. Make sure that the session stays open. |
| CON-37 | Open a session for account `a1` and device `d1`. Send an `authenticate` frame for device `d2`. Make sure that the gateway closes the session with code 4401. |
| CON-18 | Open 10 sessions for account `a1`. Open an eleventh session for account `a1`. Make sure that the gateway closes the eleventh session with code 4429. |
| CON-19 | Open a session. Send a frame of 65537 bytes. Make sure that the gateway closes the session with code 4413. |
| CON-20 | Open a session. Send a frame with the text `[]`. Make sure that the gateway closes the session with code 4400. |
| CON-21 | Open a session. Send a binary frame. Make sure that the gateway closes the session with code 4400. |
| CON-22 | Open a session. Send 121 frames in one minute. Make sure that the gateway closes the session with code 4429. |
| CON-23 | Open a session and do not read from it. Publish messages to its account until the unsent data exceeds 1 MiB. Make sure that the gateway closes the session with code 1013. |
| CON-30 | Open a session. Send a frame with the type `subscribe`. Make sure that the gateway closes the session with code 4400. |
| CON-24 | Open a session. Wait 30 seconds. Make sure that the gateway sends a `heartbeat` frame. |
| CON-25 | Open a session and answer its first `heartbeat` frame with a `heartbeat_ack` frame. Make sure that the session stays open for 60 seconds. |
| CON-26 | Open a session and answer its first `heartbeat` frame. Send no frame for 45 seconds. Make sure that the gateway closes the session with code 1001. |
| CON-27 | Publish a message to account `a1`. Close the session of device `d1` before it sends a receipt. Open a new session for device `d1`. Make sure that the new session receives the message. |
| CON-28 | Open a session. Stop the gateway. Make sure that the session closes with code 1012. |
| CON-29 | Start the shutdown of a gateway with one open session. Send an upgrade request. Make sure that the gateway does not upgrade the request. |
