# Roadmap

This file gives the milestones and sprints of the build plan, in the sequence of work.
Each requirement of `docs/specs/` is in exactly one sprint or in the section Deferred.
The plan builds a proof of concept: one gateway process with its own data directory.

How to read a sprint entry:

- `Requirements` uses the short form `REQ 1-9, 40; SYS 20-29`. It means REQ-1 to REQ-9, REQ-40 and SYS-20 to SYS-29.
- `Specifications` gives the files below `docs/specs/`.
- `Depends on` names the sprint that must be complete first. Sprints run in the sequence of this file.
- A sprint has 3 to 15 numbered task cards.
- `Deliveries` are statements that a test or a command shows. The sprint file must cover each of them.

## Summary

| Sprint | Title | Requirements |
| --- | --- | --- |
| M1-S1 | Foundation and authentication | 58 |
| M1-S2 | Sessions and devices | 49 |
| M1-S3 | Key packages and groups | 62 |
| M1-S4 | Messaging | 75 |
| M1-S5 | Push notifications | 36 |
| M2-S1 | The web app and its sign-in | 48 |
| Total | 6 sprints | 328 |

## M1 gateway

Directory: docs/build/m1-gateway/
Goal: A gateway accepts authenticated sessions, delivers the encrypted messages of the groups of its accounts and sends push notifications.
Exit demonstration: `bun run scripts/demo-s5.ts`
Expected result: `push notification sent for topic alerts` and `push_sent_total{platform="apns"} 1`

1. Run `bun install` in the repository.
2. Run `bun run check` and make sure that every test passes.
3. Run `bun run scripts/demo-s5.ts` and watch the lines of the result.

### M1-S1 Foundation and authentication

- Goal: A gateway process starts from its environment, answers its HTTP paths and checks the credentials of every request.
- Requirements: OPS 1-14; SEC 1-8, 10-15, 18-19, 21-26, 29-32, 36; CON 10-12, 31-34, 41-49, 54
- Specifications: docs/specs/connection/connection.md, docs/specs/security/security-controls.md, docs/specs/operations/service-operations.md
- Depends on: none
- Deliveries:
  - A gateway starts from the environment and answers its health paths
  - A request with a valid connection token and proof of possession passes the check, and each invalid token is refused
  - A signed operator request revokes an account, and a token of that account is refused
  - The metrics path answers, and the demonstration script shows an accepted request and a refused request
- Carried: None.

### M1-S2 Sessions and devices

- Goal: A device or a service opens an authenticated session, and the gateway closes a session for each limit and each close code.
- Requirements: CON 1-9, 13-26, 28-30, 35-40, 50-53; PSH 1-7, 9, 23, 45-48
- Specifications: docs/specs/connection/connection.md, docs/specs/push/push-notifications.md
- Depends on: M1-S1
- Deliveries:
  - A client registers a device, and the gateway keeps its token encrypted
  - A device opens an authenticated session that receives a heartbeat
  - A service session is bound to its service, and a notifier is refused
  - The gateway closes a session for a token that expires, for a revoked account, for a removed device and for each limit
  - The demonstration script shows a session from its opening to the idle close
- Carried: None.

### M1-S3 Key packages and groups

- Goal: Members publish key packages, create groups and change them with commits, and the gateway orders the events of each group.
- Requirements: ENC 2-6, 26-65, 67-73, 78-85, 89-90
- Specifications: docs/specs/encryption/end-to-end-encryption.md
- Depends on: M1-S2
- Deliveries:
  - A member publishes key packages, and the gateway checks each one and keeps a pool
  - The key package directory answers for the devices of an account and for a service
  - A member creates a group, and a commit adds and removes members
  - The events of a group reach each member in their order, and a barrier waits for the receipts
  - The gateway tells the members the pending changes, and a broken group is replaced
- Carried: None.

### M1-S4 Messaging

- Goal: Services and members send messages into the groups of their accounts, and the gateway queues each message for every member and delivers it on the sessions.
- Requirements: MSG 1-5, 7-63; ENC 7, 13-15, 66, 74-77; CON 27; OPS 15; PSH 26; SEC 27
- Specifications: docs/specs/messaging/messaging.md, docs/specs/encryption/end-to-end-encryption.md
- Depends on: M1-S3
- Deliveries:
  - An account and an operator set, revoke and read the grants, and an operator sets the settings of a topic
  - A service sends a publish request that gets 202, and each failed check gives its status
  - A message gets its identifier, its sequence number and one pending event for each member
  - A member receives the events on its session, and its receipts remove them from the queue
  - A member sends a publish frame and gets a published frame or an error frame
  - The gateway keeps the application message opaque, and the demonstration script shows a message from one device to another
