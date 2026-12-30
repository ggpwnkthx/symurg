# Connection

Domain: connection
Identifier: CON

## 1. Purpose

This specification tells how a member opens, keeps and closes a session with the gateway.
It gives the handshake, the check of the connection token, the proof of possession, the heartbeat and the limits of a session.
It also gives the frames of a session and the close codes that a member uses to decide what to do next.

## 2. Scope

This specification includes:

- the WebSocket upgrade and the origin check
- the check of the connection token and the proof of possession
- the binding of a session to a member
- the heartbeat, the idle timeout and the limits of a session
- the frames of a session and the close codes
- the shutdown of the gateway

This specification does not include:

- the registration of a device. Push notifications has it: PSH-1 to PSH-9.
- the groups, the commits and the application messages. End-to-end encryption has them: ENC-7, ENC-13 to ENC-15 and ENC-26 to ENC-90.
- the publish request, the queue and the receipts. Messaging has them: MSG-1 to MSG-63.
- the revocation of an account and the rules for logs and secrets. Security controls has them: SEC-1 to SEC-36.
- the health endpoint and the metrics. Service operations has them: OPS-1 to OPS-15.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| client | A client is the application on a client device. |
| client device | A client device is a device that holds a signature key and can be a member of a group. |
| close code | A close code is the number that tells why a session ended. |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. |
| device | A device is a client installation that is registered to an account. |
| frame | A frame is one unit of data that a session carries in one direction. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| heartbeat | A heartbeat is a frame that one side sends at a fixed interval to prove that the session is alive. |
| member | A member is a client device or a service that belongs to a group. |
| notifier | A notifier is a device that receives push notifications and holds no key. |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. |
| proof of possession | A proof of possession is the DPoP proof that the holder of a connection token sends with a request. |
| publish policy | The publish policy is the configured rules that tell which service may publish to which account and topic. |
| publisher | A publisher is anything that sends a notification on a channel that it has permission to publish to. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| scope | A scope is a permission value in a connection token that the gateway compares with its configured scope. |
| service | A service is a server-side sender that publishes notifications to accounts under the publish policy. |
| session | A session is the WebSocket connection of one member, from its upgrade to its close. |
| signature key | A signature key is the Ed25519 key pair that a member uses to sign its key packages, its commits, its messages and its proofs of possession. |
| token issuer | The token issuer is the OpenID Connect provider that signs the connection tokens. |

## 4. Concepts

### 4.1 The handshake

The member opens a session with an HTTP upgrade request to the path `/v1/connect`.
The gateway accepts the request only on an encrypted connection and only from an origin in its allowlist.
A browser sends the `Origin` header on every upgrade request, and a native client can omit it.
An empty allowlist permits no origin.
In a deployment with a reverse proxy, the proxy terminates TLS and sets the `X-Forwarded-Proto` header.
The gateway trusts that header only from the addresses of its configured proxies.
The gateway does not negotiate the `permessage-deflate` extension, because compression next to text that an attacker chooses can leak a secret.

### 4.2 The states of a session

The states of a session are `waiting`, `open` and `closed`.
A session is `waiting` from the upgrade until the gateway accepts the connection token.
A session is `open` from that moment until its close.
A session is `closed` after the close.
The gateway reads no frame other than `authenticate` in the state `waiting`.
Thus a session in the state `waiting` carries no member and receives no group event.

### 4.3 Authentication after the upgrade

The member sends its connection token in the first frame of the session.
The token does not appear in the URL of the upgrade request, because a URL can appear in the logs of proxies.
The gateway reads the public keys of the token issuer from the JWKS address of the issuer metadata.
It checks the signature, the type, the issuer, the audience, the algorithm, the scope, the `cnf` claim and the validity times of the token.
It accepts only the asymmetric algorithms of its configuration.
The account of a session is the subject of the connection token.
The `authenticate` frame of a device carries the token, the device identifier and the proof of possession.
The `authenticate` frame of a service carries the token and the proof of possession, and its subject is the identifier of the service.
If the check succeeds, the gateway answers with an `authenticated` frame and the session becomes `open`.
The `authenticated` frame carries the heartbeat interval, the session identifier, the account and the device identifier.
If the check fails, the gateway closes the session with a close code.
An open session closes when its token expires, and the member sends a new `authenticate` frame before that moment.

