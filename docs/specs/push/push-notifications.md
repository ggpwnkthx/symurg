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
- the handshake and the frames of a session. Connection has them: CON-1 to CON-54.
- the key packages and the groups of a device. End-to-end encryption has them: ENC-26 to ENC-90.
- the credentials of the providers and the rules for logs. Security controls has them: SEC-1 to SEC-36.
- the display of a push notification in the web app. Web app has it: WEB-24 to WEB-27.
- the delivery of a push notification by a provider. No specification includes it.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| adapter | An adapter is the gateway component that sends push notifications to one platform. |
| application message | An application message is the encrypted message that a member sends in a group. |
| client | A client is the application on a client device. |
| client device | A client device is a device that holds a signature key and can be a member of a group. |
| collapse identifier | A collapse identifier is the value by which a provider replaces an older pending push notification with a newer one. |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. |
| device | A device is a client installation that is registered to an account. |
| device token | A device token is the identifier that a push provider assigns to one device. |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| group | A group is the set of members that share one set of encryption keys. |
| key package | A key package is the signed public key material that a member publishes so that a group can add it. |
| member | A member is a client device or a service that belongs to a group. |
| message | A message is the unit of content that a sender sends to a recipient on a topic. |
| notifier | A notifier is a device that receives push notifications and holds no key. |
| pending event | A pending event is a group event that waits in the queue until its member sends a receipt or the gateway removes it. |
| platform | A platform is the push service family of a device, for example APNs, FCM or Web Push. |
| provider | A provider is the push service of a platform that delivers push notifications to devices. |
| publisher | A publisher is anything that sends a notification on a channel that it has permission to publish to. |
| push notification | A push notification is the notice that a provider shows on a device. |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. |
| queue | The queue is the store of pending events, with one list for each member. |
| recipient | A recipient is the account or the service that a message is sent to. |
| sender | The sender of a message is the member that sent it. |
| sequence number | A sequence number is the number that orders the messages of one group and topic. |
| service | A service is a server-side sender that publishes notifications to accounts under the publish policy. |
| session | A session is the WebSocket connection of one member, from its upgrade to its close. |
| topic | A topic is the name that separates the messages of a group into streams. |
| VAPID | VAPID is the standard that identifies the sender of a Web Push notification with a key pair. |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. |

## 4. Concepts

### 4.1 Device registration

A client registers its device with an HTTP `POST` request to the path `/v1/devices`.
The request carries the connection token in the `Authorization` header.
The body is a JSON object with the keys `device_id`, `platform` and `token`.
A client device also sends the key `key_packages` with its key packages.
A device without key packages is a notifier.
A notifier holds no key, opens no session and belongs to no group.
The platform is `apns`, `fcm`, `webpush` or `none`.
The platform `none` is for a client device that receives no push notification, and it has no token.
For the platform `webpush`, the value of `token` is the web push subscription.
The subscription is a JSON object with the key `endpoint` and the key `keys`.
The `keys` object holds the `p256dh` key and the `auth` secret of the browser.
The `p256dh` key decodes to 65 bytes and the `auth` secret decodes to at least 16 bytes.
The gateway checks both lengths at registration, because the package refuses another length at every send.
The subscription can also carry the key `expirationTime`, and the gateway ignores it.
The gateway keeps the `endpoint` and the `keys` object as the device token.
The client generates the device identifier and keeps it on the device.
A device identifier matches the pattern `[A-Za-z0-9_-]{8,64}`.
The client sends the same identifier in the `authenticate` frame of its sessions.
The gateway answers with status 201 for a new device and with status 200 for a known device.
The answer carries the kind of the device, `client` or `notifier`.
A client removes a device with an HTTP `DELETE` request to the path `/v1/devices/{device_id}`.

The page of the web app sends the same registration to the path `/v1/webapp/registration` with the cookie of its sign-in session instead of a connection token.
WEB-18 of Web app gives that path.
The gateway applies the same checks and the same storage of the token to both paths.

### 4.2 The device token

A device token belongs to one application on one device.
A platform can give the same token to another account after a reset of the device.
If a token is already registered to another account, the gateway moves the token to the new account.
Thus a push notification never goes to a device of another account.

### 4.3 The adapters

