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
| M1-S1 | Foundation and sessions | 72 |
| M1-S2 | Devices and messaging | 62 |
| M1-S3 | History and push notifications | 47 |
| M2-S1 | The web app and its notifications | 27 |
| Total | 4 sprints | 208 |

## M1 gateway

Directory: docs/build/m1-gateway/
Goal: A gateway accepts authenticated sessions, delivers encrypted messages to the devices of an account and sends push notifications.
Exit demonstration: `bun run scripts/demo-s3.ts`
Expected result: `push notification sent for topic alerts`, `web push notification sent for topic alerts`, `push_sent_total{platform="apns"} 1` and `push_sent_total{platform="webpush"} 1`

1. Run `bun install` in the repository.
2. Run `bun run check` and make sure that every test passes.
3. Run `bun run scripts/demo-s3.ts` and watch the lines of the result.

### M1-S1 Foundation and sessions

- Goal: A gateway process starts from its environment, answers its HTTP paths and accepts authenticated WebSocket sessions.
- Requirements: OPS 1-6, 9-10; SEC 1-8, 10-11, 13-16, 18-19, 21-23; CON 1-26, 28-37; PSH 1-6, 40; ENC 1-2
- Specifications: docs/specs/connection/connection.md, docs/specs/security/security-controls.md, docs/specs/operations/service-operations.md, docs/specs/push/push-notifications.md, docs/specs/encryption/end-to-end-encryption.md
- Depends on: none
- Deliveries:
  - A gateway starts from the environment and answers its health paths
  - A client registers a device and opens an authenticated session that receives a heartbeat
  - The gateway closes a session for each limit and each close code of the specification
  - The demonstration script opens a session, receives a heartbeat and closes it
- Carried: None.

### M1-S2 Devices and messaging

- Goal: A publisher and a client send messages to an account, and the gateway queues each message for every device of that account.
- Requirements: PSH 7-9, 23; ENC 3-15; MSG 1-5, 7-44; CON 27; SEC 12
- Specifications: docs/specs/messaging/messaging.md, docs/specs/push/push-notifications.md, docs/specs/encryption/end-to-end-encryption.md, docs/specs/connection/connection.md, docs/specs/security/security-controls.md
- Depends on: M1-S1
- Deliveries:
  - A device is removed with its pending messages, its token is encrypted at rest, and the key directory answers
  - A publisher sends a message with a publish request, and the devices receive it on their sessions
  - A client sends a message with a publish frame and receives a published frame
  - The gateway rejects a message for its topic settings, its rate limit or its envelope
  - The demonstration script sends a message from a publisher to a device
- Carried: None.

### M1-S3 History and push notifications

- Goal: A topic with history keeps its messages for the devices that register later, and the gateway sends push notifications.
- Requirements: ENC 16-25; PSH 10-22, 24-39, 41-44; OPS 7-8; SEC 9, 17
- Specifications: docs/specs/encryption/end-to-end-encryption.md, docs/specs/push/push-notifications.md, docs/specs/operations/service-operations.md, docs/specs/security/security-controls.md
- Depends on: M1-S2
- Deliveries:
  - A device that registers later reads the history of a topic and receives a wrapped key from another device
  - The gateway sends a push notification through the adapter of the platform of the device, with the `web-push` package for Web Push
  - A failed push notification is tried again, and an invalid device token is removed
  - The metrics path answers, the audit events are complete, and the demonstration script shows a push notification
- Carried: None.

## M2 web app

Directory: docs/build/m2-web-app/
Goal: A person adds the web app to the Home Screen of an iPhone, grants the notification permission there and receives a push notification.
Exit demonstration: `bun run scripts/demo-m2.ts`
Expected result: `web push notification sent for topic alerts` and `notification shown with title New message`

1. Run `bun install` in the repository.
2. Run `bun run check` and make sure that every test passes.
3. Run `bun run scripts/demo-m2.ts` and watch the lines of the result.

### M2-S1 The web app and its notifications

- Goal: The gateway serves the files of the web app, the page registers the device for Web Push and the service worker shows the notification.
- Requirements: WEB 1-27
- Specifications: docs/specs/web-app/web-app.md
- Depends on: M1-S3
- Deliveries:
  - The gateway serves the page, the manifest, the service worker, the icons and the VAPID public key
  - The page shows the install steps and its state, and it asks for the permission from a tap
  - The page subscribes, registers the device with its key pair and shows the answer of the gateway
  - The service worker shows a notification for every push, and the script shows a notification from a publish request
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
| CON-19 | M1-S1 | A person sends a frame above 1 MiB and checks that the runtime closes the session with code 1009. |
| PSH-21 | M1-S3 | A person sends a Web Push notification to a real browser subscription and checks that it appears. |
| WEB-7 | M2-S1 | A person opens the web app from the Home Screen of an iPhone with iOS 16.4 or later and checks that the page shows the control `Enable notifications` and no install message. |
| WEB-8 | M2-S1 | A person opens the page in a Safari tab on an iPhone with iOS 16.4 or later and checks that it shows the steps for the Home Screen and no control. |
| WEB-8 | M2-S1 | A person opens the page in a Safari tab on an iPad with iPadOS 16.4 or later and checks that it shows the steps for the Home Screen and no control. |
| WEB-12 | M2-S1 | A person opens the web app from the Home Screen, checks that iOS shows no permission request, taps `Enable notifications` and checks that iOS asks for the permission. |
| WEB-13 | M2-S1 | A person taps `Enable notifications` on an iPhone, denies the permission and checks that the page shows `Notifications are off. Turn them on in Settings.` and no control. |
| WEB-14 | M2-S1 | A person grants the permission on an iPhone, closes the web app and opens it again, and checks that the gateway receives a second device registration. |
| WEB-19 | M2-S1 | A person with an iPhone on iOS 16.4 grants the permission and checks that the gateway receives a registration whose `public_key` has 32 bytes. |
| WEB-24 | M2-S1 | A person sends three push notifications to the web app on an iPhone and checks that the iPhone shows three notifications and keeps the permission. |
| WEB-27 | M2-S1 | A person taps a notification on an iPhone and checks that the web app opens or comes to the front. |
