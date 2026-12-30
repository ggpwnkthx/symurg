# Glossary

This file gives the technical names that the specifications use.
Each name has one definition.

Section 3 of each specification has the names of its subject, with the same definitions.
If a specification needs a new technical name, add the name here first.
Then copy the name and its definition into section 3 of the specification, without a change.

## Terms

The third column gives the title of each specification that has the term in its section 3.

| Term | Definition | Specifications |
| --- | --- | --- |
| account | An account is the identity that owns devices and receives messages. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls, Web app |
| adapter | An adapter is the gateway component that sends push notifications to one platform. | Push notifications, Service operations |
| application message | An application message is the encrypted message that a member sends in a group. | Messaging, End-to-end encryption, Push notifications, Security controls |
| audit event | An audit event is a record of a security relevant action that holds no secret. | End-to-end encryption, Security controls, Service operations |
| channel | A channel is the kind of group that carries a message: `device`, `service` or `conversation`. | Messaging, End-to-end encryption |
| client | A client is the application on a client device. | Connection, Messaging, Push notifications, Security controls |
| client device | A client device is a device that holds a signature key and can be a member of a group. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls |
| close code | A close code is the number that tells why a session ended. | Connection |
| collapse identifier | A collapse identifier is the value by which a provider replaces an older pending push notification with a newer one. | Push notifications |
| commit | A commit is the message that changes the members or the keys of a group. | Messaging, End-to-end encryption |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls, Web app |
| conversation group | A conversation group is the group of the client devices of two accounts. | Messaging, End-to-end encryption |
| credential | A credential is the connection token that a leaf carries to prove the identity of its member. | End-to-end encryption, Security controls |
| device | A device is a client installation that is registered to an account. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls, Web app |
| device group | A device group is the group of the client devices of one account. | Messaging, End-to-end encryption |
| device token | A device token is the identifier that a push provider assigns to one device. | Push notifications, Security controls |
| display text | A display text is the short clear text that a sender can give for a message so that a push notification shows it. | Messaging, Push notifications, Security controls |
| epoch | An epoch is the version of the keys of a group between two commits. | Messaging, End-to-end encryption |
| event number | An event number is the number that orders the group events of one group. | Messaging, End-to-end encryption |
| frame | A frame is one unit of data that a session carries in one direction. | Connection, Messaging |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls, Service operations, Web app |
| grant | A grant is the permission that lets a sender send messages to an account. | Messaging, Security controls |
| group | A group is the set of members that share one set of encryption keys. | Messaging, End-to-end encryption, Push notifications, Service operations |
| group context | A group context is the public state of a group at one epoch. | End-to-end encryption |
| group event | A group event is a commit, a welcome or an application message that the gateway sends in order. | Messaging, End-to-end encryption |
| heartbeat | A heartbeat is a frame that one side sends at a fixed interval to prove that the session is alive. | Connection, Service operations |
| idempotency key | An idempotency key is the identifier that a sender assigns to a message so that a repeated message creates one message. | Messaging |
| key package | A key package is the signed public key material that a member publishes so that a group can add it. | End-to-end encryption, Push notifications |
| leaf | A leaf is the entry of one member in the ratchet tree of a group. | End-to-end encryption |
| member | A member is a client device or a service that belongs to a group. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls |
| message | A message is the unit of content that a sender sends to a recipient on a topic. | Messaging, End-to-end encryption, Push notifications, Security controls |
| notification permission | The notification permission is the permission of a web app to show notifications on a device. | Web app |
| notifier | A notifier is a device that receives push notifications and holds no key. | Connection, Push notifications, Web app |
| operator credential | An operator credential is the key pair that an operator uses to sign its requests. | Messaging, Security controls |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. | Connection, Security controls, Web app |
| pending event | A pending event is a group event that waits in the queue until its member sends a receipt or the gateway removes it. | Messaging, Push notifications |
| platform | A platform is the push service family of a device, for example APNs, FCM or Web Push. | Push notifications, Service operations |
| proof of possession | A proof of possession is the DPoP proof that the holder of a connection token sends with a request. | Connection, Security controls |
| provider | A provider is the push service of a platform that delivers push notifications to devices. | Push notifications, Service operations |
| publish policy | The publish policy is the configured rules that tell which service may publish to which account and topic. | Connection, Messaging, End-to-end encryption, Security controls |
| publisher | A publisher is anything that sends a notification on a channel that it has permission to publish to. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls |
| push notification | A push notification is the notice that a provider shows on a device. | Messaging, Push notifications, Web app |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. | Push notifications, Security controls, Web app |
| queue | The queue is the store of pending events, with one list for each member. | Messaging, Push notifications, Service operations |
| ratchet tree | A ratchet tree is the public key structure that holds the keys of the members of a group. | End-to-end encryption |
| rate limit | A rate limit is the maximum number of operations in a time window. | Connection, Messaging, End-to-end encryption, Security controls |
| receipt | A receipt is the frame that a member sends after it processes a group event. | Messaging |
| recipient | A recipient is the account or the service that a message is sent to. | Messaging, Push notifications |
| scope | A scope is a permission value in a connection token that the gateway compares with its configured scope. | Connection |
| sender | The sender of a message is the member that sent it. | Messaging, End-to-end encryption, Push notifications |
| sequence number | A sequence number is the number that orders the messages of one group and topic. | Messaging, End-to-end encryption, Push notifications |
| service | A service is a server-side sender that publishes notifications to accounts under the publish policy. | Connection, Messaging, End-to-end encryption, Push notifications, Security controls |
| service group | A service group is the group of the client devices of one account and one service. | Messaging, End-to-end encryption |
| service worker | A service worker is the background script of a web app that receives push messages and shows notifications. | Web app |
| session | A session is the WebSocket connection of one member, from its upgrade to its close. | Connection, Messaging, Push notifications, Security controls, Service operations |
| sign-in session | A sign-in session is the server-side record that links a browser cookie to the connection token of an account. | Security controls, Web app |
| signature key | A signature key is the Ed25519 key pair that a member uses to sign its key packages, its commits, its messages and its proofs of possession. | Connection, End-to-end encryption, Security controls |
| token issuer | The token issuer is the OpenID Connect provider that signs the connection tokens. | Connection, Web app |
| topic | A topic is the name that separates the messages of a group into streams. | Messaging, End-to-end encryption, Push notifications |
| topic settings | Topic settings are the lifetime that an operator sets for one account and topic. | Messaging, End-to-end encryption, Security controls |
| VAPID | VAPID is the standard that identifies the sender of a Web Push notification with a key pair. | Push notifications, Web app |
| web app | The web app is the page and the service worker that the gateway serves for push notifications on a phone. | Web app |
| web app manifest | A web app manifest is the JSON file that tells a browser how a website runs as an app from the Home Screen. | Web app |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. | Push notifications, Security controls, Web app |
| welcome | A welcome is the message that gives a new member the state of a group. | End-to-end encryption |

