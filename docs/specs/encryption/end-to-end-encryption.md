# End-to-end encryption

Domain: encryption
Identifier: ENC

## 1. Purpose

This specification tells how the members of a group encrypt the content of a message so that only the members can read it.
It gives the key packages, the credentials, the kinds of groups, the commits and the application messages.
The gateway orders the events of a group and checks the membership, and it holds no key of a group.

## 2. Scope

This specification includes:

- the key packages and the credentials of the members
- the kinds of groups and the members that each kind permits
- the commits, the welcomes and the checks of the gateway
- the application messages and the order of the group events
- the lifetime of a message and the epochs of a group

This specification does not include:

- the registration of a device and the push token. Push notifications has it: PSH-1 to PSH-9.
- the publish request, the queue and the receipts. Messaging has them: MSG-1 to MSG-63.
- the handshake and the frames of a session. Connection has them: CON-1 to CON-54.
- the rules for logs and secrets. Security controls has them: SEC-1 to SEC-36.
- the steps of MLS on a device. No specification includes them.
- the export of the keys of old epochs between members. No specification includes it.
- the verification of the members of a group between two persons. No specification includes it.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| application message | An application message is the encrypted message that a member sends in a group. |
| audit event | An audit event is a record of a security relevant action that holds no secret. |
| channel | A channel is the kind of group that carries a message: `device`, `service` or `conversation`. |
| client device | A client device is a device that holds a signature key and can be a member of a group. |
| commit | A commit is the message that changes the members or the keys of a group. |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. |
| conversation group | A conversation group is the group of the client devices of two accounts. |
| credential | A credential is the connection token that a leaf carries to prove the identity of its member. |
| device | A device is a client installation that is registered to an account. |
| device group | A device group is the group of the client devices of one account. |
| epoch | An epoch is the version of the keys of a group between two commits. |
| event number | An event number is the number that orders the group events of one group. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| group | A group is the set of members that share one set of encryption keys. |
| group context | A group context is the public state of a group at one epoch. |
| group event | A group event is a commit, a welcome or an application message that the gateway sends in order. |
| key package | A key package is the signed public key material that a member publishes so that a group can add it. |
| leaf | A leaf is the entry of one member in the ratchet tree of a group. |
| member | A member is a client device or a service that belongs to a group. |
| message | A message is the unit of content that a sender sends to a recipient on a topic. |
| publish policy | The publish policy is the configured rules that tell which service may publish to which account and topic. |
| publisher | A publisher is anything that sends a notification on a channel that it has permission to publish to. |
| ratchet tree | A ratchet tree is the public key structure that holds the keys of the members of a group. |
| rate limit | A rate limit is the maximum number of operations in a time window. |
| sender | The sender of a message is the member that sent it. |
| sequence number | A sequence number is the number that orders the messages of one group and topic. |
| service | A service is a server-side sender that publishes notifications to accounts under the publish policy. |
| service group | A service group is the group of the client devices of one account and one service. |
| signature key | A signature key is the Ed25519 key pair that a member uses to sign its key packages, its commits, its messages and its proofs of possession. |
| topic | A topic is the name that separates the messages of a group into streams. |
| topic settings | Topic settings are the lifetime that an operator sets for one account and topic. |
| welcome | A welcome is the message that gives a new member the state of a group. |

## 4. Concepts

### 4.1 Members and groups

A member is a client device or a service that belongs to a group.
A group is a set of members that share one set of encryption keys.
The keys of a group change with each commit, and each version of the keys is an epoch.
The gateway is the delivery service of the group.
It keeps the members and the epoch of the group, it orders the commits and it sends the events of the group.
The gateway holds no private key of a group.
Thus a copy of the data directory, a log or a memory dump of the gateway gives no plaintext.
A client device belongs to the device group of its account and to the service group of each service that its account permits.
It also belongs to the conversation group of each account that it messages.
A notifier belongs to no group.

### 4.2 The kinds of groups

