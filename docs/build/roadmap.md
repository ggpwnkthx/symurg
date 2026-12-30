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
| M1-S1 | Foundation and sessions | 71 |
| M1-S2 | Devices and messaging | 62 |
| M1-S3 | History and push notifications | 31 |
| Total | 3 sprints | 164 |

## M1 gateway

Directory: docs/build/m1-gateway/
Goal: A gateway accepts authenticated sessions, delivers encrypted messages to the devices of an account and sends push notifications.
Exit demonstration: `bun run scripts/demo-s3.ts`
Expected result: `push notification sent for topic alerts` and `push_sent_total{platform="apns"} 1`

1. Run `bun install` in the repository.
2. Run `bun run check` and make sure that every test passes.
3. Run `bun run scripts/demo-s3.ts` and watch the lines of the result.

### M1-S1 Foundation and sessions

- Goal: A gateway process starts from its environment, answers its HTTP paths and accepts authenticated WebSocket sessions.
- Requirements: OPS 1-6, 9-10; SEC 1-8, 10-11, 13-16, 18-19, 21-23; CON 1-26, 28-37; PSH 1-6; ENC 1-2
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
- Requirements: ENC 16-25; PSH 10-22, 24-27; OPS 7-8; SEC 9, 17
- Specifications: docs/specs/encryption/end-to-end-encryption.md, docs/specs/push/push-notifications.md, docs/specs/operations/service-operations.md, docs/specs/security/security-controls.md
- Depends on: M1-S2
- Deliveries:
  - A device that registers later reads the history of a topic and receives a wrapped key from another device
  - The gateway sends a push notification through the adapter of the platform of the device
  - A failed push notification is tried again, and an invalid device token is removed
  - The metrics path answers, the audit events are complete, and the demonstration script shows a push notification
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