### 4.4 The proof of possession

A connection token carries the `cnf` claim with the `jkt` thumbprint of a key.
The key is the signature key of the member, and the thumbprint is the SHA-256 thumbprint of the public key.
The holder of the token sends a proof of possession with each request and with each `authenticate` frame.
The proof is a JWT with the type `dpop+jwt` and the claims `jti`, `htm`, `htu`, `iat` and `ath`.
The gateway verifies the signature of the proof with the public key of the thumbprint, and it verifies each claim.
The `htm` claim is the method of the request, or `GET` for the upgrade request of a session.
The `htu` claim is the URL of the request without its query, or the URL of `/v1/connect` for a session.
The `ath` claim is the base64url of the SHA-256 hash of the connection token.
The `iat` claim is not older than 60 seconds.
The gateway keeps each `jti` for 60 seconds and rejects a second use of the same `jti`.
The gateway accepts no token without a `cnf` claim.

### 4.5 The heartbeat

The gateway sends a `heartbeat` frame every 30 seconds on an open session.
The member answers each `heartbeat` frame with a `heartbeat_ack` frame.
A mobile network can drop a connection without a close frame, and the heartbeat finds such a session.
Thus the gateway closes a session that does not answer.

### 4.6 Close codes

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
| 4401 | The connection token or the proof of possession is absent or not valid. |
| 4403 | The account, the device or the service is not permitted. |
| 4408 | The `authenticate` frame does not arrive in time. |
| 4413 | A frame is too large. |
| 4429 | The session exceeds a rate limit. |

The runtime of the gateway closes a session with code 1009 when a frame is larger than 1 MiB, before the gateway reads the frame.
A member can open a new session after the codes 1001, 1012, 1013 and 4429.
A member needs a new connection token after the code 4401.

### 4.7 Backpressure

A session that reads slowly makes the gateway buffer the frames that it sends.
The gateway limits the unsent data of a session to 1 MiB.
When the unsent data exceeds that limit, the gateway closes the session with code 1013.
The pending events of the member stay in the queue, and the member receives them on its next session.

### 4.8 The frames of a session

Table 2 gives the frames of a session.

Table 2: The frames of a session

| Frame | Direction | Purpose |
| --- | --- | --- |
| `authenticate` | member to gateway | It presents a connection token and a proof of possession. |
| `authenticated` | gateway to member | It confirms the authentication and gives the session identifier. |
| `heartbeat` | gateway to member | It proves that the session is alive. |
| `heartbeat_ack` | member to gateway | It answers a heartbeat. |
| `publish` | member to gateway | It sends a message. |
| `published` | gateway to member | It confirms a message. |
| `create_group` | member to gateway | It creates a group. |
| `group_created` | gateway to member | It confirms a group. |
| `commit` | member to gateway | It changes the members or the keys of a group. |
| `commit_result` | gateway to member | It accepts or rejects a commit. |
| `event` | gateway to member | It carries a group event. |
| `receipt` | member to gateway | It confirms a group event. |
| `group_sync` | gateway to member | It gives the pending changes of a group. |
| `commit_invalid` | member to gateway | It reports that a commit of a group is not valid. |
| `error` | gateway to member | It rejects a frame of the member. |

Every frame is a JSON text frame with a `type` field, and a binary frame is not valid.
The gateway rejects a frame of the member with an `error` frame or a close code.
Messaging tells the frames of a message, and End-to-end encryption tells the frames of a group.

## 5. Requirements

### Handshake

- **CON-1** The gateway must accept a WebSocket upgrade request only at the path `/v1/connect`.
- **CON-2** The gateway must reject an upgrade request that does not arrive on an encrypted connection.
- **CON-3** If the `Origin` header is present, the gateway must reject the upgrade request when the origin is not in the allowlist.
- **CON-4** The gateway must answer with status 429 an upgrade request from an address that starts more than 30 sessions per minute.
- **CON-5** The gateway must answer with status 503 an upgrade request when 1000 sessions are in the state `waiting`.
- **CON-38** The gateway must not negotiate the `permessage-deflate` extension of a WebSocket upgrade request.

### Authentication of a session

