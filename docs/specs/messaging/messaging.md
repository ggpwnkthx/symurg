# Messaging

Domain: messaging
Identifier: MSG

## 1. Purpose

This specification tells how a sender sends a message to an account and how the gateway gives it to the devices of that account.
It gives the publish request, the publish frame of a client, the publish policy, the topic settings, the queue, the sequence numbers and the receipts.
It also gives the push fallback and the rate limits that protect an account from too many messages.

## 2. Scope

This specification includes:

- the publish request of a publisher and the publish frame of a client
- the publish policy, the idempotency key and the sequence numbers
- the topic settings of an account
- the queue of pending messages for each device
- the delivery on a session, the receipts and the repeated delivery
- the push fallback and the rate limits of sending

This specification does not include:

- the handshake, the heartbeat and the close codes. Connection has them: CON-1 to CON-37.
- the envelope, the device public keys and the history copies. End-to-end encryption has them: ENC-1 to ENC-25.
- the registration of a device and the push payload. Push notifications has them: PSH-1 to PSH-27.
- the storage of secrets and the rules for logs. Security controls has them: SEC-1 to SEC-23.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| client | A client is the application on a device that opens a session with the gateway. |
| device | A device is a client installation that is registered to an account. |
| envelope | An envelope is the encrypted content of a message together with the content key wrapped for each recipient device. |
| frame | A frame is one unit of data that a session carries in one direction. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| history copy | A history copy is the copy of a message that the gateway keeps for devices that register later. |
| idempotency key | An idempotency key is the identifier that a sender assigns to a message so that a repeated message creates one message. |
| message | A message is the unit of content that a sender sends to an account on a topic. |
| operator credential | An operator credential is the credential that an operator presents to manage accounts and topic settings. |
| pending message | A pending message is a message that waits in the queue until a device sends a receipt or the message expires. |
| publish credential | A publish credential is the credential that a publisher presents to send a message. |
| publish policy | The publish policy is the configured rules that tell which publish credential may send to which account and topic. |
| publisher | A publisher is a server-side service that sends messages to accounts with a publish credential. |
| push notification | A push notification is the notice that a provider shows on a device that has no active session. |
| queue | The queue is the store of pending messages, with one list for each device. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| receipt | A receipt is the frame that a client sends after it stores a message. |
| sender | The sender of a message is the account of the client or the publish credential that sent it. |
| sequence number | A sequence number is the number that orders the messages of one account and topic. |
| session | A session is the WebSocket connection of one device, from authentication to its close. |
| topic | A topic is the name that separates the messages of an account into streams. |
| topic settings | Topic settings are the lifetime and the history flag that an operator sets for one account and topic. |

## 4. Concepts

### 4.1 The message

A message has an identifier, a sender, an account, a topic, a sequence number, an envelope and an expiry time.
The sender gives the account, the topic, the envelope, an idempotency key, and it can give a time to live and a display text.
The gateway gives the identifier and the sequence number.
A topic matches the pattern `[a-z0-9][a-z0-9._-]{0,63}`.
An account identifier matches the pattern `[A-Za-z0-9_-]{1,64}`.

### 4.2 Two ways to send a message

A publisher sends a message with an HTTP `POST` request to the path `/v1/messages`.
The request carries the publish credential in the `Authorization` header.
The body is a JSON object with the keys `to`, `topic`, `envelope` and `idempotency_key`, and the optional keys `ttl_seconds` and `display_text`.
A client sends a message with a `publish` frame on its open session.
The frame has the same keys and the key `id` for the request identifier.
The gateway applies the same checks to both, and the sender of a `publish` frame is the account of the session.

### 4.3 The publish policy

The publish policy is a list of rules for publish credentials.
Each rule gives a publish credential, an account pattern and a list of topics.
A rule with the account `*` permits every account, and a rule with the topic `*` permits every topic.
The gateway accepts a publish request only if one rule permits the credential, the account and the topic.
An empty policy permits no publish request.
A client with an open session can send a message to any account and topic.

### 4.4 Topic settings

Topic settings are the lifetime and the history flag of one account and topic.
An operator sets them with an HTTP `PUT` request to the path `/v1/accounts/{account}/topics/{topic}`.
The request carries the operator credential in the `Authorization` header.
The body is a JSON object with the keys `ttl_seconds` and `history`.
The account reads the settings of its topics with an HTTP `GET` request to the same path and its connection token.
The default lifetime is 7 days and the default history flag is off.
The lifetime of a message is the lifetime of its topic, or the shorter time to live that the sender gives.
The gateway keeps a history copy of each message of a topic that has history on.