The gateway sends every push notification through the adapter of the platform of the device.
The first release has adapters for APNs, FCM and Web Push.
The platform `none` has no adapter, and a device of that platform receives no push notification.
The configuration gives the credentials of each provider.
For Web Push the credentials are the VAPID subject, the VAPID public key and the VAPID private key.
The subject is valid if it is an `https` or `mailto` URL with a host other than `localhost`.
The public key is valid if it is base64url without `=` padding and decodes to 65 bytes.
The private key is valid if it is base64url without `=` padding and decodes to 32 bytes.
The gateway checks the three settings at start, because the package refuses an invalid setting at every send.
The Web Push adapter sends every push notification with the `web-push` package.
The package encrypts the payload with the keys of the subscription and signs the request with the VAPID private key.
A platform other than `none` without a configured adapter is not permitted at registration.

### 4.4 The push payload

The push payload carries a display text, the message identifier, the topic and the sequence number.
It is a JSON object with the keys `message_id`, `topic`, `sequence` and `text`.
The display text is the text that the sender gave for the message, or a generic text that the gateway generates.
The display text is clear text, and a provider and a lock screen show it.
The push payload does not carry the application message or the content of the message.
Thus a provider and a lock screen never show the content of a message.
The client uses the message identifier to find the message on its next session.
A notifier shows the display text and reads no message.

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
The requests of several messages of one device and topic collapse into one push notification for the newest pending message.
The gateway sends the topic as the collapse identifier if the provider supports one and the topic fits it.
A topic matches the pattern `[a-z0-9][a-z0-9._-]{0,63}`, and a provider can accept a shorter pattern.
Web Push accepts at most 32 characters from `[A-Za-z0-9_-]` as the `Topic` header.
If the topic does not fit, the gateway sends no `Topic` header, and the provider does not collapse the push notification.
Thus a device shows one push notification for each topic that fits and can show several for a topic that does not fit.

### 4.8 The checks of a web push endpoint

A web push endpoint comes from the client, and the gateway sends a request to it.
The `web-push` package parses the endpoint and checks nothing else in it.
The package does not check the scheme, the host or the address, and it does not follow a redirect.
Thus the gateway checks the endpoint itself.
The check has four parts:

- The scheme of the endpoint is `https`.
- The host of the endpoint is in the configured allowlist.
- The host of the endpoint is a name and not an IP address.
- No address to which the host resolves is a private, loopback or link-local address.

An entry of the allowlist is a host name or a pattern that starts with `*.`.
For an iPhone the allowlist holds `*.push.apple.com`.
The gateway runs the check when a device registers and again before each send.
The second check finds a host that resolves to another address after the registration.
If the check fails before a send, the gateway sends no request and records the result `unknown`.
The gateway then tries again, and each attempt runs the check again.
The device stays registered.

### 4.9 The Web Push request

The Web Push adapter sends one request to the endpoint of the subscription for each push notification.
The `web-push` package encrypts the payload with the keys of the subscription.
The package also signs the request with the VAPID private key and sets the headers of the request.
The gateway gives the package the time to live, the urgency and the collapse identifier.
The time to live is the number of whole seconds until the expiry time of the message, and it is never below 0.
The urgency is `high`, so that the provider delivers the push notification immediately.
The collapse identifier is the `Topic` header, and section 4.7 tells when the gateway sends it.
The push payload is at most 3993 bytes before the encryption.
A request with no activity on its connection for 10 seconds ends, and the gateway records the result `unknown`.

### 4.10 The results of a Web Push answer

The `web-push` package gives the answer of the provider to the gateway and does not classify it.
The package reports a status from 200 to 299 as a success and every other status as an error.
An error carries the status, the headers and the body of the answer of the provider.
Table 2 gives the result and the reason for each answer.

Table 2: The results of a Web Push answer

| Answer of the provider | Result | Reason |
| --- | --- | --- |
| status 200 to 299 | `sent` | none |
| status 404 or 410 | `rejected` | `unregistered` |
| status 429 | `rejected` | `rate_limited` |
| status 400, 401, 403, 405 or 413 | `rejected` | `rejected` |
| status 500 to 599 | `rejected` | `error` |
| another status | `rejected` | `rejected` |
| no answer | `unknown` | none |

The wait time of `rate_limited` comes from the `Retry-After` header of the answer.
If the answer has no `Retry-After` header, the gateway uses the wait times of the retries.
A request that the package refuses to send gives no answer, and a network error gives no answer.

## 5. Requirements

### Device registration