- **CON-6** The member must send the connection token in an `authenticate` frame as the first frame of the session.
- **CON-7** If the first frame does not arrive in 5 seconds, the gateway must close the session with code 4408.
- **CON-8** If a frame arrives before authentication and is not an `authenticate` frame, the gateway must close the session with code 4400.
- **CON-9** The gateway must close the session with code 4401 if the connection token is absent, malformed, expired or not yet valid.
- **CON-10** The gateway must close the session with code 4401 if the token signature, issuer or audience is not valid.
- **CON-11** The gateway must close the session with code 4401 if the connection token names another signing algorithm.
- **CON-12** If no token issuer is configured, the gateway must close every session with code 4401.
- **CON-13** The gateway must close the session with code 4403 if the device is not registered to the account of the token.
- **CON-14** The gateway must bind an open session to the account of the token and to the device of the `authenticate` frame.
- **CON-15** The gateway must not send a group event to a session in the state `waiting`.
- **CON-16** If an account is revoked, the gateway must close every open session of the account with code 4403.
- **CON-17** The gateway must close the session with code 4403 if the connection token names a revoked account.
- **CON-31** The gateway must close the session with code 4401 if the token scope does not contain the configured scope.
- **CON-32** The gateway must close the session with code 4401 if the token lifetime exceeds 1 hour.
- **CON-33** The gateway must refresh the public keys of the token issuer at least every hour.
- **CON-34** The gateway must fetch the public keys again if a token names an unknown key identifier.
- **CON-35** The gateway must close an open session with code 4401 when its connection token expires.
- **CON-36** The gateway must replace the token of an open session that sends a valid `authenticate` frame for the same member.
- **CON-37** The gateway must close an open session with code 4401 if its `authenticate` frame has an invalid token or another member.
- **CON-39** The gateway must close a session without a device with code 4403 unless a publish policy rule names its subject.
- **CON-40** The gateway must close the session with code 4403 if the `authenticate` frame names a notifier.
- **CON-41** The gateway must close a session without a valid proof of possession with code 4401.
- **CON-42** The gateway must read the JWKS address of the issuer from its authorization server metadata.
- **CON-43** If the authorization server metadata is absent, the gateway must read the JWKS address from the OpenID Connect discovery document.
- **CON-44** The gateway must close a session with code 4401 if the metadata of the issuer cannot be read.
- **CON-45** The gateway must close a session with code 4401 if the type of the token is not `at+jwt` or `application/at+jwt`.
- **CON-50** When a device is removed, the gateway must close every open session of the device with code 4403.
- **CON-52** The gateway must bind an open session without a device to the service of the token.
- **CON-53** The gateway must close a session with code 4401 if its connection token has no `cnf.jkt` claim.
- **CON-54** The gateway must answer a request that carries a connection token with status 401 if the token has no `cnf.jkt` claim.

### The proof of possession

- **CON-46** The gateway must reject a proof of possession whose signature does not match the key of the `cnf.jkt` claim.
- **CON-47** The gateway must reject a proof of possession whose `htm`, `htu`, `iat` or `ath` claim is not valid for the request.
- **CON-48** The gateway must reject a proof of possession whose `jti` claim was used in the last 60 seconds.
- **CON-49** The gateway must answer a request with a connection token and without a valid proof of possession with status 401.

### Limits of a session

- **CON-18** The gateway must close a new session with code 4429 when the account already has 10 open sessions.
- **CON-19** The gateway must close a session with code 4413 when a frame is larger than 64 KiB and at most 1 MiB.
- **CON-20** The gateway must close a session with code 4400 if a frame is not a JSON object with a `type` field.
- **CON-21** The gateway must close a session with code 4400 if a frame is binary.
- **CON-22** The gateway must close a session with code 4429 when the member sends more than 120 frames per minute.
- **CON-23** The gateway must close a session with code 1013 when its unsent data exceeds 1 MiB.
- **CON-30** The gateway must close a session with code 4400 if a frame has an unknown type.
- **CON-51** The gateway must not count a receipt or a heartbeat acknowledgement toward the limit of frames of a session.

### Heartbeat

- **CON-24** The gateway must send a `heartbeat` frame every 30 seconds on every open session.
- **CON-25** The member must answer each `heartbeat` frame with a `heartbeat_ack` frame.
- **CON-26** If an open session sends no frame for 45 seconds, the gateway must close it with code 1001.

### End of a session