Table 1 gives the kinds of groups and the members that each kind permits.

Table 1: The kinds of groups and their members

| Kind | Members | Purpose |
| --- | --- | --- |
| `device` | The client devices of one account. | It carries the messages between the devices of the account. |
| `service` | The client devices of one account and one service. | It carries the notifications of the service and the answers of the devices. |
| `conversation` | The client devices of two accounts. | It carries the messages between the two accounts. |

The device group names one account.
The service group names one account and one service.
The conversation group names two accounts.
The gateway keeps one group for each device account, for each account and service, and for each pair of accounts.
The member that creates a group is its only member at epoch 0.
The other members join the group with a commit.

### 4.3 Key packages and credentials

A client device publishes key packages so that a group can add it.
A service publishes key packages in the same way.
A key package holds the protocol version, the cipher suite, an init key and the leaf of the member.
The leaf holds the encryption key, the signature key and the credential of the member.
The credential is the connection token that the member presented with the key package.
The token carries the `cnf.jkt` claim of the signature key of the leaf.
Thus the token issuer binds the identity of the member to the signature key.
The other members verify the credential with the public keys of the issuer.
The gateway verifies a key package when it accepts it, and it gives each key package to one member only.
A key package is used one time, because a second use lets an attacker replay a welcome.
Table 2 gives the states of a key package.

Table 2: The states of a key package

| State | Definition |
| --- | --- |
| `available` | The key package waits in the pool of its member. |
| `taken` | A member has the key package and can add it to a group. |
| `used` | A commit has added the key package to a group, and the gateway removed it from the pool. |

### 4.4 Commits

A commit is the message that changes the members or the keys of a group.
A commit carries its proposals, its signature and its confirmation tag.
The proposals are add, remove and update.
An add proposal holds a key package, a remove proposal names a leaf, and an update proposal holds a new leaf for the committer.
The group context is the public state of the group at one epoch, and the ratchet tree is the public key structure of the group.
The gateway reads the epoch, the sender and the proposals of a commit, and it checks each proposal against its rules.
The first valid commit of an epoch wins, and a later commit for the same epoch is rejected.
When the gateway accepts a commit, the epoch of the group increases by one.
A commit that adds a member comes with a welcome message for each new member.
The gateway cannot verify the signature of a commit, because it does not hold the ratchet tree.
The session of the committer proves the identity of the committer, and the members verify the signature.

The gateway answers a commit for a known group with a `commit_result` frame.
The frame carries the new epoch for an accepted commit and the code of the failed check for a rejected commit.
The gateway answers a commit for an unknown group, or a malformed `commit` frame, with an `error` frame.
A malformed `commit` frame is not a JSON object with the keys `commit` and `welcomes`.
A `commit` frame whose `commit` is not a public MLS commit message is also malformed.
The gateway answers a malformed `commit` frame with an `error` frame with the code `bad_request`.

### 4.5 The application messages

An application message is the encrypted message that a member sends in a group.
The member encrypts it with the keys of the current epoch, and the other members decrypt it with the same keys.
The gateway checks the wire format, the group, the epoch and the size of an application message.
It cannot read the content, because it holds no key of the group.
The gateway stores an application message and sends it without a change to its bytes.

The gateway measures the size of an application message on its base64url text in the frame.
Thus the largest application message is 36 KiB of bytes, because base64url text has four characters for three bytes.

### 4.6 The order of the group events

A group event is a commit, a welcome or an application message.
The gateway gives each event of a group a number in the order of acceptance.
The gateway sends the events of a group to each member in the order of the numbers.
A commit or a welcome is a barrier.
The gateway sends a barrier to a member only when the member has confirmed every earlier event of the group.
Thus a member processes the events of an epoch before it processes the commit that ends the epoch.
The member can then delete the keys of the old epoch.

### 4.7 The pending changes of a group

