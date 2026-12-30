# Messaging

Domain: messaging
Identifier: MSG

## 1. Purpose

This specification tells how a sender sends a message to a recipient and how the gateway gives it to the members of a group.
It gives the publish request, the publish frame, the channels, the publish policy, the grants and the topic settings.
It also gives the queue of pending events, the sequence numbers, the receipts, the push fallback and the rate limits.

## 2. Scope

This specification includes:

- the publish request of a service and the publish frame of a member
- the channels, the grants and the publish policy
- the topic settings of an account
- the queue of pending events for each member
- the delivery on a session, the receipts and the repeated delivery
- the push fallback, the idempotency key and the rate limits of sending

This specification does not include:

- the handshake, the heartbeat and the close codes. Connection has them: CON-1 to CON-54.
- the groups, the commits and the application messages. End-to-end encryption has them: ENC-2 to ENC-90.
- the registration of a device and the push payload. Push notifications has them: PSH-1 to PSH-49.
- the rules for logs and secrets. Security controls has them: SEC-1 to SEC-36.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| application message | An application message is the encrypted message that a member sends in a group. |
| channel | A channel is the kind of group that carries a message: `device`, `service` or `conversation`. |
| client | A client is the application on a client device. |
| client device | A client device is a device that holds a signature key and can be a member of a group. |
| commit | A commit is the message that changes the members or the keys of a group. |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. |
| conversation group | A conversation group is the group of the client devices of two accounts. |
| device | A device is a client installation that is registered to an account. |
| device group | A device group is the group of the client devices of one account. |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. |
| epoch | An epoch is the version of the keys of a group between two commits. |
| event number | An event number is the number that orders the group events of one group. |
| frame | A frame is one unit of data that a session carries in one direction. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| grant | A grant is the permission that lets a sender send messages to an account. |
| group | A group is the set of members that share one set of encryption keys. |
| group event | A group event is a commit, a welcome or an application message that the gateway sends in order. |
| idempotency key | An idempotency key is the identifier that a sender assigns to a message so that a repeated message creates one message. |
| member | A member is a client device or a service that belongs to a group. |
| message | A message is the unit of content that a sender sends to a recipient on a topic. |
| operator credential | An operator credential is the key pair that an operator uses to sign its requests. |
| pending event | A pending event is a group event that waits in the queue until its member sends a receipt or the gateway removes it. |
| publish policy | The publish policy is the configured rules that tell which service may publish to which account and topic. |
| publisher | A publisher is anything that sends a notification on a channel that it has permission to publish to. |
| push notification | A push notification is the notice that a provider shows on a device. |
| queue | The queue is the store of pending events, with one list for each member. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| receipt | A receipt is the frame that a member sends after it processes a group event. |
| recipient | A recipient is the account or the service that a message is sent to. |
| sender | The sender of a message is the member that sent it. |
| sequence number | A sequence number is the number that orders the messages of one group and topic. |
| service | A service is a server-side sender that publishes notifications to accounts under the publish policy. |
| service group | A service group is the group of the client devices of one account and one service. |
| session | A session is the WebSocket connection of one member, from its upgrade to its close. |
| topic | A topic is the name that separates the messages of a group into streams. |
| topic settings | Topic settings are the lifetime that an operator sets for one account and topic. |

## 4. Concepts

### 4.1 The message

A message has an identifier, a sender, a recipient, a channel, a group, a topic, a sequence number, an application message and an expiry time.
The sender gives the recipient, the channel, the topic, the application message and an idempotency key.
The sender can also give a time to live and a display text.
The gateway gives the identifier, the group and the sequence number.
A topic matches the pattern `[a-z0-9][a-z0-9._-]{0,63}`.
An account identifier matches the pattern `[A-Za-z0-9_-]{1,64}`.
A service identifier matches the pattern `[A-Za-z0-9_-]{1,64}`.

### 4.2 The channels of a message

Table 1 gives the channels of a message.

Table 1: The channels of a message

| Channel | Group | Recipient | Sender |
| --- | --- | --- | --- |
| `device` | The device group of the recipient account. | An account. | A client device of the same account. |
| `service` | The service group of the account and the service. | An account or a service. | A client device of the account, or the service. |
| `conversation` | The conversation group of the two accounts. | An account. | A client device of the other account. |