### 4.5 The states of a pending message

Table 1 gives the states of a pending message.

Table 1: The states of a pending message

| State | Definition |
| --- | --- |
| `queued` | The message waits in the queue for the device. |
| `delivered` | The device sent a receipt, and the gateway removed the message from the queue. |
| `expired` | The time to live ended before the device sent a receipt, and the gateway removed the message from the queue. |

### 4.6 The queue

The queue holds one list of pending messages for each device.
When the gateway accepts a message, it adds one pending message for each device of the account.
A device that registers later does not receive the pending messages of the other devices.
It receives the history copies of the topics with history on.
Thus each device receives every pending message at least one time, in the order of the sequence numbers.

### 4.7 Delivery and receipts

The gateway sends the pending messages of a device on its open session, in the order of the sequence numbers.
The client stores a message and then sends a receipt with the identifier of the message.
The gateway then removes the pending message of that device from the queue.
At most 32 messages without a receipt are in flight on one session.
If a receipt does not arrive in 30 seconds, the gateway sends the message again.
Thus a client can receive one message more than one time, and it stores the message only one time.

### 4.8 Sequence numbers

Each account and topic has its own sequence numbers.
The numbers start at 1 and increase by 1 for each accepted message.
A gap in the sequence numbers of a topic shows a message that the queue no longer holds.

### 4.9 Push fallback

A device without an open session cannot receive a message on a session.
The gateway then requests a push notification for the message.
The gateway also requests a push notification if a session does not send a receipt in 30 seconds.
Refer to PSH-10 to PSH-18 of Push notifications for the sending of the push notification.

### 4.10 Idempotency

A sender can repeat a message after a network error.
The idempotency key makes the repeated message give the same message.
The gateway keeps each idempotency key of a sender for 24 hours.
An idempotency key is a string of 1 to 128 printable characters.

### 4.11 The answers to a client

The gateway answers an accepted `publish` frame with a `published` frame.
The `published` frame carries the request identifier, the message identifier and the sequence number.
The gateway answers a rejected `publish` frame with an `error` frame, and the session stays open.
The `error` frame carries the request identifier, a code and the status of the failed check.
The codes are `bad_request`, `unauthorized`, `forbidden`, `not_found`, `conflict`, `too_large` and `rate_limited`.

## 5. Requirements

### Publish requests

- **MSG-1** The gateway must accept a publish request only at the path `/v1/messages` with the method `POST`.
- **MSG-2** The gateway must answer a publish request without a valid publish credential with status 401.
- **MSG-3** The gateway must answer a publish request with status 403 if no rule permits the credential, the account and the topic.
- **MSG-4** If the publish policy is empty, the gateway must answer every publish request with status 403.
- **MSG-5** The gateway must answer a publish request with status 400 if the account identifier or the topic has an invalid format.
- **MSG-7** The gateway must answer a publish request with status 400 if the time to live exceeds the lifetime of the topic.
- **MSG-8** The gateway must answer a publish request with status 404 if the account has no registered device.
- **MSG-9** The gateway must answer a valid publish request with status 202 and the identifier and the sequence number.
- **MSG-10** The gateway must assign a unique identifier to every message.

The number MSG-6 is out of use.

### Idempotency

- **MSG-11** If a sender repeats an idempotency key with the same envelope, the gateway must return the first message identifier.
- **MSG-12** If a sender repeats an idempotency key with another envelope, the gateway must answer with status 409.
- **MSG-13** The gateway must keep each idempotency key for 24 hours.

### Topic settings

- **MSG-31** The gateway must accept topic settings at the path `/v1/accounts/{account}/topics/{topic}` with the methods `PUT` and `GET`.
- **MSG-32** The gateway must answer a topic settings request without a valid operator credential with status 401.
- **MSG-33** The gateway must answer a topic settings request with status 400 if the lifetime exceeds 30 days.
- **MSG-34** For a topic without settings, the gateway must use a lifetime of 7 days and no history.
- **MSG-35** The lifetime of a message must be the lifetime of its topic if the sender gives no time to live.
- **MSG-36** The lifetime of a message must be the time to live of the sender if that time is shorter.
- **MSG-37** The gateway must answer a `GET` request for topic settings with the settings of the topic.
- **MSG-44** The gateway must answer a `GET` request for topic settings without a valid connection token with status 401.