The members of a group do not always equal the client devices that the group permits.
A client device that registers key packages is a pending member of each group that permits it.
A device that is removed, or that has no session for 30 days, is a pending removal.
The gateway sends a `group_sync` frame to the members with the pending members and the pending removals.
The frame has the keys `group_id`, `epoch`, `additions` and `removals`.
An addition is an object with the keys `account` and `device_id`, and a removal is the number of a leaf.
A member adds a pending member with a commit, and it removes a pending removal with a commit.
After a commit that adds a member, the gateway names the new member in a `group_sync` frame.
A client that keeps its own messages can then send the new member the keys of earlier epochs.

### 4.8 The lifetime of a message

The gateway keeps a message only until its last pending event is gone.
It removes the record of the message at that moment, after a receipt or after the expiry time.
The gateway keeps no history, so a member that was not in the group at the epoch of a message cannot receive it later.
A client that keeps its own messages decides on its own how it shares them with a new device.
The epochs of a group stay in the record of the group, because the members need them to order the events.

### 4.9 A broken group

A member can find that a commit that the gateway accepted is not valid.
The member sends a `commit_invalid` frame, and the gateway marks the group as broken.
The gateway accepts no commit and no application message for a broken group.
A member creates a new group of the same kind and accounts in its place.

### 4.10 What the gateway cannot do

The gateway cannot read the content of a message, because it holds no key of a group.
It cannot forge a message of a member, because each message carries the signature of its sender.
It cannot add a member with a valid credential, because the token issuer signs the credential.
It can delay, drop or block the events of a group.

## 5. Requirements

### Key packages and credentials

- **ENC-26** The gateway must accept the key packages of a service only at the path `/v1/services/{service}/key-packages` with the method `POST`.
- **ENC-27** The gateway must reject a key package whose signature is not valid.
- **ENC-28** The gateway must reject a key package whose protocol version or cipher suite is not the configured one.
- **ENC-29** The gateway must reject a key package whose lifetime ends more than 30 days after its start.
- **ENC-30** The gateway must reject a key package whose leaf credential is not the connection token of the request.
- **ENC-31** The gateway must reject a key package whose token has no `cnf.jkt` claim that matches the signature key of its leaf.
- **ENC-32** The gateway must reject a key package whose signature key is already registered to another member.
- **ENC-33** The gateway must reject a key package whose leaf encryption key equals its init key.
- **ENC-34** The gateway must reject a key package if the member already has 5 key packages in the state `available`.
- **ENC-35** The gateway must change a key package to the state `taken` when it gives it to a member.
- **ENC-36** The gateway must reject a commit that adds a key package that its committer has not taken.
- **ENC-37** The gateway must change a key package to the state `used` when a commit adds it to a group.
- **ENC-38** The gateway must answer with status 429 a member that requests key packages more than 60 times per minute.
- **ENC-39** The gateway must reject a key package whose lifetime has ended.
- **ENC-3** The gateway must answer the path `/v1/accounts/{account}/key-packages` with the available key packages of the client devices of the account.
- **ENC-4** The gateway must answer the path `/v1/accounts/{account}/key-packages` without a valid connection token with status 401.
- **ENC-5** The answer of the key package directory must not contain a device token, a platform or a web push subscription.
- **ENC-6** The gateway must answer the key package directory of an account without client devices with an empty list.
- **ENC-89** The gateway must answer the path `/v1/services/{service}/key-packages` with the available key packages of the service.
- **ENC-90** The gateway must answer the path `/v1/services/{service}/key-packages` without a valid connection token with status 401.

The number ENC-1 is out of use.

### The creation of a group

- **ENC-40** The gateway must create a group only from a `create_group` frame of a session.
- **ENC-41** The gateway must record the creator of a group as its only member at epoch 0.
- **ENC-42** The gateway must reject a group whose identifier is not 32 bytes or is already in use.
- **ENC-43** The gateway must reject a group whose kind is not `device`, `service` or `conversation`.
- **ENC-44** The gateway must reject a group of a kind whose accounts or service do not permit the creator.
- **ENC-45** The gateway must keep at most one unbroken group for each device account, account and service, and pair of accounts.
- **ENC-46** The gateway must answer with an `error` frame a member that sends more than 10 `create_group` frames per minute.
- **ENC-47** The gateway must store the current epoch and the members of each group.
- **ENC-48** The gateway must answer a `create_group` frame with a `group_created` frame that carries the group identifier and the epoch.