A publisher is anything that sends a notification on a channel that it has permission to publish to.
A service sends a message with an HTTP `POST` request to the path `/v1/messages`.
The request carries the connection token in the `Authorization` header.
The body is a JSON object with the keys `to`, `channel`, `topic`, `message` and `idempotency_key`.
The optional keys are `ttl_seconds` and `display_text`.
A member sends a message with a `publish` frame on its open session.
The frame has the same keys and the key `id` for the request identifier.
The gateway applies the same checks to both, and the sender of a `publish` frame is the member of the session.

In a publish request and in a `publish` frame, the value of `message` is the base64url text of the application message.

### 4.3 The publish policy

The publish policy is a list of rules for services.
Each rule gives a service, an account pattern and a list of topics.
A rule with the account `*` permits every account, and a rule with the topic `*` permits every topic.
The gateway accepts a publish request of a service only if one rule permits the service, the account and the topic.
An empty policy permits no publish request.

### 4.4 The grants

A grant is the permission that lets a sender send messages to an account.
A client device can send to its own account at any time.
A client device can send to another account only if that account has granted it, or if that account has sent a message to it.
A client device can send to a service only if the account permits the service.
An account permits a service if the publish policy has a rule for the service and the account.
An account also permits a service that has sent a message to the account.
Thus a reply is always possible, and anything with a permission can respond.
An account sets a grant with an HTTP `PUT` request to the path `/v1/accounts/{account}/grants/{sender}`.
The request carries the connection token of the account or the key identifier of an operator credential in the `Authorization` header.
The account removes a grant with an HTTP `DELETE` request to the same path.
The account reads its grants with an HTTP `GET` request to the path `/v1/accounts/{account}/grants`.
Table 2 gives the states of a grant.

Table 2: The states of a grant

| State | Definition |
| --- | --- |
| `granted` | The account has given the sender the permission to send messages to it. |
| `replied` | The account has sent a message to the sender, and the sender can reply. |
| `revoked` | The account has taken the permission from the sender. |

A sender can send to an account if the state of its grant is `granted` or `replied`.
When the gateway accepts a message from an account to another account, it sets the grant that the recipient has for the sender to `replied`.

### 4.5 Topic settings

Topic settings are the lifetime of one account and topic.
An operator sets them with an HTTP `PUT` request to the path `/v1/accounts/{account}/topics/{topic}`.
The request carries the key identifier of the operator credential in the `Authorization` header.
The body is a JSON object with the key `ttl_seconds`.
The account reads the settings of its topics with an HTTP `GET` request to the same path and its connection token.
The default lifetime is 24 hours.
The lifetime of a message is the lifetime of its topic, or the shorter time to live that the sender gives.
The settings of the recipient account apply to each message.

### 4.6 The states of a pending event

Table 3 gives the states of a pending event.

Table 3: The states of a pending event

| State | Definition |
| --- | --- |
| `queued` | The event waits in the queue for its member. |
| `delivered` | The member sent a receipt, and the gateway removed the event from the queue. |
| `expired` | The gateway removed the event because the message expired or because no member needs it. |

### 4.7 The queue

The queue holds one list of pending events for each member.
When the gateway accepts a message, it adds one pending event for each member of the group.
A member that joins the group after the gateway accepts a message does not receive it.
The gateway keeps no copy of a message after its last pending event is gone.
Thus each member receives every message at least one time, in the order of the event numbers.

### 4.8 Delivery and receipts

The gateway sends the pending events of a member on its open session, in the order of the event numbers of each group.
The member processes an event and then sends a `receipt` frame with the keys `group_id` and `number`.
The gateway then removes the pending event of that member from the queue.
At most 32 events without a receipt are in flight on one session.
If a receipt does not arrive in 30 seconds, the gateway sends the event again.
Thus a member can receive one event more than one time, and it processes the event only one time.

The key `kind` of an `event` frame is `message`, `commit` or `welcome`.
An `event` frame of a commit or a welcome carries the commit or the welcome in the key `payload`.
An `event` frame of a message carries the base64url text of the application message in the key `message`.

### 4.9 Sequence numbers

Each group and topic has its own sequence numbers.
The numbers start at 1 and increase by 1 for each accepted message.
A gap in the sequence numbers of a topic shows a message that the queue no longer holds.

### 4.10 Push fallback

A device without an open session cannot receive a message on a session.
The gateway then requests a push notification for the message.
The gateway also requests a push notification if a receipt does not arrive in 30 seconds.
A device of the platform `none` receives no push notification.
Refer to PSH-10 to PSH-18 of Push notifications for the sending of the push notification.

### 4.11 Idempotency

