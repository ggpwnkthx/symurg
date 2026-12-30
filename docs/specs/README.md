# Specifications

This directory holds the specifications of the messaging gateway.
The gateway is written in TypeScript and runs on the Bun runtime.
Each specification gives the observable behavior of one part of the product and the verification of each requirement.
A person who builds or reviews the product reads these files before the build plan.

## Files

Read them in this sequence.

| File | Contents | Who reads it |
| --- | --- | --- |
| `README.md` | This file | A person, one time |
| `glossary.md` | The technical names and the decisions about words | Every reader |
| `decisions.md` | The decisions that the requirements contain | The project owner, before the build |
| `connection/connection.md` | The handshake, the sessions, the heartbeat and the close codes | The builder of the gateway and of a client |
| `messaging/messaging.md` | The publish request, the queue, the receipts and the push fallback | The builder of the gateway and of a publisher |
| `encryption/end-to-end-encryption.md` | The device public keys, the envelope, the history copies and the key handover | The builder of the gateway and of a client |
| `push/push-notifications.md` | The devices, the adapters, the push payload and the retries | The builder of the gateway and of a client |
| `web-app/web-app.md` | The Home Screen, the permission, the subscription and the notification of the web app | The builder of the web app and the person who tests it on an iPhone |
| `security/security-controls.md` | The secrets, the logs, the audit events and the revocation | The builder of the gateway and its reviewer |
| `operations/service-operations.md` | The configuration, the health answers, the metrics and the shutdown | The builder of the gateway and its operator |

## How to read a specification

1. Read section 1 and section 2 for the subject and the limits of the file.
2. Read section 4 for the concepts, then section 5 for the requirements.
3. Use section 6 to check a requirement: it gives the condition, the action and the exact result.

## Design rules

The decisions in `decisions.md` refer to these rules by number.

| Number | Rule | Reason |
| --- | --- | --- |
| 1 | A feature that needs a decision of the project owner stays off until the configuration turns it on. | A gateway with an empty configuration then accepts no session and no message. |
| 2 | A secret stays out of URLs, logs, audit events, metrics and answers. | These places outlive the request, and other systems copy them. |
| 3 | The content of a message stays out of push payloads and logs. | A provider and a log are outside the control of the product. |
| 4 | Every limit has a number, a unit and a configured default. | An operator can then change a limit without a new build. |
| 5 | Every call to another system has a defined result and a defined retry. | A network call can fail in the middle, and the gateway needs to know what to do next. |
| 6 | A failed check closes the session or rejects the request. | A client that fails a check must not continue with a partial trust. |
| 7 | The gateway rejects an unknown path, method, frame type and platform. | An unknown input is not a supported input. |

## State of this directory

The specifications are a draft for review.
The writer did not run the verification procedures, because the product does not exist yet.
The project owner answered the questions of the first draft, and every row of `decisions.md` has the status `Decided`.
The project owner has not yet reviewed the other rows.
The procedures of Web app that name an iPhone need a person with an iPhone.

## Rules

- A requirement keeps its identifier for the life of the product.
- A new requirement takes the next free number of its specification.
- A change of a decision in `decisions.md` changes the requirements that its row names.
