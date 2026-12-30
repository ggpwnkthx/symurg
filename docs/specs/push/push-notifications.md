# Push notifications

Domain: push
Identifier: PSH

## 1. Purpose

This specification tells how a device registers for push notifications and how the gateway sends a push notification to it.
It gives the device registration, the adapters of the platforms, the push payload, the results of a provider and the retries.
It also gives the rules that protect a device token and a web push subscription.

## 2. Scope

This specification includes:

- the registration, the update and the removal of a device
- the adapters for APNs, FCM and Web Push
- the push payload and the collapse of push notifications
- the results of a provider, the retries and the removal of an invalid device token
- the checks of a web push subscription and the storage of device tokens

This specification does not include:

- the moment at which the gateway sends a push notification. Messaging has it: MSG-27 to MSG-28.
- the handshake and the frames of a session. Connection has them: CON-1 to CON-30.
- the credentials of the providers and the rules for logs. Security controls has them: SEC-1 to SEC-23.
- the device public key. End-to-end encryption has it: ENC-1 to ENC-2.
- the delivery of a push notification on the device. No specification includes it.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| adapter | An adapter is the gateway component that sends push notifications to one platform. |
| client | A client is the application on a device that opens a session with the gateway. |
| connection token | A connection token is the short-lived credential that a client presents to open a session. |
| device | A device is a client installation that is registered to an account. |
| device token | A device token is the identifier that a push provider assigns to one device. |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| message | A message is the unit of content that a sender sends to an account on a topic. |
| pending message | A pending message is a message that waits in the queue until a device sends a receipt or the message expires. |
| platform | A platform is the push service family of a device, for example APNs, FCM or Web Push. |
| provider | A provider is the push service of a platform that delivers push notifications to devices. |
| push notification | A push notification is the notice that a provider shows on a device that has no active session. |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. |
| queue | The queue is the store of pending messages, with one list for each device. |
| sequence number | A sequence number is the number that orders the messages of one account and topic. |
| session | A session is the WebSocket connection of one device, from authentication to its close. |
| topic | A topic is the name that separates the messages of an account into streams. |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. |

## 4. Concepts

### 4.1 Device registration

A client registers its device with an HTTP `POST` request to the path `/v1/devices`.
The request carries the connection token in the `Authorization` header.
The body is a JSON object with the keys `device_id`, `platform`, `token` and `public_key`.
The platform is `apns`, `fcm` or `webpush`.
For the platform `webpush`, the value of `token` is the web push subscription, a JSON object with the keys `endpoint`, `p256dh` and `auth`.
The client generates the device identifier and keeps it on the device.
A device identifier matches the pattern `[A-Za-z0-9_-]{8,64}`.
The client sends the same identifier in the `authenticate` frame of its sessions.
The gateway answers with status 201 for a new device and with status 200 for a known device.
A client removes a device with an HTTP `DELETE` request to the path `/v1/devices/{device_id}`.

### 4.2 The device token

A device token belongs to one application on one device.
A platform can give the same token to another account after a reset of the device.
If a token is already registered to another account, the gateway moves the token to the new account.
Thus a push notification never goes to a device of another account.

### 4.3 The adapters

The gateway sends every push notification through the adapter of the platform of the device.
The first release has adapters for APNs, FCM and Web Push.
The configuration gives the credentials of each provider.
A platform without a configured adapter is not permitted at registration.

### 4.4 The push payload

The push payload carries a display text, the message identifier, the topic and the sequence number.
The display text is the text that the sender gave for the message, or a generic text that the gateway generates.
The display text is clear text, and a provider and a lock screen show it.
The push payload does not carry the envelope or the content of the message.
Thus a provider and a lock screen never show the content of a message.
The client uses the message identifier to find the message on its next session.

### 4.5 The results of a push notification

Table 1 gives the results of a push notification.

Table 1: The results of a push notification

| Result | Definition |
| --- | --- |
| `sent` | The provider accepted the push notification. |
| `rejected` | The provider refused the push notification and gave a reason. |
| `unknown` | The gateway did not receive an answer from the provider. |

