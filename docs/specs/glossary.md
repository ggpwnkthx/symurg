# Glossary

This file gives the technical names that the specifications use.
Each name has one definition.

Section 3 of each specification has the names that the specification uses, with the same definitions.
If a specification needs a new technical name, add the name here first.
Then copy the name and its definition into section 3 of the specification, without a change.

## Terms

The third column gives the title of each specification that has the term in its section 3.

| Term | Definition | Specifications |
| --- | --- | --- |
| account | An account is the identity that owns devices and receives messages. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls |
| adapter | An adapter is the gateway component that sends push notifications to one platform. | Push notifications, Service operations |
| audit event | An audit event is a record of a security relevant action that holds no secret. | Security controls, Service operations |
| client | A client is the application on a device that opens a session with the gateway. | Connection, Messaging, Push notifications |
| close code | A close code is the number that tells why a session ended. | Connection |
| collapse identifier | A collapse identifier is the value by which a provider replaces an older pending push notification with a newer one. | Push notifications |
| connection token | A connection token is the short-lived credential that a client presents to open a session. | Connection, End-to-end encryption, Push notifications, Security controls, Web app |
| content key | A content key is the symmetric key that encrypts the content of one message. | End-to-end encryption |
| device | A device is a client installation that is registered to an account. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls, Web app |
| device public key | A device public key is the X25519 key that a device registers so that senders can wrap content keys for it. | End-to-end encryption, Web app |
| device token | A device token is the identifier that a push provider assigns to one device. | Push notifications, Security controls |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. | Push notifications, Security controls |
| envelope | An envelope is the encrypted content of a message together with the content key wrapped for each recipient device. | Messaging, End-to-end encryption |
| frame | A frame is one unit of data that a session carries in one direction. | Connection, Messaging |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls, Service operations, Web app |
| heartbeat | A heartbeat is a frame that one side sends at a fixed interval to prove that the session is alive. | Connection, Service operations |
| history copy | A history copy is the copy of a message that the gateway keeps for devices that register later. | Messaging, End-to-end encryption |
| idempotency key | An idempotency key is the identifier that a sender assigns to a message so that a repeated message creates one message. | Messaging |
| message | A message is the unit of content that a sender sends to an account on a topic. | Messaging, End-to-end encryption, Push notifications, Security controls |
| notification permission | The notification permission is the permission of a web app to show notifications on a device. | Web app |
| operator credential | An operator credential is the credential that an operator presents to manage accounts and topic settings. | Messaging, Security controls |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. | Connection, Security controls |
| pending message | A pending message is a message that waits in the queue until a device sends a receipt or the message expires. | Messaging, Push notifications |
| platform | A platform is the push service family of a device, for example APNs, FCM or Web Push. | Push notifications, Service operations |
| provider | A provider is the push service of a platform that delivers push notifications to devices. | Push notifications, Service operations |
| publish credential | A publish credential is the credential that a publisher presents to send a message. | Messaging, Security controls |
| publish policy | The publish policy is the configured rules that tell which publish credential may send to which account and topic. | Messaging, Security controls |
| publisher | A publisher is a server-side service that sends messages to accounts with a publish credential. | Messaging, Security controls |
| push notification | A push notification is the notice that a provider shows on a device that has no active session. | Messaging, Push notifications, Web app |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. | Push notifications, Security controls, Web app |
| queue | The queue is the store of pending messages, with one list for each device. | Messaging, Push notifications, Service operations |
| rate limit | A rate limit is the maximum number of operations in a time window. | Connection, Messaging, Security controls |
| receipt | A receipt is the frame that a client sends after it stores a message. | Messaging |
| scope | A scope is a permission value in a connection token that the gateway compares with its configured scope. | Connection |
| sender | The sender of a message is the account of the client or the publish credential that sent it. | Messaging, End-to-end encryption |
| sequence number | A sequence number is the number that orders the messages of one account and topic. | Messaging, Push notifications |
| service worker | A service worker is the background script of a web app that receives push messages and shows notifications. | Web app |
| session | A session is the WebSocket connection of one device, from authentication to its close. | Connection, Messaging, Push notifications, Security controls, Service operations |
| token issuer | The token issuer is the OpenID Connect provider that signs the connection tokens. | Connection |
| topic | A topic is the name that separates the messages of an account into streams. | Messaging, End-to-end encryption, Push notifications |
| topic settings | Topic settings are the lifetime and the history flag that an operator sets for one account and topic. | Messaging, End-to-end encryption, Security controls |
| VAPID | VAPID is the standard that identifies the sender of a Web Push notification with a key pair. | Push notifications, Web app |
| web app | The web app is the page and the service worker that the gateway serves for push notifications on a phone. | Web app |
| web app manifest | A web app manifest is the JSON file that tells a browser how a website runs as an app from the Home Screen. | Web app |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. | Push notifications, Security controls, Web app |
| wrapped key | A wrapped key is a content key encrypted for one device public key with HPKE. | End-to-end encryption |

## Names of states

- The states of a pending message are `queued`, `delivered` and `expired`. Table 1 of Messaging gives the definitions.
- The states of a session are `waiting`, `open` and `closed`. Section 4.2 of Connection gives the definitions.
- The results of a push notification are `sent`, `rejected` and `unknown`. Table 1 of Push notifications gives the definitions.
- The states of the page of the web app are `install`, `unsupported`, `denied`, `ready`, `on`, `token` and `failed`. Table 2 of Web app gives the definitions.

## Decisions about words

The writers had to decide these words themselves, because each has more than one meaning in common use.
Use each word only as this table tells.

| Word | Decision | Use |
| --- | --- | --- |
| `send` | Technical verb | A sender sends a message to an account. The gateway sends a message to a session or a push notification to a provider. |
| `deliver` | Technical verb | A provider delivers a push notification to a device. The gateway never delivers to a device. |
| `store` | Technical verb | The gateway stores a message in the queue or a device in the device list. A client stores a message on its device. |
| `encrypt` | Technical verb | A client encrypts the content of a message. The gateway never encrypts or decrypts the content of a message. |
| `wrap` | Technical verb | A sender wraps a content key for a device public key. The noun is "wrapped key". |
| `must not` | Approved words | A prohibition in a requirement. |
| `client` | Approved word | A device application. A browser is a client, and a publisher is not a client. |