- Carried: None.

### M1-S5 Push notifications

- Goal: The gateway sends push notifications through the adapters of the platforms, tries again after a failure and checks a web push endpoint.
- Requirements: PSH 8, 10-22, 24-25, 28-44, 49; SEC 9, 17
- Specifications: docs/specs/push/push-notifications.md, docs/specs/security/security-controls.md
- Depends on: M1-S4
- Deliveries:
  - The gateway sends a push notification through the adapter of the platform of the device
  - A failed push notification is tried again, and an invalid device token removes the device
  - A web push subscription is checked at registration and before each send
  - The Web Push request is encrypted, signed and classified by the answer of the provider
  - The audit events are complete, and the demonstration script shows a push notification
- Carried: None.

## M2 web app

Directory: docs/build/m2-web-app/
Goal: A person signs in to the web app, adds it to the Home Screen of an iPhone and receives a push notification.
Exit demonstration: `bun run scripts/demo-m2.ts`
Expected result: `web push notification sent for topic alerts` and `notification shown with title New message`
The demonstration runs the service worker in a test browser.
The checks on an iPhone are in the section Checks by a person.

1. Run `bun install` in the repository.
2. Run `bun run check` and make sure that every test passes.
3. Run `bun run scripts/demo-m2.ts` and watch the lines of the result.

### M2-S1 The web app and its sign-in

- Goal: The gateway serves the web app and signs a person in, the page registers a notifier for Web Push, and the service worker shows the notification.
- Requirements: WEB 1-18, 20-21, 23-47; SEC 33-35
- Specifications: docs/specs/web-app/web-app.md, docs/specs/security/security-controls.md
- Depends on: M1-S5
- Deliveries:
  - The gateway serves the page, the manifest, the service worker, the icons and the VAPID public key
  - The page shows its state and asks for the permission from a tap
  - The page subscribes and registers the device with the cookie of its sign-in session
  - The service worker shows a notification for every push
  - The gateway signs the person in with a bound connection token and keeps it in memory
  - The demonstration script shows a notification from a publish request
  - The gateway tells the page whether it has a sign-in session
  - The gateway redirects a failed sign-in to /?signin=failed and the page shows it
- Carried: None.

## Deferred

| Requirement | Reason |
| --- | --- |

## Partly deferred

| Requirement | Sprint | Part in the plan | Part that is deferred |
| --- | --- | --- | --- |

## Checks by a person

| Requirement | From | What the person does |
| --- | --- | --- |
| SEC-29 | M1-S1 | A person starts the gateway with `TLS_CERT_FILE` and `TLS_KEY_FILE` and connects with `openssl s_client -tls1_2`. The handshake fails. |
| CON-38 | M1-S2 | A person opens a session with the header `Sec-WebSocket-Extensions: permessage-deflate` and reads the answer of the handshake. The answer has no `Sec-WebSocket-Extensions` header. |
| PSH-21 | M1-S5 | A person sends a Web Push notification to a real browser subscription and sees it on the device. |
| WEB-7 | M2-S1 | On an iPhone with iOS 16.4 or later, a person signs in and opens the web app from the Home Screen. The page shows the control `Enable notifications` and no install message. |
| WEB-8 | M2-S1 | On an iPhone with iOS 16.4 or later, a person opens the page in a Safari tab. The page shows `Add this website to your Home Screen, then open it from there.` and no control. An iPad shows the same message. |
| WEB-12 | M2-S1 | On an iPhone, a person opens the web app from the Home Screen and sees no permission request. A tap on `Enable notifications` makes iOS ask for the permission. |
| WEB-13 | M2-S1 | On an iPhone, a person taps `Enable notifications` and denies the permission. The page shows `Notifications are off. Turn them on in Settings.` and no control. |
| WEB-14 | M2-S1 | On an iPhone, a person grants the permission, closes the web app and opens it again. The gateway receives a second registration. |
| WEB-24 | M2-S1 | On an iPhone, a person sends three push notifications to the web app. The iPhone shows three notifications and keeps the permission. |
| WEB-27 | M2-S1 | On an iPhone, a person taps a notification. The web app opens or comes to the front. |