The reasons of a `rejected` result are `unregistered`, `rate_limited`, `rejected` and `error`.
The reason `unregistered` means that the provider does not know the device token.
The reason `rate_limited` means that the provider refuses the request for a time.
The reason `rejected` means that the provider refuses the push notification and a retry cannot succeed.
The reason `error` means that the provider had a server error.

### 4.6 Retries

The gateway tries again after the result `unknown` and after the reasons `error` and `rate_limited`.
It waits 1, 2, 4, 8 and 16 seconds between the attempts.
For the reason `rate_limited`, the gateway waits for the time of the `Retry-After` header of the provider.
If the provider sends no `Retry-After` header, the gateway uses the same wait times.
After the fifth attempt the gateway stops and records the failure.

### 4.7 Collapse

A device without a session can have many pending messages.
The gateway sends one push notification for the newest pending message of each topic.
It sends the topic as the collapse identifier if the provider supports one.
Thus a device shows one push notification for each topic.

## 5. Requirements

### Device registration

- **PSH-1** The gateway must accept a device registration only at the path `/v1/devices` with the method `POST`.
- **PSH-2** The gateway must answer a device registration without a valid connection token with status 401.
- **PSH-3** The gateway must answer a device registration with status 400 if the device identifier, the platform or the token is invalid.
- **PSH-4** The gateway must answer a new device registration with status 201 and a known device registration with status 200.
- **PSH-5** If a client registers a known device identifier again, the gateway must replace the token of the device.
- **PSH-6** If a device token is registered to another account, the gateway must remove the device from that account.
- **PSH-7** The gateway must accept a device removal only at the path `/v1/devices/{device_id}` with the method `DELETE`.
- **PSH-8** When a device is removed, the gateway must remove its pending messages from the queue.
- **PSH-9** The gateway must answer a device removal for an unknown device with status 404.

### Sending a push notification

- **PSH-10** The gateway must send every push notification through the adapter of the platform of the device.
- **PSH-11** The push payload must contain the message identifier, the topic, the sequence number and a display text.
- **PSH-12** The push payload must not contain the envelope or the content of the message.
- **PSH-13** The gateway must send one push notification for the newest pending message of each device and topic.
- **PSH-14** If a provider answers with the reason `unregistered`, the gateway must remove the registration of the device.
- **PSH-15** The gateway must not send a push notification again after the reason `rejected`.
- **PSH-16** If the result is `unknown` or the reason is `error`, the gateway must try again after 1, 2, 4, 8 and 16 seconds.
- **PSH-17** The gateway must stop after five attempts for one push notification.
- **PSH-18** If a provider answers with the reason `rate_limited`, the gateway must wait for the time of its `Retry-After` header.

### Web Push subscriptions

- **PSH-19** The gateway must reject a web push subscription whose endpoint host is not in the configured allowlist.
- **PSH-20** The gateway must reject a web push subscription whose endpoint resolves to a private, loopback or link-local address.
- **PSH-21** The gateway must encrypt the payload of a Web Push notification with the keys of the subscription.
- **PSH-22** The gateway must send the topic as the collapse identifier when the provider supports one.

### Storage of device tokens