- **PSH-1** The gateway must accept a device registration with a connection token only at the path `/v1/devices` with the method `POST`.
- **PSH-2** The gateway must answer a registration at the path `/v1/devices` without a valid connection token with status 401.
- **PSH-3** The gateway must answer a device registration with status 400 if the device identifier, the platform or the token is invalid.
- **PSH-4** The gateway must answer a new device registration with status 201 and a known device registration with status 200.
- **PSH-5** If a client registers a known device identifier again, the gateway must replace the token of the device.
- **PSH-6** If a device token is registered to another account, the gateway must remove the device from that account.
- **PSH-7** The gateway must accept a device removal only at the path `/v1/devices/{device_id}` with the method `DELETE`.
- **PSH-8** When a device is removed, the gateway must remove its pending events from the queue.
- **PSH-9** The gateway must answer a device removal for an unknown device with status 404.
- **PSH-45** The gateway must answer a new device registration without key packages with status 201 and the kind `notifier`.
- **PSH-46** The gateway must answer a new device registration with key packages with status 201 and the kind `client`.
- **PSH-47** The gateway must accept a device registration with the platform `none` and no token.
- **PSH-48** The gateway must answer a device registration with status 400 if its platform is not `none` and has no configured adapter.

### Sending a push notification

- **PSH-10** The gateway must send a push notification only through the adapter of the platform of the device.
- **PSH-11** The push payload must contain the message identifier, the topic, the sequence number and a display text.
- **PSH-12** The push payload must not contain the application message or the content of the message.
- **PSH-13** The gateway must send one push notification for the newest pending message of each device and topic.
- **PSH-14** If a provider answers with the reason `unregistered`, the gateway must remove the registration of the device.
- **PSH-15** The gateway must not send a push notification again after the reason `rejected`.
- **PSH-16** If the result is `unknown` or the reason is `error`, the gateway must try again after 1, 2, 4, 8 and 16 seconds.
- **PSH-17** The gateway must stop after the fifth retry for one push notification.
- **PSH-18** If a provider answers with the reason `rate_limited`, the gateway must wait for the time of its `Retry-After` header.
- **PSH-49** The gateway must not send a push notification to a device of a revoked account.

### Web Push subscriptions

- **PSH-19** The gateway must reject a web push subscription whose endpoint host is not in the configured allowlist.
- **PSH-20** The gateway must reject a web push subscription whose endpoint resolves to a private, loopback or link-local address.
- **PSH-28** The gateway must reject a web push subscription without `endpoint`, a `p256dh` of 65 bytes or an `auth` of at least 16 bytes, with status 400.
- **PSH-29** The gateway must accept a web push subscription that carries the key `expirationTime`.
- **PSH-30** The gateway must store the device token of a web push device as the `endpoint` and the `keys` object of the subscription.
- **PSH-31** The gateway must reject a web push subscription whose endpoint scheme is not `https`.
- **PSH-32** The gateway must reject a web push subscription whose endpoint host is an IP address.
- **PSH-33** The gateway must check the endpoint of a web push device again before each send.
- **PSH-34** If the endpoint check fails before a send, the gateway must record the result `unknown` and send no request.

### Web Push requests

- **PSH-21** The gateway must encrypt the payload of a Web Push notification with the keys of the subscription.
- **PSH-35** The gateway must send every Web Push notification with the `web-push` package.
- **PSH-36** The gateway must not send a Web Push payload that is larger than 3993 bytes before encryption.
- **PSH-37** The gateway must send the `TTL` header of a Web Push notification as the seconds until its message expires.
- **PSH-38** The gateway must send the `Urgency` header `high` with every Web Push notification.
- **PSH-39** The gateway must end a Web Push request that is inactive for 10 seconds.
- **PSH-43** The gateway must record the result and the reason of a Web Push answer as table 2 gives them.
- **PSH-44** For a `rate_limited` Web Push answer, the gateway must take the wait time from the `Retry-After` header of the answer.

### The collapse identifier

- **PSH-22** The gateway must send the topic as the collapse identifier when the provider supports one and the topic fits it.
- **PSH-41** If a topic does not match `[A-Za-z0-9_-]{1,32}`, the gateway must send a Web Push notification without a `Topic` header.
- **PSH-42** The gateway must not send one `Topic` header value for two different topics of one device.

### Configuration of Web Push

- **PSH-40** The gateway must stop at start if the VAPID subject, public key or private key is not valid.

### Storage of device tokens

- **PSH-23** The gateway must store every device token in encrypted form.
- **PSH-24** If the message has a display text, the gateway must use it in the push payload.
- **PSH-25** If the message has no display text, the gateway must use a generic text in the push payload.
- **PSH-26** The gateway must reject a display text that is longer than 128 characters.
The number PSH-27 is out of use.

Refer to ENC-26 to ENC-39 of End-to-end encryption for the key packages of a device registration.
Refer to ENC-67 to ENC-69 of End-to-end encryption for the removal of a device from its groups.

## 6. Verification

In a procedure, a web push subscription is a token with the `endpoint` of the procedure and a valid `keys` object.