A sender can repeat a message after a network error.
The idempotency key makes the repeated message give the same message.
The gateway keeps each idempotency key of a sender for 1 hour.
The record of a key holds a digest of the application message and no copy of the message.
An idempotency key is a string of 1 to 128 printable characters.

### 4.12 The answers to a member

The gateway answers an accepted `publish` frame with a `published` frame.
The `published` frame carries the request identifier, the message identifier and the sequence number.
The gateway answers a rejected `publish` frame with an `error` frame, and the session stays open unless CON-22 of Connection closes it.
The `error` frame carries the request identifier, a code and the status of the failed check.
Table 4 gives the codes of an error frame.

Table 4: The codes of an error frame

| Code | Status | Meaning |
| --- | --- | --- |
| `bad_request` | 400 | The frame or the message is not valid. |
| `unauthorized` | 401 | The connection token is absent or not valid. |
| `forbidden` | 403 | The sender has no permission, or the member is not in the group. |
| `not_found` | 404 | The recipient has no device. |
| `conflict` | 409 | The idempotency key, the epoch or the group is in conflict. |
| `too_large` | 413 | The application message or the body is too large. |
| `rate_limited` | 429 | The sender or the recipient exceeds a rate limit. |

A publish request that a member sends over HTTP gets the same status for the same check.

For an account, the member of a publish request over HTTP is a client device of the account of the connection token.
The gateway finds the device whose key package has the signature key of the `cnf.jkt` claim of the token.
A token whose `cnf.jkt` names no device of its account gets status 403.

## 5. Requirements

### Publish requests

- **MSG-1** The gateway must accept a publish request only at the path `/v1/messages` with the method `POST`.
- **MSG-2** The gateway must answer a publish request without a valid connection token with status 401.
- **MSG-3** The gateway must answer a publish request of a service with status 403 if no rule permits it.
- **MSG-4** If the publish policy is empty, the gateway must answer every publish request of a service with status 403.
- **MSG-5** The gateway must answer a publish request with status 400 if the recipient identifier or the topic has an invalid format.
- **MSG-7** The gateway must answer a publish request with status 400 if the time to live exceeds the lifetime of the topic.
- **MSG-8** The gateway must answer a publish request with status 404 if the recipient is an account without a registered device.
- **MSG-9** The gateway must answer a valid publish request with status 202 and the keys `message_id` and `sequence`.
- **MSG-10** The gateway must assign a unique identifier to every message.
- **MSG-45** The gateway must answer a publish request with status 400 if the channel is not `device`, `service` or `conversation`.
- **MSG-61** The gateway must give each message an identifier that is a UUID of version 7.

The number MSG-6 is out of use.

### Channels and permissions

- **MSG-46** The gateway must reject a message of a service on a channel other than `service`.
- **MSG-47** The gateway must reject a device message on the channel `device` if the recipient is not its own account.
- **MSG-48** The gateway must reject a device message on the channel `service` if the account does not permit the recipient service.
- **MSG-49** The gateway must reject a device message on the channel `conversation` if the recipient has no grant for its account.
- **MSG-50** The gateway must answer a publish request with status 403 if the sender has no permission for the recipient.
- **MSG-51** The gateway must find the unbroken group for the channel, the sender and the recipient of a message.
- **MSG-52** The gateway must answer with status 409 if no group exists for the channel, the sender and the recipient.
- **MSG-53** The gateway must reject a message whose sender is not a member of the group of the message.
- **MSG-54** The gateway must reject a message whose epoch is not the current epoch of the group of the message.
- **MSG-62** The gateway must reject a message of a device on the channel `conversation` if the grant of its account is `revoked`.

### Grants

- **MSG-55** The gateway must accept a grant at the path `/v1/accounts/{account}/grants/{sender}` with the methods `PUT` and `DELETE`.
- **MSG-56** The gateway must answer a grant request without a valid connection token of the account or operator credential with status 401.
- **MSG-57** The gateway must answer a grant request with status 403 if the connection token is for another account.
- **MSG-58** The gateway must answer the path `/v1/accounts/{account}/grants` with the grants of the account.
- **MSG-59** When the gateway accepts a message between two accounts, it must set the grant of the sender to `replied`.
- **MSG-60** The gateway must reject the creation of a conversation group if the recipient has no grant for the creator.

### Idempotency

- **MSG-11** If a sender repeats an idempotency key with the same application message, the gateway must return the first message identifier.
- **MSG-12** If a sender repeats an idempotency key with another application message, the gateway must answer with status 409.
- **MSG-13** The gateway must keep each idempotency key for 1 hour.

### Topic settings