- **PSH-23** The gateway must store every device token in encrypted form.
- **PSH-24** If the message has a display text, the gateway must use it in the push payload.
- **PSH-25** If the message has no display text, the gateway must use a generic text in the push payload.
- **PSH-26** The gateway must reject a display text that is longer than 128 characters.
- **PSH-27** The gateway must not keep the display text in a history copy.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| PSH-1 | Send a `GET` request to `/v1/devices`. Make sure that the gateway answers with status 405. |
| PSH-2 | Send a device registration without an `Authorization` header. Make sure that the gateway answers with status 401. |
| PSH-3 | Send a device registration with the platform `sms`. Make sure that the gateway answers with status 400. |
| PSH-4 | Register device `d1` for account `a1`. Register device `d1` for account `a1` again with another token. Make sure that the first answer has status 201 and the second answer has status 200. |
| PSH-5 | Register device `d1` for account `a1` with token `t1`. Register device `d1` again with token `t2`. Publish a message to account `a1`. Make sure that the provider receives the token `t2`. |
| PSH-6 | Register device `d1` for account `a1` with token `t1`. Register device `d9` for account `a2` with token `t1`. Publish a message to account `a1`. Make sure that the gateway sends no push notification to token `t1`. |
| PSH-7 | Send a `POST` request to `/v1/devices/d1`. Make sure that the gateway answers with status 405. |
| PSH-8 | Publish a message to account `a1` without an open session. Remove device `d1` of account `a1`. Make sure that the queue holds no pending message for device `d1`. |
| PSH-9 | Remove device `d9`, which is not registered. Make sure that the gateway answers with status 404. |
| PSH-10 | Register a device with the platform `fcm`. Publish a message to its account. Make sure that the FCM adapter receives the push notification and the APNs adapter receives none. |
| PSH-11 | Publish a message to account `a1`. Read the push payload at the test provider. Make sure that the payload has the message identifier, the topic, the sequence number and a display text. |
| PSH-12 | Publish a message with the envelope `envelope-marker-1` to account `a1`. Read the push payload at the test provider. Make sure that the payload does not contain `envelope-marker-1`. |
| PSH-24 | Publish a message with the display text `display-marker-3` to account `a1`. Read the push payload at the test provider. Make sure that the payload contains `display-marker-3`. |
| PSH-25 | Publish a message without a display text to account `a1`. Read the push payload at the test provider. Make sure that the payload contains the generic text of the gateway. |
| PSH-26 | Send a publish request with a display text of 129 characters. Make sure that the gateway answers with status 400. |
| PSH-27 | Set history on for topic `alerts` of account `a1`. Publish a message with the display text `display-marker-1`. Read `/v1/history?topic=alerts`. Make sure that the history copy does not contain `display-marker-1`. |
| PSH-13 | Hold the adapter of the platform. Publish three messages to account `a1` on topic `alerts` without an open session. Release the adapter. Make sure that the gateway sends one push notification with the identifier of the third message. |
| PSH-14 | Configure the test provider to answer with the reason `unregistered`. Publish a message to account `a1`. Make sure that the gateway removes the registration of device `d1`. |
| PSH-15 | Configure the test provider to answer with the reason `rejected`. Publish a message to account `a1`. Advance the clock by 60 seconds. Make sure that the gateway sends one push notification. |
| PSH-16 | Configure the test provider to answer with the reason `error`. Publish a message to account `a1`. Make sure that the gateway sends the push notification again after 1, 2, 4, 8 and 16 seconds. |
| PSH-17 | Configure the test provider to answer with the reason `error`. Publish a message to account `a1`. Advance the clock by 60 seconds. Make sure that the gateway sends six push notifications in total. |
| PSH-18 | Configure the test provider to answer with the reason `rate_limited` and the header `Retry-After: 20`. Publish a message to account `a1`. Make sure that the gateway sends the push notification again after 20 seconds. |
| PSH-19 | Configure an allowlist with the host `fcm.googleapis.com`. Register a device with the platform `webpush` and the endpoint `https://example.com/push`. Make sure that the gateway answers with status 400. |
| PSH-20 | Configure an allowlist that contains `localhost`. Register a device with the platform `webpush` and the endpoint `https://localhost/push`. Make sure that the gateway answers with status 400. |
| PSH-21 | Register a device with the platform `webpush` and a valid subscription. Publish a message to its account. Make sure that the test push service receives a payload that it can decrypt with the keys of the subscription. |
| PSH-22 | Register a device with the platform `apns`. Publish a message to its account on topic `alerts`. Make sure that the request to the provider has the header `apns-collapse-id` with the value `alerts`. |
| PSH-23 | Register a device with the token `token-marker-1`. Read the data directory of the gateway. Make sure that the stored bytes do not contain `token-marker-1`. |
