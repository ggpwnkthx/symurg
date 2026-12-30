# End-to-end encryption

Domain: encryption
Identifier: ENC

## 1. Purpose

This specification tells how the devices of an account encrypt the content of a message so that only the recipient devices can read it.
It gives the device public keys, the key directory, the envelope, the history copies and the handover of a wrapped key.
The gateway stores and sends the envelope without reading it.

## 2. Scope

This specification includes:

- the device public key in a device registration and the change of a key
- the key directory of an account
- the envelope, its fields and the checks of the gateway
- the history copies of a topic and the handover of a wrapped key

This specification does not include:

- the queue, the delivery and the receipts of messages. Messaging has them: MSG-1 to MSG-44.
- the registration of a device and the push payload. Push notifications has them: PSH-1 to PSH-27.
- the rules for logs and secrets. Security controls has them: SEC-1 to SEC-23.
- the steps of HPKE on a device. No specification includes them.
- the verification of a key between two persons. No specification includes it.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| connection token | A connection token is the short-lived credential that a client presents to open a session. |
| content key | A content key is the symmetric key that encrypts the content of one message. |
| device | A device is a client installation that is registered to an account. |
| device public key | A device public key is the X25519 key that a device registers so that senders can wrap content keys for it. |
| envelope | An envelope is the encrypted content of a message together with the content key wrapped for each recipient device. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| history copy | A history copy is the copy of a message that the gateway keeps for devices that register later. |
| message | A message is the unit of content that a sender sends to an account on a topic. |
| sender | The sender of a message is the account of the client or the publish credential that sent it. |
| topic | A topic is the name that separates the messages of an account into streams. |
| topic settings | Topic settings are the lifetime and the history flag that an operator sets for one account and topic. |
| wrapped key | A wrapped key is a content key encrypted for one device public key with HPKE. |

## 4. Concepts

### 4.1 Device public keys

Each device generates an X25519 key pair when it registers.
The private key stays on the device, and the device sends the public key with its registration.
The gateway stores the public key and gives the public keys of an account to every client with a valid connection token.
A sender needs them, because it wraps the content key for each device of the recipient account.
Two persons can compare a safety number of the keys outside the product.
The gateway cannot prove that a public key belongs to a person.
Thus a false key from the gateway is a risk that the product does not remove.

### 4.2 The envelope

The sender generates a random content key for each message.
It encrypts the content with AES-256-GCM and the content key.
It wraps the content key for each device of the recipient account with HPKE and the device public key.
The envelope holds the ciphertext, the wrapped keys and the fields `v`, `alg`, `from`, `to` and `topic`.
The figure below gives the layout of an envelope.

```text
{
  "v": 1,
  "alg": "hpke-x25519-hkdf-sha256-aes256gcm",
  "from": "<account of the sender>",
  "to": "<account of the recipient>",
  "topic": "<topic>",
  "ciphertext": "<base64url of the nonce and the encrypted content>",
  "recipients": [
    { "device_id": "<device>", "enc": "<base64url of 32 bytes>", "wrapped_key": "<base64url of 48 bytes>" }
  ]
}
```

The sender binds the ciphertext and each wrapped key to the fields `from`, `to` and `topic`.
Thus a change of one of these fields makes the decryption fail.

### 4.3 The checks of the gateway

The gateway checks the fields, the sizes and the recipient list of an envelope.
It cannot check the ciphertext, because it has no key.
The recipient list is exactly the devices of the recipient account at the time of the publish.
If a device registers between the read of the key directory and the publish, the gateway rejects the message.
The sender then reads the key directory again and sends the message again.

### 4.4 Opacity of the gateway

The gateway stores the envelope and sends it to the sessions without a change.
It holds no key that decrypts the content of a message.
Thus a copy of the data directory, a log or a memory dump of the gateway gives no plaintext.
The display text of a message is outside the envelope, and a provider and a lock screen show it.

### 4.5 History copies and key handover

A topic with history keeps a copy of each message until the message expires.
A device that registers later reads the history copies of its account.
It cannot decrypt them, because the sender did not know its public key.
A device of the same account that holds the content key wraps it for the public key of the new device.
It sends the wrapped key to the gateway, and the gateway adds it to the history copy.
Then the new device reads the copy again and decrypts it.

## 5. Requirements

### Device public keys

- **ENC-1** The gateway must reject a device registration without a device public key of 32 bytes with status 400.
- **ENC-2** If a device registers a different public key, the gateway must replace the key and write the audit event `device_key_changed`.
- **ENC-3** The gateway must answer the path `/v1/accounts/{account}/keys` with the device identifiers and public keys of the account.
- **ENC-4** The gateway must answer the path `/v1/accounts/{account}/keys` without a valid connection token with status 401.
- **ENC-5** The key directory must not contain a device token, a platform or a web push subscription.
- **ENC-6** The gateway must answer the key directory of an account without devices with an empty list.

### The envelope

- **ENC-7** The gateway must reject a message whose envelope is larger than 48 KiB.
- **ENC-8** The gateway must reject an envelope whose `v`, `alg`, `from`, `to` or `topic` field is missing or not valid.
- **ENC-9** The gateway must reject an envelope whose `from` field is not the sender of the message.
- **ENC-10** The gateway must reject an envelope whose recipient list is not exactly the devices of the recipient account.
- **ENC-11** The gateway must reject an envelope whose `enc` value is not 32 bytes or whose `wrapped_key` is not 48 bytes.
- **ENC-12** The gateway must reject an envelope whose `ciphertext` is not valid base64url or is shorter than 17 bytes.