- **CON-27** When a session closes, the gateway must keep the pending events of its member in the queue.
- **CON-28** On shutdown, the gateway must close every open session with code 1012.
- **CON-29** On shutdown, the gateway must stop accepting upgrade requests before it closes the sessions.

Refer to PSH-4 to PSH-6 of Push notifications for the registration of a device.
Refer to ENC-26 to ENC-38 of End-to-end encryption for the key packages of a member.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| CON-1 | Start the gateway. Send an upgrade request to `/v1/other`. Make sure that the gateway answers with status 404 and does not upgrade. |
| CON-2 | Send an upgrade request over plain HTTP to a gateway with no trusted proxy. Make sure that the gateway answers with status 403 and does not upgrade. |
| CON-3 | Configure an allowlist with one origin. Send an upgrade request with an `Origin` header of another origin. Make sure that the gateway answers with status 403 and does not upgrade. |
| CON-4 | Send 31 upgrade requests from one address in one minute. Make sure that the last request gets status 429. |
| CON-5 | Open 1000 sessions from 34 addresses in less than 5 seconds and send no `authenticate` frame. Send one more upgrade request from another address. Make sure that the request gets status 503. |
| CON-38 | Send an upgrade request with the header `Sec-WebSocket-Extensions: permessage-deflate`. Make sure that the answer has no `Sec-WebSocket-Extensions` header. |
| CON-6 | Open a session. Send an `authenticate` frame with a valid connection token and a registered client device. Make sure that the gateway answers with an `authenticated` frame. |
| CON-7 | Open a session. Send no frame for 5 seconds. Make sure that the gateway closes the session with code 4408. |
| CON-8 | Open a session. Send a `heartbeat` frame as the first frame. Make sure that the gateway closes the session with code 4400. |
| CON-9 | Open a session. Send an `authenticate` frame with an expired connection token. Make sure that the gateway closes the session with code 4401. |
| CON-10 | Open a session. Send an `authenticate` frame with a connection token that another key signed. Make sure that the gateway closes the session with code 4401. |
| CON-11 | Configure the algorithm `EdDSA`. Send an `authenticate` frame with a token that names the algorithm `none`. Make sure that the gateway closes the session with code 4401. |
| CON-12 | Start the gateway without a token issuer. Send an `authenticate` frame with a well formed token. Make sure that the gateway closes the session with code 4401. |
| CON-13 | Open a session with a valid token for account `a1` and device `d9`, which is not registered to `a1`. Make sure that the gateway closes the session with code 4403. |
| CON-14 | Open a session for account `a1` and device `d1`. Publish a message to account `a2`. Make sure that the session of `d1` receives no group event. |
| CON-15 | Open a session and send no `authenticate` frame. Publish a message at once to the device group of account `a1`, which has device `d1`. Make sure that the session receives no frame. |
| CON-16 | Open two sessions for account `a1`. Revoke account `a1`. Make sure that both sessions close with code 4403. |
| CON-17 | Revoke account `a1`. Open a session with a valid, unexpired token for account `a1`. Make sure that the gateway closes the session with code 4403. |
| CON-31 | Configure the scope `gateway`. Send an `authenticate` frame with a token whose scope is `openid`. Make sure that the gateway closes the session with code 4401. |
| CON-32 | Send an `authenticate` frame with a token whose `exp` is 2 hours after `iat`. Make sure that the gateway closes the session with code 4401. |
| CON-33 | Start the gateway with a test issuer. Rotate the key of the test issuer. Advance the clock by 1 hour. Send an `authenticate` frame with a token that the new key signed. Make sure that the gateway opens the session. |
| CON-34 | Start the gateway with a test issuer. Rotate the key of the test issuer. Send an `authenticate` frame with a token that the new key signed. Make sure that the gateway fetches the keys again and opens the session. |
| CON-35 | Open a session with a token that expires in 60 seconds. Advance the clock by 61 seconds. Make sure that the gateway closes the session with code 4401. |
| CON-36 | Open a session for account `a1` and device `d1` with a token that expires in 60 seconds. Send an `authenticate` frame for `a1` and `d1` with a token that expires in 1 hour. Advance the clock by 61 seconds. Make sure that the session stays open. |
| CON-37 | Open a session for account `a1` and device `d1`. Send an `authenticate` frame for device `d2`. Make sure that the gateway closes the session with code 4401. |
| CON-39 | Open a session with a valid token of account `a1` and send an `authenticate` frame without a device. Make sure that the gateway closes the session with code 4403. |
| CON-40 | Open a session with a valid token for account `a1`. Send an `authenticate` frame that names a notifier of `a1`. Make sure that the gateway closes the session with code 4403. |
| CON-41 | Open a session. Send an `authenticate` frame with a valid connection token and no proof of possession. Make sure that the gateway closes the session with code 4401. |
| CON-42 | Start the gateway with a test issuer that serves authorization server metadata. Read the request log of the test issuer. Make sure that the gateway requested `/.well-known/oauth-authorization-server` and the `jwks_uri` of the metadata. |
| CON-43 | Start the gateway with a test issuer that serves only the OpenID Connect discovery document. Send an `authenticate` frame with a valid token. Make sure that the gateway opens the session. |
| CON-44 | Start the gateway with an issuer address that does not answer. Send an `authenticate` frame with a well formed token. Make sure that the gateway closes the session with code 4401. |
| CON-45 | Send an `authenticate` frame with a valid token whose `typ` header is `JWT`. Make sure that the gateway closes the session with code 4401. |
| CON-50 | Open a session for device `d1` of account `a1`. Remove device `d1`. Make sure that the session closes with code 4403. |
| CON-52 | Open a session with a valid token of service `p1` and send an `authenticate` frame without a device. Make sure that the `authenticated` frame names `p1`. |
| CON-46 | Send an `authenticate` frame with a token that has a `cnf.jkt` claim and a proof of possession that another key signed. Make sure that the gateway closes the session with code 4401. |
| CON-47 | Send an `authenticate` frame with a token that has a `cnf.jkt` claim and a proof of possession whose `htm` claim is `POST`. Make sure that the gateway closes the session with code 4401. |
| CON-48 | Send an `authenticate` frame with a valid proof of possession. Send the same frame on a second session. Make sure that the second session closes with code 4401. |
| CON-49 | Send a request with a valid connection token and no `DPoP` header. Make sure that the gateway answers with status 401. |
| CON-53 | Open a session. Send an `authenticate` frame with a valid token that has no `cnf` claim. Make sure that the gateway closes the session with code 4401. |
| CON-54 | Send a request with a valid token that has no `cnf` claim. Make sure that the gateway answers with status 401. |
| CON-18 | Open 10 sessions for account `a1`. Open an eleventh session for account `a1`. Make sure that the gateway closes the eleventh session with code 4429. |
| CON-19 | Open a session. Send a frame of 65537 bytes. Make sure that the gateway closes the session with code 4413. |
| CON-20 | Open a session. Send a frame with the text `[]`. Make sure that the gateway closes the session with code 4400. |
| CON-21 | Open a session. Send a binary frame. Make sure that the gateway closes the session with code 4400. |
| CON-22 | Open a session. Send 121 `publish` frames in one minute. Make sure that the gateway closes the session with code 4429. |
| CON-23 | Open a session and do not read from it. Publish messages to its account until the unsent data exceeds 1 MiB. Make sure that the gateway closes the session with code 1013. |
| CON-30 | Open a session. Send a frame with the type `subscribe`. Make sure that the gateway closes the session with code 4400. |
| CON-51 | Open a session. Send 200 `heartbeat_ack` frames and 200 `receipt` frames in one minute. Make sure that the session stays open. |
| CON-24 | Open a session. Wait 30 seconds. Make sure that the gateway sends a `heartbeat` frame. |
| CON-25 | Open a session and answer its first `heartbeat` frame with a `heartbeat_ack` frame. Make sure that the session stays open for 60 seconds. |
| CON-26 | Open a session and answer its first `heartbeat` frame. Send no frame for 45 seconds. Make sure that the gateway closes the session with code 1001. |
| CON-27 | Publish a message to account `a1`. Close the session of device `d1` before it sends a receipt. Open a new session for device `d1`. Make sure that the new session receives the group event. |
| CON-28 | Open a session. Stop the gateway. Make sure that the session closes with code 1012. |
| CON-29 | Start the shutdown of a gateway with one open session. Send an upgrade request. Make sure that the gateway does not upgrade the request. |