| Requirement | Procedure |
| --- | --- |
| PSH-1 | Send a `GET` request to `/v1/devices`. Make sure that the gateway answers with status 405. |
| PSH-2 | Send a registration to `/v1/devices` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| PSH-3 | Send a device registration with the platform `sms`. Make sure that the gateway answers with status 400. |
| PSH-4 | Register device `d1` for account `a1`. Register device `d1` for account `a1` again with another token. Make sure that the first answer has status 201 and the second answer has status 200. |
| PSH-5 | Register device `d1` for account `a1` with token `t1`. Register device `d1` again with token `t2`. Publish a message to account `a1`. Make sure that the provider receives the token `t2`. |
| PSH-6 | Register device `d1` for account `a1` with token `t1`. Register device `d9` for account `a2` with token `t1`. Publish a message to account `a1`. Make sure that the gateway sends no push notification to token `t1`. |
| PSH-7 | Send a `POST` request to `/v1/devices/d1`. Make sure that the gateway answers with status 405. |
| PSH-8 | Publish a message to account `a1` without an open session. Remove device `d1` of account `a1`. Make sure that the queue holds no pending event for device `d1`. |
| PSH-9 | Remove device `d9`, which is not registered. Make sure that the gateway answers with status 404. |
| PSH-45 | Register device `n1` for account `a1` without key packages. Make sure that the answer has status 201 and the kind `notifier`. |
| PSH-46 | Register device `d1` for account `a1` with one key package. Make sure that the answer has status 201 and the kind `client`. |
| PSH-47 | Register device `d1` for account `a1` with the platform `none` and no token. Make sure that the answer has status 201. |
| PSH-48 | Start the gateway without the APNs settings. Register a device with the platform `apns`. Make sure that the gateway answers with status 400. |
| PSH-10 | Register a device with the platform `fcm`. Publish a message to its account. Make sure that the FCM adapter receives the push notification and the APNs adapter receives none. |
| PSH-11 | Publish a message to account `a1`. Read the push payload at the test provider. Make sure that the payload has the message identifier, the topic, the sequence number and a display text. |
| PSH-12 | Publish a message with the marker `message-marker-1` in its application message to account `a1`. Read the push payload at the test provider. Make sure that the payload does not contain `message-marker-1`. |
| PSH-13 | Hold the adapter of the platform. Publish three messages to account `a1` on topic `alerts` without an open session. Release the adapter. Make sure that the gateway sends one push notification with the identifier of the third message. |
| PSH-14 | Configure the test provider to answer with the reason `unregistered`. Publish a message to account `a1`. Make sure that the gateway removes the registration of device `d1`. |
| PSH-15 | Configure the test provider to answer with the reason `rejected`. Publish a message to account `a1`. Advance the clock by 60 seconds. Make sure that the gateway sends one push notification. |
| PSH-16 | Configure the test provider to answer with the reason `error`. Publish a message to account `a1`. Make sure that the gateway sends the push notification again after 1, 2, 4, 8 and 16 seconds. |
| PSH-17 | Configure the test provider to answer with the reason `error`. Publish a message to account `a1`. Advance the clock by 60 seconds. Make sure that the gateway sends six push notifications in total. |
| PSH-18 | Configure the test provider to answer with the reason `rate_limited` and the header `Retry-After: 20`. Publish a message to account `a1`. Make sure that the gateway sends the push notification again after 20 seconds. |
| PSH-49 | Revoke account `a1`. Publish a message to account `a1`. Make sure that the gateway sends no push notification to the devices of `a1`. |
| PSH-19 | Configure an allowlist with the host `fcm.googleapis.com`. Register a device with the platform `webpush` and the endpoint `https://example.com/push`. Make sure that the gateway answers with status 400. |
| PSH-20 | Configure an allowlist that contains `localhost`. Register a device with the platform `webpush` and the endpoint `https://localhost/push`. Make sure that the gateway answers with status 400. |
| PSH-28 | Send a device registration with the platform `webpush` and a token without the key `keys`. Send one with a `p256dh` of 64 bytes. Send one with an `auth` of 15 bytes. Make sure that the gateway answers each registration with status 400. |
| PSH-29 | Send a device registration with the platform `webpush`, a valid subscription and `expirationTime` 1. Make sure that the gateway answers with status 201. |
| PSH-30 | Register a device with the platform `webpush` and a valid subscription. Read the device token in the data directory. Make sure that the token has the `endpoint` and a `keys` object with `p256dh` and `auth`. |
| PSH-31 | Configure an allowlist with the host `fcm.googleapis.com`. Register a device with the platform `webpush` and the endpoint `http://fcm.googleapis.com/push`. Make sure that the gateway answers with status 400. |
| PSH-32 | Configure an allowlist that contains `127.0.0.1`. Register a device with the platform `webpush` and the endpoint `https://127.0.0.1/push`. Make sure that the gateway answers with status 400. |
| PSH-33 | Configure an allowlist with the host of the test push service. Register a device with the platform `webpush` and a subscription of that host. Publish a message to its account. Start the gateway again with an allowlist without that host. Publish another message. Make sure that the test push service receives the first request and no second request. |
| PSH-34 | Configure an allowlist with the host of the test push service. Register a device with the platform `webpush` and a subscription of that host. Start the gateway again with an allowlist without that host. Publish a message to its account. Make sure that the test push service receives no request, the gateway records the result `unknown` and the device stays registered. |
| PSH-21 | Register a device with the platform `webpush` and a valid subscription. Publish a message to its account. Make sure that the test push service receives a payload that it can decrypt with the keys of the subscription. |
| PSH-35 | Register a device with the platform `webpush` and a valid subscription. Publish a message to its account. Make sure that the request to the test push service has the header `content-encoding` `aes128gcm` and an `authorization` header that starts with `vapid t=`. |
| PSH-36 | Publish a message with a display text of 128 characters on a topic of 64 characters to a web push device. Decrypt the recorded payload with the keys of the subscription. Make sure that the payload has at most 3993 bytes. |
| PSH-37 | Publish a message with a time to live of 60 seconds to a web push device. Make sure that the header `TTL` of the request to the test push service is `60` or `59`. |
| PSH-38 | Publish a message to a web push device. Make sure that the request to the test push service has the header `Urgency` with the value `high`. |
| PSH-39 | Configure the test push service to accept the connection and send no answer. Publish a message to a web push device. Make sure that the gateway ends the request after 10 seconds and records the result `unknown`. |
| PSH-44 | Configure the test push service to answer with status 429 and the header `Retry-After: 20`. Publish a message to a web push device. Make sure that the gateway sends the request again after 20 seconds. |
| PSH-22 | Register a device with the platform `apns`. Publish a message to its account on topic `alerts`. Make sure that the request to the provider has the header `apns-collapse-id` with the value `alerts`. |
| PSH-41 | Publish a message on the topic `team.alerts` to a web push device. Make sure that the request to the test push service has no `Topic` header. |
| PSH-42 | Publish a message on the topic `team.alerts` and a message on the topic `team-alerts` to one web push device. Make sure that the first request has no `Topic` header and the second request has the header `team-alerts`. |
| PSH-40 | Start the gateway with the VAPID subject `https://localhost`. Make sure that the gateway stops and the output names the setting. Start the gateway with a VAPID public key of 64 bytes. Make sure that the gateway stops and the output names the setting. Start the gateway with a VAPID public key of 65 bytes that ends with `=`. Make sure that the gateway stops and the output names the setting. Start the gateway with a VAPID private key of 31 bytes. Make sure that the gateway stops and the output names the setting. |
| PSH-23 | Register a device with the token `token-marker-1`. Read the data directory of the gateway. Make sure that the stored bytes do not contain `token-marker-1`. |
| PSH-24 | Publish a message with the display text `display-marker-3` to account `a1`. Read the push payload at the test provider. Make sure that the payload contains `display-marker-3`. |
| PSH-25 | Publish a message without a display text to account `a1`. Read the push payload at the test provider. Make sure that the payload contains the generic text of the gateway. |
| PSH-26 | Send a publish request with a display text of 129 characters. Make sure that the gateway answers with status 400. |

The procedure of PSH-43 has one trial for each answer of table 2.

- **PSH-43** Configure the test push service to answer with status 201. Register a device with the platform `webpush` and publish a message to its account.
  Expect the result `sent`.
  Configure the test push service to answer with status 410. Register the device again and publish a message.
  Expect the result `rejected` with the reason `unregistered`.
  Configure the test push service to answer with status 429. Register the device again and publish a message.
  Expect the result `rejected` with the reason `rate_limited`.
  Configure the test push service to answer with status 403. Register the device again and publish a message.
  Expect the result `rejected` with the reason `rejected`.
  Configure the test push service to answer with status 503. Register the device again and publish a message.
  Expect the result `rejected` with the reason `error`.
  Configure the test push service to answer with status 301. Register the device again and publish a message.
  Expect the result `rejected` with the reason `rejected`.
  Stop the test push service. Register the device again and publish a message.
  Expect the result `unknown`.