- **MSG-31** The gateway must accept topic settings at the path `/v1/accounts/{account}/topics/{topic}` with the methods `PUT` and `GET`.
- **MSG-32** The gateway must answer a `PUT` request for topic settings without a valid operator credential with status 401.
- **MSG-33** The gateway must answer a topic settings request with status 400 if the lifetime exceeds 7 days.
- **MSG-34** For a topic without settings, the gateway must use a lifetime of 24 hours.
- **MSG-35** The lifetime of a message must be the lifetime of its topic if the sender gives no time to live.
- **MSG-36** The lifetime of a message must be the time to live of the sender if that time is shorter.
- **MSG-37** The gateway must answer a `GET` request for topic settings with the settings of the topic.
- **MSG-44** The gateway must answer a `GET` request for topic settings without a valid connection token with status 401.
- **MSG-63** The gateway must answer a topic settings request with status 400 if the body has a key other than `ttl_seconds`.

### Sequence numbers and the queue

- **MSG-14** The gateway must give each accepted message the next sequence number of its group and topic.
- **MSG-15** The gateway must add one pending event to the queue for each member of the group.
- **MSG-16** The gateway must not add a pending event for a member that joins after the gateway accepts the message.
- **MSG-17** The gateway must keep a pending event in the queue until the member sends a receipt or the message expires.
- **MSG-18** When a message expires, the gateway must remove its pending events from the queue.
- **MSG-19** The gateway must not send a push notification for an expired message.

### Delivery on a session

- **MSG-20** The gateway must send the pending events of a member on its session in event number order for each group.
- **MSG-21** The gateway must send each message in an `event` frame with the keys `group_id`, `number`, `kind`, `epoch`, `sender`, `message_id`, `topic`, `sequence`, `message` and `expires_at`, and each commit or welcome with `group_id`, `number`, `kind`, `epoch`, `sender` and `payload`.
- **MSG-22** The gateway must not send more than 32 events without a receipt on one session.
- **MSG-23** The member must send a `receipt` frame with the keys `group_id` and `number` after it processes the event.
- **MSG-24** When the gateway receives a receipt, it must remove the pending event of that member from the queue.
- **MSG-25** The gateway must send a pending event again if its receipt does not arrive in 30 seconds.
- **MSG-26** The gateway must ignore a receipt for an event that is not in the queue for the member.

### Push fallback

- **MSG-27** For each new message, the gateway must request a push notification for every device of the recipient without a session.
- **MSG-28** If a receipt does not arrive in 30 seconds, the gateway must request a push notification for the message.

### Rate limits of sending

- **MSG-29** The gateway must answer a publish request with status 429 if its sender sends more than 120 publish requests per minute.
- **MSG-30** The gateway must reject a message when its recipient account receives more than 600 messages per minute.

### The publish frame of a member

- **MSG-38** The gateway must use the member of the session as the sender of a `publish` frame.
- **MSG-39** The gateway must apply the format, lifetime, device, idempotency, group and permission checks to each `publish` frame.
- **MSG-40** The gateway must answer an accepted `publish` frame with a `published` frame.
- **MSG-41** The gateway must answer a rejected `publish` frame with an `error` frame and keep the session open, unless CON-22 of Connection applies.
- **MSG-42** The `published` frame must carry the request identifier, the message identifier and the sequence number.
- **MSG-43** The `error` frame must carry the request identifier, a code and the status of the failed check.