### Sequence numbers and the queue

- **MSG-14** The gateway must give each accepted message the next sequence number of its account and topic.
- **MSG-15** The gateway must add one pending message to the queue for each device of the account.
- **MSG-16** The gateway must not add a pending message for a device that registers after the gateway accepts the message.
- **MSG-17** The gateway must keep a pending message in the queue until the device sends a receipt or the message expires.
- **MSG-18** When a message expires, the gateway must remove its pending messages from the queue.
- **MSG-19** The gateway must not send a push notification for an expired message.

### Delivery on a session

- **MSG-20** The gateway must send the pending messages of a device on its session in sequence order.
- **MSG-21** The gateway must send each message in a `message` frame with its identifier, sender, topic, sequence number, envelope and expiry time.
- **MSG-22** The gateway must not send more than 32 messages without a receipt on one session.
- **MSG-23** The client must send a receipt for a message after it stores the message.
- **MSG-24** When the gateway receives a receipt, it must remove the pending message of that device from the queue.
- **MSG-25** The gateway must send a pending message again if its receipt does not arrive in 30 seconds.
- **MSG-26** The gateway must ignore a receipt for a message that is not in the queue for the device.

### Push fallback

- **MSG-27** If a device has no open session, the gateway must request a push notification for each new message.
- **MSG-28** If a receipt does not arrive in 30 seconds, the gateway must request a push notification for the message.

### Rate limits of sending

- **MSG-29** The gateway must reject a message when its sender sends more than 120 messages per minute.
- **MSG-30** The gateway must reject a message when its recipient account receives more than 600 messages per minute.

### The publish frame of a client