## Names of states

- The states of a pending event are `queued`, `delivered` and `expired`. Table 3 of Messaging gives the definitions.
- The states of a session are `waiting`, `open` and `closed`. Section 4.2 of Connection gives the definitions.
- The states of a key package are `available`, `taken` and `used`. Table 2 of End-to-end encryption gives the definitions.
- The states of a grant are `granted`, `replied` and `revoked`. Table 2 of Messaging gives the definitions.
- The results of a push notification are `sent`, `rejected` and `unknown`. Table 1 of Push notifications gives the definitions.
- The states of the page of the web app are `install`, `unsupported`, `signin_failed`, `signin`, `denied`, `ready`, `on` and `failed`. Table 2 of Web app gives the definitions.

## Decisions about words

The writers had to decide these words themselves, because each has more than one meaning in common use.
The project owner defined the word `publisher`.
Use each word only as this table tells.

| Word | Decision | Use |
| --- | --- | --- |
| `send` | Technical verb | A sender sends a message to a recipient. The gateway sends a group event to a session or a push notification to a provider. |
| `deliver` | Technical verb | A provider delivers a push notification to a device. The gateway never delivers a push notification to a device. The delivery of a group event on a session is the work of the gateway. |
| `store` | Technical verb | The gateway stores a message in the queue or a device in the device list. A client stores a message on its device. |
| `encrypt` | Technical verb | A client encrypts the content of a message. The gateway never encrypts or decrypts the content of a message. |
| `add` | Technical verb | A member adds another member to a group with a commit. |
| `must not` | Approved words | A prohibition in a requirement. |
| `client` | Approved word | A device application. A browser is a client, and a service is not a client. |
| `publisher` | Approved word | Anything that sends a notification on a channel that it has permission to publish to. A client device and a service are both publishers when they send. |
| `service` | Approved word | A server-side sender that publishes notifications under the publish policy. A service has no device and opens a session without a device identifier. |