### Commits

- **ENC-49** The gateway must accept a commit only in a `commit` frame of a session.
- **ENC-50** The gateway must reject a commit whose epoch is not the current epoch of its group.
- **ENC-51** The gateway must reject a commit whose group identifier is not the identifier of a group.
- **ENC-52** The gateway must reject a commit whose sender is not the leaf of the member of the session.
- **ENC-53** The gateway must reject a commit that carries a proposal other than add, remove or update.
- **ENC-54** The gateway must reject a commit that adds a member that the kind of the group does not permit.
- **ENC-55** The gateway must reject a commit that removes a leaf that is not a member of the group.
- **ENC-56** The gateway must reject a commit whose update carries a credential that is not a valid token of its committer.
- **ENC-57** The gateway must reject a commit whose update carries a signature key that another leaf of the group has.
- **ENC-58** The gateway must reject a commit that adds a leaf with the signature key of another leaf of the group.
- **ENC-59** The gateway must reject a commit that adds a member without a welcome message for it.
- **ENC-60** The gateway must reject a commit that makes the group larger than 32 members.
- **ENC-61** The gateway must reject a commit from a member that sends more than 10 commits per minute to the group.
- **ENC-62** When the gateway accepts a commit, it must advance the epoch of the group by one.
- **ENC-63** For an accepted commit, the gateway must add a commit event for every member of its epoch except the committer.
- **ENC-64** When the gateway accepts a commit that adds a member, it must add a welcome event for that member.
- **ENC-65** When the gateway accepts a commit, it must answer with a `commit_result` frame that carries the new epoch.
- **ENC-2** If a commit replaces the signature key of a device, the gateway must write the audit event `device_key_changed`.

### The pending changes of a group

- **ENC-67** When a device is removed, the gateway must stop sending group events to the device immediately.
- **ENC-68** When a device is removed, the gateway must add the device to the removals of each of its groups.
- **ENC-69** If a client device has no session for 30 days, the gateway must add it to the removals of its groups.
- **ENC-70** The gateway must send a `group_sync` frame to each member of a group when the pending changes of the group change.
- **ENC-71** The `group_sync` frame must name the client devices that the group permits and does not have.
- **ENC-72** The `group_sync` frame must name the leaves of the members that the group must remove.
- **ENC-73** After a commit adds a member, the gateway must name the new member in a `group_sync` frame to the other members.

### The application messages

- **ENC-7** The gateway must reject an application message whose base64url text in the frame is larger than 48 KiB.
- **ENC-74** The gateway must reject an application message whose wire format is not a private message.
- **ENC-75** The gateway must reject an application message whose epoch is not the current epoch of its group.
- **ENC-76** The gateway must reject an application message from a session whose member is not a member of the group.
- **ENC-77** The gateway must not read the content of an application message.
- **ENC-13** The gateway must store an application message without any change to its bytes.
- **ENC-14** The gateway must send an application message to a session without any change to its bytes.
- **ENC-15** The gateway must not hold a key that can decrypt the content of a message.

The numbers ENC-8 to ENC-12 are out of use.
- **ENC-66** The gateway must remove the record of a message when no pending event of the message is left.

### The order of the group events

- **ENC-78** The gateway must give each group event a number that increases by one in the order of acceptance.
- **ENC-79** The gateway must send the events of a group to a member in the order of their numbers.
- **ENC-80** The gateway must not send a commit or a welcome to a member that has not confirmed every earlier event.
- **ENC-81** The gateway must not send an event to a member that has not confirmed the commit before it.
- **ENC-82** The gateway must keep a commit until every member of its epoch has sent a receipt or has been removed.