- **MSG-38** The gateway must use the account of the session as the sender of a `publish` frame.
- **MSG-39** The gateway must apply the format, lifetime, device, idempotency and envelope checks to each `publish` frame.
- **MSG-40** The gateway must answer an accepted `publish` frame with a `published` frame.
- **MSG-41** The gateway must answer a rejected `publish` frame with an `error` frame and keep the session open.
- **MSG-42** The `published` frame must carry the request identifier, the message identifier and the sequence number.
- **MSG-43** The `error` frame must carry the request identifier, a code and the status of the failed check.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| MSG-1 | Send a `GET` request to `/v1/messages`. Make sure that the gateway answers with status 405. |
| MSG-2 | Send a publish request without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-3 | Configure a rule for credential `c1`, account `a1` and topic `alerts`. Send a publish request with credential `c1` to account `a2`. Make sure that the gateway answers with status 403. |
| MSG-4 | Start the gateway with an empty publish policy. Send a publish request with a valid credential. Make sure that the gateway answers with status 403. |
| MSG-5 | Send a publish request with the topic `Alerts!`. Make sure that the gateway answers with status 400. |
| MSG-7 | Set the lifetime of topic `alerts` of account `a1` to 1 hour. Send a publish request on topic `alerts` with a time to live of 2 hours. Make sure that the gateway answers with status 400. |
| MSG-8 | Send a publish request to account `a3`, which has no device. Make sure that the gateway answers with status 404. |
| MSG-9 | Send a valid publish request to account `a1`. Make sure that the gateway answers with status 202 and a JSON object with the keys `id` and `sequence`. |
| MSG-10 | Send two publish requests with different idempotency keys. Make sure that the two answers have different `id` values. |
| MSG-11 | Send a publish request with idempotency key `k1`. Send the same request again. Make sure that the second answer has status 202 and the same `id`. |
| MSG-12 | Send a publish request with idempotency key `k1`. Send a publish request with idempotency key `k1` and another envelope. Make sure that the second answer has status 409. |
| MSG-13 | Send a publish request with idempotency key `k1`. Advance the clock by 24 hours. Send the same request again. Make sure that the second answer has a new `id`. |
| MSG-31 | Send a `POST` request to `/v1/accounts/a1/topics/alerts`. Make sure that the gateway answers with status 405. |
| MSG-32 | Send a `PUT` request to `/v1/accounts/a1/topics/alerts` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-33 | Send a `PUT` request to `/v1/accounts/a1/topics/alerts` with `ttl_seconds` 2592001. Make sure that the gateway answers with status 400. |
| MSG-34 | Publish a message to account `a1` on topic `chat`, which has no settings. Read the pending message in the queue. Make sure that the expiry time is 7 days after the time of the publish request. |
| MSG-35 | Set the lifetime of topic `alerts` of account `a1` to 1 hour. Publish a message on topic `alerts` without a time to live. Make sure that the message expires after 1 hour. |
| MSG-36 | Set the lifetime of topic `alerts` of account `a1` to 1 hour. Publish a message on topic `alerts` with a time to live of 60 seconds. Make sure that the message expires after 60 seconds. |
| MSG-37 | Set the lifetime of topic `alerts` of account `a1` to 3600 seconds. Send a `GET` request for the settings with a token for account `a1`. Make sure that the answer has `ttl_seconds` 3600 and `history` false. |
| MSG-44 | Send a `GET` request for the settings of topic `alerts` of account `a1` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-14 | Send two publish requests to account `a1` on topic `alerts`. Make sure that the sequence numbers are 1 and 2. |
| MSG-15 | Register devices `d1` and `d2` to account `a1`. Publish a message to account `a1`. Open sessions for `d1` and `d2`. Make sure that each session receives the message. |
| MSG-16 | Publish a message to account `a1`. Register device `d3` to account `a1`. Open a session for device `d3`. Make sure that the session receives no message. |
| MSG-17 | Publish a message with a time to live of 1 hour to account `a1`. Keep the session of device `d1` open and send no receipt. Advance the clock by 30 minutes. Make sure that the queue still holds the message. |
| MSG-18 | Publish a message with a time to live of 1 second to account `a1` without an open session. Advance the clock by 2 seconds. Make sure that the queue holds no pending message for device `d1`. |
| MSG-19 | Publish a message with a time to live of 1 second to account `a1` without an open session. Advance the clock by 2 seconds. Make sure that the gateway sends no push notification. |
| MSG-20 | Publish three messages to account `a1` on topics `alerts` and `chat`. Open a session for device `d1`. Make sure that the `message` frames arrive in the order of their sequence numbers. |
| MSG-21 | Publish a message to account `a1`. Open a session for device `d1`. Make sure that the `message` frame has the keys `id`, `from`, `topic`, `sequence`, `envelope` and `expires_at`. |
| MSG-22 | Publish 40 messages to account `a1`. Open a session for device `d1` and send no receipt. Make sure that the session receives 32 `message` frames. |
| MSG-23 | Open a session for device `d1`. Receive a `message` frame and store it. Make sure that the client sends a `receipt` frame with the same `id`. |
| MSG-24 | Open a session for device `d1`. Receive a `message` frame. Send a `receipt` frame with the same `id`. Make sure that the queue holds no pending message for device `d1`. |
| MSG-25 | Open a session for device `d1`. Receive a `message` frame and send no receipt. Advance the clock by 30 seconds. Make sure that the session receives the same `message` frame again. |
| MSG-26 | Open a session for device `d1`. Send a `receipt` frame for a message that the queue does not hold for device `d1`. Make sure that the session stays open. |
| MSG-27 | Register device `d1` to account `a1` with no open session. Publish a message to account `a1`. Make sure that the gateway sends one push notification to the provider of device `d1`. |
| MSG-28 | Open a session for device `d1`. Receive a `message` frame and send no receipt. Advance the clock by 30 seconds. Make sure that the gateway sends one push notification to the provider of device `d1`. |
| MSG-29 | Send 121 publish requests with one credential in one minute. Make sure that the last request gets status 429. |
| MSG-30 | Send 601 publish requests to account `a1` in one minute. Make sure that the last request gets status 429. |
| MSG-38 | Open a session for account `a1`. Send a `publish` frame to account `a2`. Read the stored message. Make sure that the sender of the message is `a1`. |
| MSG-39 | Open a session for account `a1`. Send a `publish` frame with the topic `Alerts!`. Make sure that the gateway answers with an `error` frame with the code `bad_request`. |
| MSG-40 | Open a session for account `a1`. Send a valid `publish` frame. Make sure that the gateway answers with a `published` frame. |
| MSG-41 | Open a session for account `a1`. Send a `publish` frame with an invalid topic. Send a valid `publish` frame. Make sure that the first answer is an `error` frame and the second answer is a `published` frame. |
| MSG-42 | Send a valid `publish` frame with the request identifier `r1`. Make sure that the `published` frame has `id` `r1`, a `message_id` and a `sequence`. |
| MSG-43 | Send a `publish` frame with the request identifier `r1` and an invalid topic. Make sure that the `error` frame has `id` `r1`, the code `bad_request` and the status 400. |