Refer to ENC-74 to ENC-77 of End-to-end encryption for the checks of an application message.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| MSG-1 | Send a `GET` request to `/v1/messages`. Make sure that the gateway answers with status 405. |
| MSG-2 | Send a publish request without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-3 | Configure a rule for service `p1`, account `a1` and topic `alerts`. Send a publish request from `p1` to account `a2`. Make sure that the gateway answers with status 403. |
| MSG-4 | Start the gateway with an empty publish policy. Send a publish request from a service with a valid token. Make sure that the gateway answers with status 403. |
| MSG-5 | Send a publish request with the topic `Alerts!`. Make sure that the gateway answers with status 400. |
| MSG-7 | Set the lifetime of topic `alerts` of account `a1` to 1 hour. Send a publish request on topic `alerts` with a time to live of 2 hours. Make sure that the gateway answers with status 400. |
| MSG-8 | Send a publish request to account `a3`, which has no device. Make sure that the gateway answers with status 404. |
| MSG-9 | Send a valid publish request to the service group of account `a1`. Make sure that the gateway answers with status 202 and a JSON object with the keys `message_id` and `sequence`. |
| MSG-10 | Send two publish requests with different idempotency keys. Make sure that the two answers have different `message_id` values. |
| MSG-45 | Send a publish request with the channel `room`. Make sure that the gateway answers with status 400. |
| MSG-61 | Publish a message. Read the identifier of the message. Make sure that the identifier is a UUID of version 7. |
| MSG-46 | Send a publish request from service `p1` with the channel `device`. Make sure that the gateway answers with status 403. |
| MSG-47 | Send a publish frame from the session of device `d1` of account `a1` to account `a2` with the channel `device`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| MSG-48 | Send a publish frame from the session of device `d1` of account `a1` to service `p9` with the channel `service`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| MSG-49 | Send a publish frame from the session of device `d1` of account `a1` to account `a2` with the channel `conversation`, where `a2` has no grant for `a1`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| MSG-50 | Send a publish request with a token of account `a1` to account `a2` with the channel `conversation` and no grant. Make sure that the gateway answers with status 403. |
| MSG-51 | Create the service group of account `a1` and service `p1`. Send a publish request from `p1` to `a1` with the channel `service`. Make sure that the pending events name the group of the service group. |
| MSG-52 | Send a publish request from service `p1` to account `a1` with the channel `service` and no service group. Make sure that the gateway answers with status 409. |
| MSG-53 | Send a publish frame from the session of device `d2` of account `a2` for the device group of `a1`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| MSG-54 | Send a publish frame with an application message of epoch 0 in a group at epoch 1. Make sure that the gateway answers with an `error` frame with the code `conflict`. |
| MSG-62 | Grant account `a1` with account `a2` and then revoke the grant with a `DELETE` request. Send a publish frame from `d1` of `a1` to `a2` with the channel `conversation`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| MSG-55 | Send a `POST` request to `/v1/accounts/a1/grants/a2`. Make sure that the gateway answers with status 405. |
| MSG-56 | Send a `PUT` request to `/v1/accounts/a1/grants/a2` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-57 | Send a `PUT` request to `/v1/accounts/a1/grants/a2` with a token of account `a3`. Make sure that the gateway answers with status 403. |
| MSG-58 | Send a `PUT` request to `/v1/accounts/a1/grants/a2` with a token of account `a1`. Send a `GET` request to `/v1/accounts/a1/grants` with the same token. Make sure that the answer has the grant of `a2` with the state `granted`. |
| MSG-59 | Send a publish frame from the session of device `d1` of account `a1` to account `a2`, which has granted `a1`. Read the grant of `a1` with the account `a2`. Make sure that the state of the grant is `replied`. |
| MSG-60 | Send a `create_group` frame for the conversation group of `a1` and `a2` from the session of `d1` of `a1`, where `a2` has no grant for `a1`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| MSG-11 | Send a publish request with idempotency key `k1`. Send the same request again. Make sure that the second answer has status 202 and the same `message_id`. |
| MSG-12 | Send a publish request with idempotency key `k1`. Send a publish request with idempotency key `k1` and another application message. Make sure that the second answer has status 409. |
| MSG-13 | Send a publish request with idempotency key `k1`. Advance the clock by 1 hour. Send the same request again. Make sure that the second answer has a new `message_id`. |
| MSG-31 | Send a `POST` request to `/v1/accounts/a1/topics/alerts`. Make sure that the gateway answers with status 405. |
| MSG-32 | Send a `PUT` request to `/v1/accounts/a1/topics/alerts` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-33 | Send a signed `PUT` request to `/v1/accounts/a1/topics/alerts` with `ttl_seconds` 604801. Make sure that the gateway answers with status 400. |
| MSG-34 | Publish a message to account `a1` on topic `chat`, which has no settings. Read the pending event in the queue. Make sure that the expiry time is 24 hours after the time of the publish request. |
| MSG-35 | Set the lifetime of topic `alerts` of account `a1` to 1 hour. Publish a message on topic `alerts` without a time to live. Make sure that the message expires after 1 hour. |
| MSG-36 | Set the lifetime of topic `alerts` of account `a1` to 1 hour. Publish a message on topic `alerts` with a time to live of 60 seconds. Make sure that the message expires after 60 seconds. |
| MSG-37 | Set the lifetime of topic `alerts` of account `a1` to 3600 seconds. Send a `GET` request for the settings with a token for account `a1`. Make sure that the answer has `ttl_seconds` 3600. |
| MSG-44 | Send a `GET` request for the settings of topic `alerts` of account `a1` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| MSG-63 | Send a signed `PUT` request to `/v1/accounts/a1/topics/alerts` with `ttl_seconds` 3600 and `history` true. Make sure that the gateway answers with status 400. |
| MSG-14 | Send two publish requests to the device group of `a1` on topic `alerts`. Make sure that the sequence numbers are 1 and 2. |
| MSG-15 | Create the device group of `a1` from the session of `d1` and add `d2` with a commit. Publish a message to `a1`. Make sure that the queue holds one pending event for `d1` and one for `d2`. |
| MSG-16 | Publish a message to the device group of `a1`. Register device `d3` for `a1` and add it to the group with a commit. Make sure that the queue holds no pending event of the message for `d3`. |
| MSG-17 | Publish a message with a time to live of 1 hour to the device group of `a1`. Keep the session of device `d1` open and send no receipt. Advance the clock by 30 minutes. Make sure that the queue still holds the event. |
| MSG-18 | Publish a message with a time to live of 1 second to the device group of `a1` without an open session. Advance the clock by 2 seconds. Make sure that the queue holds no pending event for device `d1`. |
| MSG-19 | Hold the adapter of the platform. Publish a message with a time to live of 1 second to account `a1` without an open session. Advance the clock by 2 seconds. Release the adapter. Make sure that the gateway sends no push notification. |
| MSG-20 | Publish three messages to the device group of `a1`. Open a session for device `d1`. Make sure that the three `event` frames arrive in the order of their event numbers. |
| MSG-21 | Publish a message to the device group of `a1` and open a session for device `d1`. Make sure that the `event` frame of the message has the keys `group_id`, `number`, `kind`, `epoch`, `sender`, `message_id`, `topic`, `sequence`, `message` and `expires_at`. Send a commit from `d1` to a group with `d1` and `d2`. Make sure that the `event` frame of the commit has the keys `group_id`, `number`, `kind`, `epoch`, `sender` and `payload`. Send a commit from `d1` that adds `d3`. Make sure that the `event` frame of the welcome has the same keys. |
| MSG-22 | Publish 40 messages to the device group of `a1`. Open a session for device `d1` and send no receipt. Make sure that the session receives 32 `event` frames. |
| MSG-23 | Open a session for device `d1`. Receive an `event` frame and process it. Make sure that the member sends a `receipt` frame with the keys `group_id` and `number` of the event. |
| MSG-24 | Open a session for device `d1`. Receive an `event` frame. Send a `receipt` frame with the same group and event number. Make sure that the queue holds no pending event for device `d1`. |
| MSG-25 | Open a session for device `d1`. Receive an `event` frame and send no receipt. Advance the clock by 30 seconds. Make sure that the session receives the same `event` frame again. |
| MSG-26 | Open a session for device `d1`. Send a `receipt` frame for an event that the queue does not hold for `d1`. Make sure that the session stays open. |
| MSG-27 | Register device `d1` to account `a1` with no open session. Publish a message to the device group of `a1`. Make sure that the gateway sends one push notification to the provider of device `d1`. |
| MSG-28 | Open a session for device `d1`. Receive an `event` frame and send no receipt. Advance the clock by 30 seconds. Make sure that the gateway sends one push notification to the provider of device `d1`. |
| MSG-29 | Send 121 publish requests from one member in one minute. Make sure that the last request gets status 429. |
| MSG-30 | Send 100 publish requests to account `a1` from each of six senders in one minute. Send one more publish request from one of them to `a1`. Make sure that the last request gets status 429. |
| MSG-38 | Open a session for account `a1`. Send a `publish` frame to account `a2`. Read the stored message. Make sure that the sender of the message is the device of the session. |
| MSG-39 | Open a session for account `a1`. Send a `publish` frame with the topic `Alerts!`. Make sure that the gateway answers with an `error` frame with the code `bad_request`. |
| MSG-40 | Open a session for account `a1`. Send a valid `publish` frame. Make sure that the gateway answers with a `published` frame. |
| MSG-41 | Open a session for account `a1`. Send a `publish` frame with an invalid topic. Send a valid `publish` frame. Make sure that the first answer is an `error` frame and the second answer is a `published` frame. |
| MSG-42 | Send a valid `publish` frame with the request identifier `r1`. Make sure that the `published` frame has `id` `r1`, a `message_id` and a `sequence`. |
| MSG-43 | Send a `publish` frame with the request identifier `r1` and an invalid topic. Make sure that the `error` frame has `id` `r1`, the code `bad_request` and the status 400. |