### Opacity of the gateway

- **ENC-13** The gateway must store the envelope of a message without any change to its bytes.
- **ENC-14** The gateway must send the envelope of a message to a session without any change to its bytes.
- **ENC-15** The gateway must not hold a key that can decrypt the content of a message.

### History copies and key handover

- **ENC-16** The gateway must keep a history copy of each message of a topic that has history on.
- **ENC-17** The gateway must remove the history copy of a message when the message expires.
- **ENC-18** The gateway must answer the path `/v1/history` with the history copies of the account of the token.
- **ENC-19** The gateway must answer the path `/v1/history` without a valid connection token with status 401.
- **ENC-20** The gateway must return the history copies in sequence order, at most 100 in one answer.
- **ENC-21** The gateway must accept a wrapped key for a history copy at the path `/v1/history/{message_id}/keys` with the method `POST`.
- **ENC-22** The gateway must reject a wrapped key for a history copy of another account with status 403.
- **ENC-23** The gateway must reject a wrapped key for a device of another account with status 403.
- **ENC-24** The gateway must keep at most one wrapped key for each device in a history copy.
- **ENC-25** The gateway must answer a wrapped key for a message that it no longer keeps with status 404.

## 6. Verification

| Requirement | Procedure |
| --- | --- |
| ENC-1 | Register a device without a `public_key`. Register a device with a `public_key` of 31 bytes. Make sure that the gateway answers each registration with status 400. |
| ENC-2 | Register device `d1` with the public key `k1`. Register device `d1` with the public key `k2`. Read the key directory and the audit events. Make sure that the directory has `k2` for `d1` and the audit events contain `device_key_changed`. |
| ENC-3 | Register devices `d1` and `d2` for account `a1`. Read `/v1/accounts/a1/keys`. Make sure that the answer has the two device identifiers and their public keys. |
| ENC-4 | Read `/v1/accounts/a1/keys` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| ENC-5 | Register device `d1` for account `a1` with a device token. Read `/v1/accounts/a1/keys`. Make sure that the answer does not contain the device token or the platform. |
| ENC-6 | Read `/v1/accounts/a3/keys` for an account without devices. Make sure that the answer has status 200 and the list `[]`. |
| ENC-7 | Send a publish request with an envelope of 49153 bytes. Make sure that the gateway answers with status 413. |
| ENC-8 | Send a publish request with an envelope without the `alg` field. Make sure that the gateway answers with status 400. |
| ENC-9 | Send a publish request with a token for account `a1` and an envelope whose `from` is `a2`. Make sure that the gateway answers with status 400. |
| ENC-10 | Register devices `d1` and `d2` for account `a1`. Send a publish request with an envelope that has a recipient for `d1` only. Make sure that the gateway answers with status 400. |
| ENC-11 | Send a publish request with an envelope whose `enc` value is 31 bytes. Make sure that the gateway answers with status 400. |
| ENC-12 | Send a publish request with an envelope whose `ciphertext` is `***`. Make sure that the gateway answers with status 400. |
| ENC-13 | Publish a message. Read the stored envelope in the data directory. Make sure that the stored bytes equal the envelope of the publish request. |
| ENC-14 | Publish a message to account `a1`. Open a session for device `d1`. Make sure that the `message` frame has an `envelope` value that equals the envelope of the publish request. |
| ENC-15 | Encrypt a message with a content key that the gateway does not have and publish it. Try to decrypt the stored envelope with each key of the gateway configuration. Make sure that no key gives the plaintext and the data directory does not contain the plaintext marker. |
| ENC-16 | Set history on for topic `alerts` of account `a1`. Publish a message on topic `alerts`. Read `/v1/history?topic=alerts`. Make sure that the answer has one history copy. |
| ENC-17 | Set history on for topic `alerts` of account `a1`. Publish a message with a time to live of 1 second on topic `alerts`. Advance the clock by 2 seconds. Read `/v1/history?topic=alerts`. Make sure that the answer has no history copy. |
| ENC-18 | Publish a message to account `a1` on a topic with history. Read `/v1/history` with a token for account `a2`. Make sure that the answer has no history copy of account `a1`. |
| ENC-19 | Read `/v1/history` without an `Authorization` header. Make sure that the gateway answers with status 401. |
| ENC-20 | Publish 150 messages on a topic with history. Read `/v1/history?topic=alerts`. Make sure that the answer has 100 history copies in the order of the sequence numbers. |
| ENC-21 | Publish a message on a topic with history. Send a `POST` request to `/v1/history/m1/keys` with a wrapped key for device `d3`. Read `/v1/history?topic=alerts`. Make sure that the history copy has a recipient entry for `d3`. |
| ENC-22 | Publish a message to account `a1` on a topic with history. Send a `POST` request to `/v1/history/m1/keys` with a token for account `a2`. Make sure that the gateway answers with status 403. |
| ENC-23 | Publish a message to account `a1` on a topic with history. Send a `POST` request to `/v1/history/m1/keys` for device `d9` of account `a2`. Make sure that the gateway answers with status 403. |
| ENC-24 | Add a wrapped key for device `d3` to a history copy. Add a wrapped key for device `d3` again. Make sure that the second request gets status 409 and the history copy has one entry for `d3`. |
| ENC-25 | Send a `POST` request to `/v1/history/00000000-0000-0000-0000-000000000000/keys`. Make sure that the gateway answers with status 404. |