### A broken group

- **ENC-83** If a member sends a `commit_invalid` frame for a group, the gateway must mark the group as broken.
- **ENC-84** The gateway must not accept a commit or an application message for a broken group.
- **ENC-85** The gateway must accept a new group of the same kind and accounts in place of a broken group.

The numbers ENC-16 to ENC-25 and ENC-86 to ENC-88 are out of use.

Refer to MSG-45 to MSG-54 of Messaging for the group of a message and the permissions of a sender.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| ENC-26 | Send a `PUT` request to `/v1/services/p1/key-packages` with a valid token of `p1`. Send a `POST` request to `/v1/key-packages` with a valid token of `p1`. Make sure that the first request gets status 405 and the second request gets status 404. |
| ENC-27 | Register a key package whose signature does not match its leaf. Make sure that the gateway answers with status 400. |
| ENC-28 | Register a key package with the cipher suite 2 for a gateway with the cipher suite 1. Make sure that the gateway answers with status 400. |
| ENC-29 | Register a key package whose lifetime ends 31 days after its start. Make sure that the gateway answers with status 400. |
| ENC-30 | Register a key package whose leaf credential is another token of the same account. Make sure that the gateway answers with status 400. |
| ENC-31 | Register a key package whose leaf signature key is not the key of the `cnf.jkt` claim. Make sure that the gateway answers with status 400. |
| ENC-32 | Register a key package for device `d2` with the signature key of device `d1`. Make sure that the gateway answers with status 409. |
| ENC-33 | Register a key package whose leaf encryption key equals its init key. Make sure that the gateway answers with status 400. |
| ENC-34 | Register 5 key packages for device `d1`. Register a sixth key package for `d1`. Make sure that the gateway answers with status 409. |
| ENC-35 | Register a key package for device `d1`. Read `/v1/accounts/a1/key-packages` with a token of `a2`. Read the path again. Make sure that the first answer has the key package and the second answer is the list `[]`. |
| ENC-36 | Create the device group of account `a1` from the session of `d1`. Send a commit from `d1` that adds the key package of `d2`, which `d1` has not taken. Make sure that the `commit_result` frame has the code `conflict`. |
| ENC-37 | Take the key package of `d2` from the session of `d1`. Send a commit that adds it. Read `/v1/accounts/a1/key-packages`. Make sure that the answer is the list `[]`. |
| ENC-38 | Request key packages 61 times in one minute with one token. Make sure that the 61st request gets status 429. |
| ENC-39 | Register a key package whose lifetime ended 1 hour ago. Make sure that the gateway answers with status 400. |
| ENC-3 | Register client devices `d1` and `d2` for account `a1` with one key package each. Send a `GET` request to `/v1/accounts/a1/key-packages` with a token of `a2`. Make sure that the answer has two key packages. |
| ENC-4 | Send a `GET` request to `/v1/accounts/a1/key-packages` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| ENC-5 | Register device `d1` for account `a1` with a device token and a key package. Read `/v1/accounts/a1/key-packages`. Make sure that the answer does not contain the device token or the platform. |
| ENC-6 | Read `/v1/accounts/a3/key-packages` for an account without devices. Make sure that the answer has status 200 and the list `[]`. |
| ENC-89 | Register a key package for service `p1`. Read `/v1/services/p1/key-packages` with a token of `d1`. Make sure that the answer has the key package. |
| ENC-90 | Read `/v1/services/p1/key-packages` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| ENC-40 | Send a `POST` request to `/v1/groups` with a valid token. Make sure that the gateway answers with status 404. |
| ENC-41 | Send a `create_group` frame from the session of device `d1`. Read the members of the group. Make sure that the group has epoch 0 and the member `d1` at leaf 0. |
| ENC-42 | Send a `create_group` frame with an identifier of 16 bytes. Send a `create_group` frame with the identifier of an existing group. Make sure that the first answer has the code `bad_request` and the second answer has the code `conflict`. |
| ENC-43 | Send a `create_group` frame with the kind `room`. Make sure that the gateway answers with an `error` frame with the code `bad_request`. |
| ENC-44 | Send a `create_group` frame for the device group of account `a2` from the session of device `d1` of account `a1`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| ENC-45 | Create the device group of account `a1` from the session of `d1`. Send a second `create_group` frame for the device group of `a1`. Make sure that the gateway answers with an `error` frame with the code `conflict`. |
| ENC-46 | Send 11 `create_group` frames in one minute from one session. Make sure that the 11th frame gets an `error` frame with the code `rate_limited`. |
| ENC-47 | Create a group and add a member with a commit. Restart the gateway. Make sure that the group has epoch 1 and two members. |
| ENC-48 | Send a `create_group` frame with an identifier of 32 bytes. Make sure that the gateway answers with a `group_created` frame that carries the identifier and epoch 0. |
| ENC-49 | Send a `POST` request to `/v1/groups/g1/commits` with a valid token. Make sure that the gateway answers with status 404. |
| ENC-50 | Send a commit for the current epoch of a group. Send a second commit for the same epoch. Make sure that the second `commit_result` frame has the code `conflict`. |
| ENC-51 | Send a commit whose group identifier is 32 random bytes. Make sure that the gateway answers with an `error` frame with the code `not_found`. |
| ENC-52 | Send a commit whose sender is leaf 1 from the session of the member at leaf 0. Make sure that the `commit_result` frame has the code `forbidden`. |
| ENC-53 | Send a commit with a pre-shared key proposal. Make sure that the `commit_result` frame has the code `bad_request`. |
| ENC-54 | Send a commit in the device group of `a1` that adds device `d3` of account `a2`. Make sure that the `commit_result` frame has the code `forbidden`. |
| ENC-55 | Send a commit that removes leaf 7 of a group with two members. Make sure that the `commit_result` frame has the code `bad_request`. |
| ENC-56 | Send a commit whose update carries a credential that is a token of another account. Make sure that the `commit_result` frame has the code `forbidden`. |
| ENC-57 | Send a commit whose update carries the signature key of another leaf. Make sure that the `commit_result` frame has the code `conflict`. |
| ENC-58 | Send a commit that adds a key package whose signature key is the key of a member of the group. Make sure that the `commit_result` frame has the code `conflict`. |
| ENC-59 | Send a commit that adds device `d2` without a welcome. Make sure that the `commit_result` frame has the code `bad_request`. |
| ENC-60 | Add members to a group until it has 32 members. Send a commit that adds one more member. Make sure that the `commit_result` frame has the code `conflict`. |
| ENC-61 | Send 11 commits in one minute to one group from one member. Make sure that the 11th `commit_result` frame has the code `rate_limited`. |
| ENC-62 | Send a valid commit for epoch 0. Make sure that the `commit_result` frame carries epoch 1. |
| ENC-63 | Create the device group of `a1` from the session of `d1`. Add `d2` and then `d3` with commits from `d1`. Make sure that the session of `d2` receives the commit that adds `d3` and the session of `d1` receives no commit event. |
| ENC-64 | Create the device group of `a1` from the session of `d1`. Add `d2` with a commit from `d1`. Make sure that the session of `d2` receives a welcome event with the event number 1. |
| ENC-65 | Send a valid commit for epoch 0. Make sure that the `commit_result` frame has `accepted` true and the epoch 1. |
| ENC-2 | Create the device group of `a1` from the session of `d1`. Send a commit from `d1` whose update carries a new signature key and a new token. Read the audit events. Make sure that the audit events contain `device_key_changed`. |
| ENC-67 | Add device `d2` to the device group of `a1` and open a session for `d2`. Remove device `d2`. Publish a message in the group. Make sure that the session of `d2` is closed and receives no event. |
| ENC-68 | Add device `d2` to the device group of `a1`. Remove device `d2`. Make sure that the `group_sync` frame of the group names the leaf of `d2` in its removals. |
| ENC-69 | Add device `d2` to the device group of `a1`. Advance the clock by 30 days without a session of `d2`. Make sure that the `group_sync` frame of the group names the leaf of `d2` in its removals. |
| ENC-70 | Register client device `d2` for account `a1` with a key package. Keep the session of `d1` open in the device group of `a1`. Make sure that the session of `d1` receives a `group_sync` frame after the registration. |
| ENC-71 | Register client device `d2` for account `a1` with a key package. Read the `group_sync` frame of the device group of `a1`. Make sure that the frame names `d2` in its additions and carries no key package. |
| ENC-72 | Add device `d2` to the device group of `a1`. Remove device `d2`. Read the `group_sync` frame of the group. Make sure that the frame names the leaf of `d2` in its removals. |
| ENC-73 | Create the device group of `a1` from the session of `d1`. Add `d2` with a commit from `d1`. Make sure that the session of `d1` receives a `group_sync` frame that names `d2` in its additions. |
| ENC-7 | Send a publish request whose `message` value has 49153 base64url characters. Make sure that the gateway answers with status 413. Send a `publish` frame whose `message` value has 49153 base64url characters. Make sure that the gateway answers with an `error` frame and keeps the session open. |
| ENC-74 | Send a publish frame whose message is a public message. Make sure that the gateway answers with an `error` frame with the code `bad_request`. |
| ENC-75 | Send a publish frame with an application message of epoch 0 in a group at epoch 1. Make sure that the gateway answers with an `error` frame with the code `conflict`. |
| ENC-76 | Send a publish frame for the device group of `a1` from the session of device `d2` of account `a2`. Make sure that the gateway answers with an `error` frame with the code `forbidden`. |
| ENC-77 | Encrypt a message with the test client and publish it. Search the log and the data directory for `plaintext-marker-1`. Make sure that the marker is in no line of the log and in no file. |
| ENC-13 | Publish a message. Read the stored application message in the data directory. Make sure that the stored bytes equal the application message of the publish request. |
| ENC-14 | Publish a message in the device group of account `a1`. Open a session for device `d1`. Make sure that the `event` frame has a `message` value that equals the application message of the publish request. |
| ENC-15 | Encrypt a message with the test client and publish it. Try to decrypt the application message with the data key of the configuration. Make sure that the decryption fails. |
| ENC-66 | Publish a message in the device group of `a1`. Let the device send a receipt. Read the data directory. Make sure that the record of the message and its pending event are gone. |
| ENC-78 | Send two application messages and one commit in a group. Make sure that the event numbers of the three group events are 1, 2 and 3 in the order of acceptance. |
| ENC-79 | Queue three events for device `d2`, which has no session. Open a session for `d2`. Make sure that the three `event` frames arrive in the order of their numbers. |
| ENC-80 | Queue an application message and a commit for device `d2`, which has no session. Open a session for `d2` and send no receipt for the message. Make sure that the session of `d2` receives the message and not the commit. |
| ENC-81 | Queue an application message and a commit for device `d2`, which has no session. Open a session for `d2`, send a receipt for the message and no receipt for the commit. Make sure that the session of `d2` receives the commit and no later event of the group. |
| ENC-82 | Create a group with `d1` and add `d2` with a commit from `d1`. Send a commit from `d2` with an update proposal and send no receipt for it. Make sure that the queue of `d1` holds the commit event. Remove `d1` from the group with a commit from `d2`. Make sure that the queue of `d1` holds no commit event. |
| ENC-83 | Send a `commit_invalid` frame for a group. Send a commit for the group. Make sure that the `commit_result` frame has the code `conflict`. |
| ENC-84 | Send a `commit_invalid` frame for a group. Publish a message in the group. Make sure that the gateway answers with an `error` frame with the code `conflict`. |
| ENC-85 | Mark a group as broken. Send a `create_group` frame for the same kind and accounts. Make sure that the gateway answers with a `group_created` frame. |
