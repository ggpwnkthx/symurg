# Verified facts: `web-push` and iOS Web Push

Verified 2026-12-30 with Node v24.24.0 and Bun 1.4.5 (`/opt/mindhead/tools/bin/{node,bun}`). No Apple device was available, so nothing in Part B was observed on hardware.

Evidence keys: `[src file:line]` is the installed `web-push@4.0.0` source under `/tmp/webpush-check/node_modules/web-push`; `[smoke]` is a local HTTPS test server in `/tmp/webpush-check` (scratch, ephemeral) with the observed output quoted; `[BCD path]` is `https://raw.githubusercontent.com/mdn/browser-compat-data/main/<path>`; a WebKit `Source/...` path is `https://raw.githubusercontent.com/WebKit/WebKit/main/<path>`; anything else is a URL fetched with `curl`.

## Part A — the npm package `web-push`

### A1. Registry, module format, types

| Fact | Value | Evidence |
| --- | --- | --- |
| Latest version | 4.0.0 (published 2026-11-06) | `curl -s https://registry.npmjs.org/web-push \| python3 -c "import json,sys; d=json.load(sys.stdin); print(d['dist-tags'], d['time'][d['dist-tags']['latest']])"` → `{'latest': '4.0.0'} 2026-11-06T11:44:33.493Z` |
| License | MPL-2.0 | `curl -s https://registry.npmjs.org/web-push/latest` → `4.0.0 MPL-2.0 {'node': '>= 16'} types= None module src/index.js` |
| Node engine | `>= 16` | same command as the row above |
| Dependencies | `jws ^4.0.1`, `asn1.js ^5.3.0`, `http_ece 1.2.1`, `https-proxy-agent ^9.1.0` | same command as the row above |
| Own TypeScript types | none: no `types`/`typings` field, no `.d.ts` in the tarball | `ls node_modules/web-push` → `LICENSE README.md eslint.config.mjs package.json src` |
| Types package | `@types/web-push` 3.6.4 (MIT, published 2024-10-22, depends on `@types/node`), written for 3.6.x | `curl -s https://registry.npmjs.org/@types%2fweb-push/latest` → `3.6.4 MIT {'@types/node': '*'}`; `…/@types%2fweb-push` → `3.6.4 2024-10-22T08:10:28.809Z` |
| Module format | ESM only (`"type": "module"`), named exports only, **no default export** | `bun -e 'import("web-push").then(m=>console.log(Object.keys(m).sort().join(",")))'` → `WebPushError,encrypt,generateRequestDetails,generateVAPIDKeys,getVapidHeaders,sendNotification,setGCMAPIKey,setVapidDetails,supportedContentEncodings` |

- `import webpush from 'web-push'` fails at runtime: Bun → `SyntaxError: Missing 'default' export in module '.../web-push/src/index.js'`; Node → `SyntaxError: The requested module 'web-push' does not provide an export named 'default'` `[smoke]`. The README shipped in the package (`node_modules/web-push/README.md`) still shows `const webpush = require('web-push')`.
- `tsc` does **not** catch that import. With `moduleResolution: "bundler"` (the setting in `docs/build/m1-gateway/sprint-01.md`) TypeScript implies `allowSyntheticDefaultImports: true` (`tsc --showConfig`), so `import webpush from 'web-push'` type-checks and only fails when run `[smoke: tsc 5.9.3, exit 0]`. Use `import * as webpush from 'web-push'` or named imports.
- `@types/web-push` 3.6.4 disagrees with 4.0.0 in three places: it declares `export const supportedUrgency` (not exported at runtime, see A2); it types `EncryptionResult.localPublicKey` as `string` (runtime returns a `Buffer`, `[smoke]`); it types `PushSubscription.keys` as required (runtime needs it only with a payload, `[src web-push-lib.js:93-101]`). It also has a typo, `AES_128_GCM: "aws128gcm"` (`node_modules/@types/web-push/index.d.ts`).

### A2. API as installed (4.0.0)

| Export | Shape | Evidence |
| --- | --- | --- |
| `generateVAPIDKeys()` | `{ publicKey, privateKey }`, base64url without padding | `[src vapid-helper.js:38-64]` |
| `setVapidDetails(subject, publicKey, privateKey)` | module-global state; `setVapidDetails(null)` clears it | `[src web-push-lib.js:47-64]`, `[smoke]` |
| `sendNotification(subscription, payload?, options?)` | `Promise<{ statusCode: number, body: string, headers }>`; rejects with `WebPushError` (HTTP) or a plain `Error` | `[src web-push-lib.js:333-405]` |
| `generateRequestDetails(subscription, payload?, options?)` | `{ method: 'POST', headers, body, endpoint, proxy?, agent?, timeout? }`, no network | `[src web-push-lib.js:80-317]` |
| `getVapidHeaders(audience, subject, publicKey, privateKey, contentEncoding, expiration?)` | `{ Authorization }` (+ `Crypto-Key` for `aesgcm`) | `[src vapid-helper.js:190-253]` |
| `encrypt(userPublicKey, userAuth, payload, contentEncoding)` | `{ localPublicKey: Buffer, salt: string, cipherText: Buffer }` | `[src encryption-helper.js]`, `[smoke]` |
| `WebPushError` | `class extends Error`; own properties `name, statusCode, headers, body, endpoint`; prototype has only `constructor` | `[src web-push-error.js:1-11]`, `[smoke]` |
| `supportedContentEncodings` | `{ AES_GCM: 'aesgcm', AES_128_GCM: 'aes128gcm' }` | `[src web-push-constants.js]` |

- `WebPushLib` is **not** exported, so there is no per-instance configuration; `setVapidDetails` writes module-level state shared by every caller `[src index.js]`. Per-call `options.vapidDetails` overrides it and avoids the global `[src web-push-lib.js:155-156]`, `[smoke]`.
- Subscription shape: `{ endpoint: string, keys: { p256dh: string, auth: string } }` with base64url values. `keys` is required only when a payload is passed; `expirationTime` is ignored `[src web-push-lib.js:92-101]`. The flat shape of the current specification (`{ endpoint, p256dh, auth }`, PSH 4.1) is rejected: `To send a message with a payload, the subscription must have 'auth' and 'p256dh' keys.` `[smoke]`.
- Options are exactly ten keys; any other key throws: `'ttl' is an invalid option. The valid options are ['headers', 'gcmAPIKey', 'vapidDetails', 'TTL', 'contentEncoding', 'urgency', 'topic', 'proxy', 'agent', 'timeout'].` `[src web-push-lib.js:114-134]`, `[smoke]`.
- Option semantics: `TTL` seconds, default `2419200` (four weeks) `[src web-push-lib.js:11]`; `urgency` one of `very-low|low|normal|high`, default `normal`; `topic` → `Topic` header, sent only when non-empty; `contentEncoding` default `aes128gcm`; `headers` extra headers (a header whose name equals a defined top-level option throws `Duplicated headers defined [TTL]...`); `agent` must be `instanceof https.Agent`, otherwise it is dropped with `console.warn`; `timeout` milliseconds of socket inactivity; `proxy` string or object with `host`, which replaces `agent` with an `HttpsProxyAgent` `[src web-push-lib.js:113-220, 355-361]`, `[smoke]`.
- VAPID request: JWT header `{typ:'JWT',alg:'ES256'}`, payload `{aud, exp, sub}`; `aud` = `protocol + '//' + host` of the endpoint (port included); `exp` = now + 43200 s (12 h); header `Authorization: vapid t=<jwt>, k=<publicKey>` for `aes128gcm` (RFC 8292 §3, https://www.rfc-editor.org/rfc/rfc8292.txt) `[smoke]`, `[src vapid-helper.js:223-244]`.
- Headers set by the package: `TTL`, `Urgency`, `Content-Length`; with a payload also `Content-Type: application/octet-stream` and `Content-Encoding: aes128gcm`; `Authorization` only when VAPID details exist; `Topic` only when a topic is given `[src web-push-lib.js:226-300]`. Observed on the wire in addition: `host`, `connection: close` `[smoke]`. Transport is `node:https` (HTTP/1.1, no HTTP/2) `[src web-push-lib.js:338-347]`.

### A3. Validation the package enforces

| Input | Rule | Observed message or result |
| --- | --- | --- |
| topic | `/^[A-Za-z0-9\-_]+$/` then length ≤ 32 (charset checked first) | 33 chars → `use maximum of 32 characters from the URL or filename-safe Base64 characters set`; `a.b` → `Unsupported characters set use the URL or filename-safe Base64 characters set` `[src web-push-lib.js:186-194]`, `[smoke]` |
| TTL | `Number(options.TTL)`; throws only if `< 0` | `-1` → `TTL should be a number and should be at least 0`; `0`, `1.5`, `1e12`, `null` and `'abc'` pass and go on the wire as `0`, `1.5`, `1000000000000`, `0`, `NaN` `[smoke]` |
| urgency | exact match, case-sensitive; falsy value keeps default | `HIGH` → `Unsupported urgency specified.`; `''` → `normal` `[smoke]` |
| contentEncoding | `aes128gcm` or `aesgcm` only | `identity` → `Unsupported content encoding specified.` `[smoke]` |
| VAPID subject | must parse as a URL with protocol `https:` or `mailto:`; `localhost` host only warns | `http://example.org` → `Vapid subject is not an https: or mailto: URL. http://example.org`; `ops@example.org` → `Vapid subject is not a valid URL. ops@example.org` `[src vapid-helper.js:66-95]`, `[smoke]` |
| VAPID public key | base64url without `=`, decodes to 65 bytes | `=` → `Vapid public key must be a URL safe Base 64 (without "=")`; wrong length → `Vapid public key should be 65 bytes long when decoded.` `[src vapid-helper.js:97-116]` |
| VAPID private key | base64url without `=`, decodes to 32 bytes | `Vapid private key should be 32 bytes long when decoded.` `[src vapid-helper.js:118-137]` |
| subscription | `endpoint` non-empty string; with payload `keys.p256dh` 65 bytes and `keys.auth` ≥ 16 bytes | `The subscription endpoint must be a string with a valid URL.`; `The subscription p256dh value should be 65 bytes long.`; `The subscription auth key should be at least 16 bytes long` `[src encryption-helper.js:4-32]`, `[smoke]` |
| payload | string or Buffer | number → `Payload must be either a string or a Node Buffer.` `[smoke]` |
| payload size | **none** | see A6 |
| endpoint scheme, host, address | **none** | see A7 |

All of these arrive as a rejected promise, not a synchronous throw `[smoke]`.

### A4. Result semantics

- Status 200–299 resolves with `{ statusCode, body, headers }`; every other status rejects with `WebPushError` `[src web-push-lib.js:371-388]`. Observed `[smoke]`: 200, 201, 204, 299 resolve; 300, 301, 400, 401, 403, 404, 405, 410, 413, 429, 500, 503 reject. Header names are lower-cased (Node `IncomingMessage.headers`); `Retry-After: 20` on a 429 arrived as `error.headers['retry-after'] === '20'`.
- The package classifies nothing: it does not decide which status means "gone" or "rate limited", and it retries nothing. Rules the gateway must apply itself: RFC 8030 §7.3 "A push service MUST return a 404 (Not Found) status code if an application server attempts to send a push message to an expired push message subscription" (https://www.rfc-editor.org/rfc/rfc8030.txt); web.dev "404 … the subscription is expired … 410 Gone. The subscription is no longer valid and should be removed" (https://web.dev/articles/push-notifications-web-push-protocol); Apple "410 — The device token has expired" (B7).
- Network failures reject with a plain `Error`, no `statusCode`: `connect ECONNREFUSED 127.0.0.1:36445` (`code: 'ECONNREFUSED'`), `socket hang up` (`ECONNRESET`), `self signed certificate` (`DEPTH_ZERO_SELF_SIGNED_CERT`), and an error thrown by a custom `lookup` `[smoke]`.
- Timeout: `options.timeout` sets the socket inactivity timeout; on expiry the request is destroyed with `new Error('Socket timeout')` — a plain `Error`, no code, no `statusCode` `[src web-push-lib.js:387-393]`. Observed rejection after 303 ms with `timeout: 300` against a server that never answers; a response trickling every 150 ms with `timeout: 400` succeeded after 755 ms `[smoke]`.

### A5. Bun smoke test

Commands (all in `/tmp/webpush-check`, nothing installed into the repository):

```
bun add web-push@4.0.0                       # → "installed web-push@4.0.0"
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -keyout key.pem -out cert.pem -days 2 -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
bun smoke.mjs bun    # same script also run as: node smoke.mjs node
```

Result: **works on Bun 1.4.5 and on Node v24.24.0.** Request headers, resolve/reject behaviour and error shapes were identical; only the wording of TLS and DNS error messages differs (`self signed certificate` on Bun, a longer sentence on Node; `DNSException` versus `Error` for the IPv6 case).

- Request recorded by the local HTTPS server for `sendNotification(sub, '{"text":"hello-marker-1"}', { vapidDetails, agent, TTL: 60, topic: 'alerts', urgency: 'high' })`:

```
POST /push/abc
ttl: 60   content-length: 128   content-type: application/octet-stream
content-encoding: aes128gcm   urgency: high   topic: alerts
authorization: vapid t=eyJ0eXAiOiJKV1QiLCJhbGciOiJFUzI1NiJ9.eyJhdWQiOiJodHRwczovL2xvY2FsaG9zdDozNDIyNSIsImV4cCI6MTc5ODY4MTM0NCwic3ViIjoibWFpbHRvOm9wc0BleGFtcGxlLm9yZyJ9…, k=BNvyKi3mNhFKHoD6nds8XFHewbUHIpH_JYMwW7esuArJuUuHJ15qs_RRe5Y2FNpHmGeu2D3-Y6nQwYMX6_-SvJU
```

- The body is not readable as plain text: `bodyIsPlainText: false`, 128 bytes for a 25-byte payload, first bytes `153685bd` (the 16-byte salt). The recorded body decrypts back to `{"text":"hello-marker-1"}` with the subscription keys (A6).
- The promise resolved with `{ statusCode: 201, body: '', headers: { location: …, 'x-push': 'yes', date: …, connection: 'close', 'transfer-encoding': 'chunked' } }`.
- Statuses that resolve and reject: see A4. Error shape for 410 with body `{"reason":"ExpiredToken"}`: `{"name":"WebPushError","message":"Received unexpected response code","statusCode":410,"body":"{\"reason\":\"ExpiredToken\"}","headers":{"content-type":"application/json",…},"endpoint":"https://localhost:45115/push/abc"}` — the Apple-style `reason` body and `apns-id` header therefore reach the gateway through `error.body` and `error.headers` (B7).
- Trusting the test certificate: pass `agent: new https.Agent({ ca: certPem })`. Without it the package rejects with `DEPTH_ZERO_SELF_SIGNED_CERT`. `NODE_EXTRA_CA_CERTS=/tmp/webpush-check/cert.pem` also works on Bun (201) `[smoke]`.
- Timeout: `options.timeout` in milliseconds (A4).
- `agent.lookup` is honoured on both runtimes and is called as `lookup(hostname, { all: true }, cb)`, so the callback must return an array, `cb(null, [{ address: '127.0.0.1', family: 4 }])`; returning a single address fails with `ERR_INVALID_IP_ADDRESS`. An error passed to the callback rejects the send with that error `[smoke]`.

### A6. Decrypting the payload in a test, and the size limit

- The package has no decryption (export list in A1). Its dependency `http_ece@1.2.1` has `decrypt()` and reproduced the plaintext in the smoke test, but it is a transitive dependency.
- Self-contained alternative, verified on Bun and Node against `web-push` output (87-byte and 3993-byte payloads, round trip `true`):

```js
import crypto from 'node:crypto';
const hkdf = (salt, ikm, info, len) => { const prk = crypto.createHmac('sha256', salt).update(ikm).digest(); let t = Buffer.alloc(0), out = Buffer.alloc(0);
  for (let i = 1; out.length < len; i++) { t = crypto.createHmac('sha256', prk).update(Buffer.concat([t, info, Buffer.from([i])])).digest(); out = Buffer.concat([out, t]); }
  return out.subarray(0, len); };
export function decryptAes128gcm(body, uaPrivate, uaPublic, authSecret) {
  const salt = body.subarray(0, 16), idlen = body[20], asPublic = body.subarray(21, 21 + idlen);
  const ecdh = crypto.createECDH('prime256v1'); ecdh.setPrivateKey(uaPrivate);
  const ikm = hkdf(authSecret, ecdh.computeSecret(asPublic), Buffer.concat([Buffer.from('WebPush: info\0'), uaPublic, asPublic]), 32);
  const cek = hkdf(salt, ikm, Buffer.from('Content-Encoding: aes128gcm\0'), 16);
  const nonce = hkdf(salt, ikm, Buffer.from('Content-Encoding: nonce\0'), 12); // record 0
  const rec = body.subarray(21 + idlen); // RFC 8291: exactly one record
  const d = crypto.createDecipheriv('aes-128-gcm', cek, nonce); d.setAuthTag(rec.subarray(rec.length - 16));
  const plain = Buffer.concat([d.update(rec.subarray(0, rec.length - 16)), d.final()]);
  if (plain[plain.length - 1] !== 2) throw new Error('bad padding delimiter');
  return plain.subarray(0, plain.length - 1).toString('utf8').replace(/\0+$/, '');
}
```

- Size: the package enforces no limit. Measured body length by plaintext length `[smoke]`: 3993 → 4096; 3994 → 4097; 4079 → 4182; 4080 → 4200; 5000 → 5120; 10000 → 10137 (more than one record).
- RFC 8291 §4 (https://www.rfc-editor.org/rfc/rfc8291.txt): "An application server MUST encrypt a push message with a single record"; "A push service is not required to support more than 4096 octets of payload body … this equates to, at most, 3993 octets of plaintext"; "The Content-Encoding header field therefore has exactly one value, which is 'aes128gcm'". RFC 8030 §7.2: a push service "MAY return a 413 … MUST NOT return a 413 status code in responses to an entity body that is 4096 bytes or less".

### A7. Security-relevant behaviour

- The package checks the endpoint only by parsing it: a non-URL endpoint rejects with `TypeError [ERR_INVALID_URL] Invalid URL` and an `input` property holding the endpoint string `[smoke]`, `[src web-push-lib.js:343]`.
- No scheme, host or address check. `http://localhost:PORT/push/abc` was still sent over TLS and answered 201; `https://127.0.0.1:PORT/push/abc` was accepted `[smoke]`.
- Redirects are not followed: a 301 with `Location` rejected with `statusCode: 301` after exactly one request `[smoke]`.
- The gateway can vet the resolved address at connect time through `agent.lookup` (A5), but `lookup` is **not** called for IP-literal hosts (`127.0.0.1` produced no lookup call), so host allowlisting and rejection of IP literals must happen before `sendNotification` `[smoke]`.
- IPv6-literal endpoints fail inside the package: `getaddrinfo ENOTFOUND [::1]` on both runtimes `[smoke]`.
- SNI: sent for host-name endpoints (`req.socket.servername === 'localhost'`), absent for IP literals (`false`) `[smoke]`.
- Secrets in errors: `WebPushError.endpoint` is the full endpoint URL including its path token, and `JSON.stringify(err)` yields `{"name":"WebPushError","statusCode":410,"headers":{…},"body":"body","endpoint":"https://h/p/secret"}`; the invalid-URL `TypeError` carries the endpoint in `input`; validation messages echo the VAPID subject; network errors contain `host:port`. No subscription key (`p256dh`, `auth`) appears in any error object `[smoke]`. The response `body` is whatever the push service returned.
- Side effects on `console.warn`: `localhost` VAPID subject, an `agent` that is not an `https.Agent`, and `proxy` together with `agent` `[src vapid-helper.js:90-94]`, `[src web-push-lib.js:206-214]`.

### A8. VAPID public key and `applicationServerKey`

- `generateVAPIDKeys()` produced a 65-byte public key whose first byte is `0x04`, base64url without `=` or `+`, and a 32-byte private key `[smoke]`.
- W3C Push API §7.1 (https://www.w3.org/TR/push-api/): `applicationServerKey` "MUST include a point on the P-256 elliptic curve … encoded in the uncompressed form … (that is, 65 octets, starting with an 0x04 octet)"; a string value is decoded "using the base64url encoding". So the package's `publicKey` string can be passed unchanged, as the package README does; web.dev wraps it in a `Uint8Array` (https://web.dev/articles/push-notifications-subscribing-a-user).

## Part B — iOS Web Push for a Home Screen web app

### B1. Version and Home Screen requirement

- "Add web push to Home Screen web apps in iOS 16.4 or later and Webpages in Safari 16 for macOS 13 or later." (https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers)
- `[BCD api/Notification.json]`: Safari iOS 16.4, `partial_implementation: true`, notes "The `Notification` interface is undefined, unless the page is a web app saved to the home screen. The app's manifest must have a non-default `display` value." and "A notification can only be sent from a service worker. To show a notification, see `ServiceWorkerRegistration.showNotification()`."
- `[BCD api/PushManager.json]`, `[BCD api/PushSubscription.json]`, `[BCD api/ServiceWorkerGlobalScope.json]`: Safari iOS 16.4, note "Notifications are supported in web apps saved to the home screen."
- WebKit (https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/): "If there is no manifest file configured to request web app behavior (and no meta tag marking the site as web app capable), then that website will be saved as a Home Screen bookmark. Starting in iOS and iPadOS 16.4, Home Screen bookmarks will now open in the user's current default browser."
- Feature detection that follows from those sources: `typeof Notification !== 'undefined'` (undefined in a Safari tab on iOS), then `'serviceWorker' in navigator && 'PushManager' in window`. The WebKit post recommends "feature detection instead of browser detection". That `Notification` is undefined in a tab was not observed on a device — `unverified` on hardware, the source is the BCD note.

### B2. Manifest

- A site becomes a Home Screen web app when it serves "a manifest file (with its `display` member set to `standalone` or `fullscreen`)" (WebKit post above).
- `[BCD manifests/webapp/{name,short_name,start_url,scope,display}.json]`: Safari iOS 11.3; `[BCD manifests/webapp/id.json]`: Safari iOS 16.4.
- `[BCD manifests/webapp/icons.json]`: Safari iOS 15.4, note "Only used when no `apple-touch-icon` is present and either `"purpose"` is set to `"any"` or `"purpose"` is not specified." WebKit post: "If you do both, apple-touch-icon will take precedence over the Manifest-declared icons." Without icons iOS 16.4 "will create and display a monogram icon".
- `apple-mobile-web-app-capable` still exists: Apple's archived reference (https://developer.apple.com/library/archive/documentation/AppleApplications/Reference/SafariHTMLRef/Articles/MetaTags.html) documents `content="yes"` for full-screen mode and says "You can determine whether a webpage is displayed in full-screen mode using the `window.navigator.standalone` read-only Boolean JavaScript property"; the 16.4 WebKit post still counts "a meta tag marking the site as web app capable" as an alternative to the manifest. The BCD note in B1 ties push to a non-default manifest `display`.
- Members and deployment (MDN https://developer.mozilla.org/en-US/docs/Web/Manifest): `<link rel="manifest" href="manifest.json" />` in `<head>`; "the response of the manifest file should return Content-Type: application/manifest+json"; example members `short_name`, `name`, `icons` (`192x192`, `512x512`, `image/png`), `start_url`, `display`.
- Which icon size iOS picks from the manifest, and whether `scope` affects the web app on iOS: `unverified`.

### B3. Detecting install state and iOS

- `beforeinstallprompt` does not exist on iOS: `[BCD api/Window.json]` `Window.beforeinstallprompt_event` — Safari `false`, Safari iOS `mirror`; Chrome 61. MDN (https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeinstallprompt_event) describes it as "a fallback for non-supporting browsers" and does not mention Safari.
- Home Screen detection: `navigator.standalone` (Apple reference quoted in B2; WebKit `Source/WebCore/page/Navigator.idl` has `[Conditional=NAVIGATOR_STANDALONE] readonly attribute boolean standalone;`) and `matchMedia('(display-mode: standalone)')` (`[BCD css/at-rules/media.json]` `display-mode`: Safari iOS 12.2). Which of the two is true for a Home Screen web app on current iOS was not observed — `unverified`.
- iOS detection: `navigator.userAgentData` is not available in Safari (`[BCD api/Navigator.json]`, Safari `false`), so the User-Agent string is the only source; MDN's example is `Mozilla/5.0 (iPhone; CPU iPhone OS 18_6 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/26.0 Mobile/15E148 Safari/604.1` (https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent). The usual iPad workaround (`navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1`) has no source here — `unverified`.

### B4. Permission

- Apple: "Provide a method for the user to grant permission with a gesture, such as clicking or tapping a button. When the user completes the gesture, call the push subscription method immediately from the gesture's event handler code." WebKit: "can request permission to receive push notifications as long as that request is in response to direct user interaction" (both URLs in B1).
- States (MDN https://developer.mozilla.org/en-US/docs/Web/API/Notification/requestPermission_static): `granted`, `denied`, `default` ("the application will act as if permission was denied"). `Notification.permission` reads the current state.
- Once denied, the page cannot prompt again: web.dev "If this occurs, your web app cannot ask the user for permission again. The user must manually unblock your app by changing its permission state in a settings panel" (https://web.dev/articles/push-notifications-subscribing-a-user). WebKit: "the user can manage those permissions per web app in Notifications Settings".
- `pushManager.subscribe` needs permission: W3C Push API §7.1 — "Let permission be request permission to use 'push'. If permission is 'denied', … reject promise with a 'NotAllowedError' DOMException"; MDN (URL in B5) "subscribe() calls should be done in response to a user gesture".
- What happens on iOS when `requestPermission()` or `subscribe()` is called without a gesture: `unverified`.

### B5. Subscription

- Call: `registration.pushManager.subscribe({ userVisibleOnly: true, applicationServerKey })` (MDN https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe). WebKit: "we require push subscriptions to set the userVisibleOnly flag to true" (https://webkit.org/blog/16535/meet-web-push/). An existing subscription with different options rejects with `InvalidStateError` (W3C Push API §7.1).
- JSON to send to the gateway is `subscription.toJSON()` = `{ "endpoint": "https://push.example.com/subscriptions/12345", "expirationTime": null, "keys": { "p256dh": "…", "auth": "…" } }` (MDN https://developer.mozilla.org/en-US/docs/Web/API/PushSubscription/toJSON). This differs from the flat `{ endpoint, p256dh, auth }` token of PSH 4.1 and from what `web-push` accepts (A2).
- Renewal: `pushsubscriptionchange` is **not** supported on Safari iOS (`[BCD api/ServiceWorkerGlobalScope.json]`, `version_added: false`). WebKit (2025): "ITP deletes all website data for websites you haven't visited in a while. This includes service worker registrations … ITP removing a service worker registration would render the push subscription useless." So the page must re-subscribe when it is opened and the gateway must drop subscriptions on 404/410 (A4).

### B6. Service worker and notifications

- `push` event: Safari iOS 16.4 (`[BCD api/ServiceWorkerGlobalScope.json]`); `registration.showNotification()`: Safari iOS 16.4 (`[BCD api/ServiceWorkerRegistration.json]`); `PushMessageData.json()` / `.text()`: Safari iOS 16.4 (`[BCD api/PushMessageData.json]`).
- Every push must show a notification. Apple: "Safari doesn't support invisible push notifications. Present push notifications to the user immediately after your service worker receives them. If you don't, Safari revokes the push notification permission for your site." WebKit (2025): "if an event handler doesn't show the user visible notification for any reason we revoke its push subscription".
- Payload format: any bytes; `event.data.json()` for JSON (web.dev https://web.dev/articles/push-notifications-handling-messages). W3C Push API: "A push event is not fired for a push message that was not successfully decrypted using the key pair associated with the push subscription."
- Declarative Web Push (WebKit, 2025, "You can test it out on iOS 18.4, iPadOS 18.4, and on the macOS 15.5 beta"): a payload of the form `{ "web_push": 8030, "notification": { "title": …, "lang": …, "dir": …, "body": …, "navigate": "<url>", "silent": false, "app_badge": "1" } }` is displayed by the browser without JavaScript; `title` must be non-empty, `navigate` is required and "will be navigated to by the browser upon activation"; "there is no penalty for service workers failing to display a notification"; `window.pushManager` exists for subscribing without a service worker; a service worker "scoped to the root level of your website domain … shares the same push subscription". No page about it was found in Apple's developer documentation (the UserNotifications topic list holds only the one web push article; a guessed `webkit/declarative-web-push` page URL returned 404).
- `notificationclick`: `[BCD api/ServiceWorkerGlobalScope.json]` reports Safari iOS `false`; WebKit builds it for iOS (`Source/WTF/wtf/PlatformEnableCocoa.h`: `#if !defined(ENABLE_NOTIFICATION_EVENT) && (PLATFORM(MAC) || PLATFORM(IOS))`); WebKit bug reports show it firing and misbehaving on iOS — 252544 (iOS 16, fixed), 263687 "notificationClick openWindow goes to PWA root instead of url given" (iOS 17, NEW), 268797 "notificationclick events in serviceworkers not firing" (iOS 17, NEW), 282935 "notificationclick event not triggered if the progressive web app(pwa) is not opened" (iOS 18, NEW) (https://bugs.webkit.org). `Clients.openWindow` and `Clients.matchAll` exist on Safari iOS (`[BCD api/Clients.json]`, mirror of Safari 11.1), but bug 263687 reports `openWindow` landing on the PWA root. Behaviour on a device: `unverified`; do not rely on `notificationclick` to open a specific URL on iOS.

### B7. Apple requirements for the gateway request

- Endpoint hosts: "If your network infrastructure limits which URLs your server can access, allow access for `https://*.push.apple.com`" (Apple); "be sure to allow URLs from `*.push.apple.com`" (WebKit). The exact host in a real subscription was not observed — `unverified`.
- "Your service must use the Server Name Indication (SNI) extension of TLS"; "APNs supports both HTTP/1.1 and HTTP/2.0" (Apple). `web-push` sends HTTP/1.1 with SNI for host names (A7).
- Headers (Apple, same page): `TTL` — "The number of seconds before your message expires … it may store the notification for 30 days or fewer"; `Authorization` — "The VAPID JSON web token (JWT) and public key. The public key you include must match the public key you provided to `PushManager.subscribe`. Don't refresh your JWT more frequently than once per hour."; `Content-Encoding` — "The name of the encryption method you used to encrypt the payload. If the payload is empty, you may omit this header"; `Topic` — "Optional identifier that the push service uses to coalesce notifications. Use a maximum of 32 characters from the URL or filename-safe Base64 characters sets."; `Urgency` — "very-low, low, normal, or high … To attempt to deliver the notification immediately, specify high."
- VAPID subject: RFC 8292 §2.1 "either a 'mailto:' (email) or an 'https:' URI"; `web-push` README: a subject "referencing an `https://localhost` URI … Safari's push notification endpoint rejects the request with a `BadJwtToken` error".
- Responses (Apple): header `apns-id`; on error a JSON body with a `reason` key. Status table: 201 success; 400 bad request; 403 "There's an error with your authentication"; 404 "The request contains an invalid `:path` value"; 405 "invalid `:method` value. Only use `POST`"; 410 "The device token has expired"; 413 "The notification payload is too large"; 429 "The server is receiving too many requests for the same destination"; 500; 503. Whether Apple sends `Retry-After` on 429: `unverified`.
- Badging: `navigator.setAppBadge` / `clearAppBadge`, Safari iOS 16.4, "Badging is supported for web apps saved to the home screen" (`[BCD api/Navigator.json]`).

### B8. HTTPS and scope

- "Service workers are only available in secure contexts: this means that their document is served over HTTPS" (MDN https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API); `PushManager.subscribe` and `Notification.requestPermission` are marked "Secure context" on MDN.
- Service worker scope (MDN https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/register): "The default scope for a service worker registration is the directory where the service worker script is located"; a broader scope needs the `Service-Worker-Allowed` header; "The scriptURL and scope are not same-origin with the registering page" raises an exception.
- Manifest: linked from `<head>`, served from the site with `application/manifest+json` (B2). Where iOS requires the manifest and the worker to be served from: `unverified` beyond "serve it along with their website" (WebKit).

### B9. Known pitfalls for an iPhone user

1. Opened in a Safari tab, or saved as a bookmark because the manifest has no standalone `display`: no `Notification`, no push (B1).
2. Permission asked outside a tap handler (B4); once denied, only Settings can restore it (B4).
3. A push that does not show a notification loses the permission or the subscription (B6).
4. The site is not opened for a while: ITP can delete the service worker registration and the subscription becomes useless (B5); `pushsubscriptionchange` never fires on iOS (B5).
5. A VAPID subject on `localhost`, or a public key that differs from the one used to subscribe: 403 / `BadJwtToken` (B7).
6. A topic longer than 32 characters or outside `[A-Za-z0-9-_]`: the package throws before sending (A3); RFC 8030 §5.4 says a push service "MUST return a 400 (Bad Request) status code" for such a Topic.
7. A payload over 3993 bytes: 413, or a multi-record body that a push service may refuse (A6, B7).
8. `notificationclick` and `clients.openWindow` are unreliable on iOS (B6).
9. An endpoint whose host is not in the allowlist, or an IP-literal endpoint (no SNI, no `lookup` call): must be refused by the gateway (A7, B7).

## Part C — Constraints for the specifications and the plan

1. The stored Web Push token must be the standard `{ endpoint, keys: { p256dh, auth } }` shape, or the adapter must convert it before calling `sendNotification`; the flat shape of PSH 4.1 and `docs/build/m1-gateway/sprint-01.md` step 425 is rejected by the package (A2).
2. The adapter must use named or namespace imports; `import webpush from 'web-push'` passes `tsc` with `moduleResolution: bundler` and fails at run time (A1).
3. Pass `options.vapidDetails` per call instead of `setVapidDetails`, which is module-global (A2).
4. The adapter must cap the plaintext at 3993 bytes itself; the package does not (A6).
5. Map results by hand: 2xx → `sent`; `WebPushError` 404/410 → `unregistered`; 429 → `rate_limited` with `error.headers['retry-after']`; 413, 400, 401, 403, 405 → `rejected`; 5xx → `error`; anything that is not a `WebPushError` (network, `Socket timeout`, `ERR_INVALID_URL`, validation) → `unknown` or a configuration failure (A3, A4). A timeout needs an explicit `timeout` option.
6. The gateway must do the endpoint checks itself (PSH-19, PSH-20): the package checks no scheme, host or address, and follows no redirects; `agent.lookup` can vet the resolved address but is not called for IP literals (A7).
7. Never log the error object: `WebPushError.endpoint`, `JSON.stringify(error)`, `TypeError.input` and network messages can contain the endpoint (A7). The plan's checklist "logs no subscription" must cover `endpoint` and `input`.
8. The test provider must be HTTPS with a certificate the package trusts: `agent: new https.Agent({ ca })`; `lookup` must handle `{ all: true }` (A5).
9. PSH-21 can be shown by decrypting the recorded body with the subscription keys; the helper in A6 is sufficient and needs no extra dependency (A6).
10. The registration endpoint must accept a JSON object that includes `expirationTime` and `keys`, and the gateway must tolerate re-subscription on every app open, because `pushsubscriptionchange` does not exist on iOS and ITP can invalidate subscriptions (B5).
11. Every push must carry text that the service worker shows with `registration.showNotification()`; a silent push revokes permission or subscription (B6). The client must handle the `denied` state by pointing to Settings (B4).
12. The web app needs a manifest with `display: standalone` (or `fullscreen`) and an `apple-touch-icon` or manifest icons with `purpose: "any"`, served over HTTPS, with the service worker scoped to the site root; the page must show "Add to Home Screen" instructions when it runs in a tab on iOS, and there is no `beforeinstallprompt` to hook (B1, B2, B3, B8).
13. The endpoint allowlist must contain Apple's push hosts (`*.push.apple.com`); the exact host of a real subscription is unverified (B7).
14. Apple rejects a `localhost` VAPID subject and requires the VAPID public key to equal the `applicationServerKey` (B7).
15. The `Topic` header is the collapse identifier and is limited to 32 base64url characters, which the package enforces; the topic names of the specification must fit (A3, B7).
16. The header expectations of `docs/build/m1-gateway/sprint-03.md` M1-S3-T06 (`authorization` starts with `vapid t=`, `content-encoding: aes128gcm`, `topic`) match what the package sends (A2, A5); its hand-written RFC 8291 encryption and its flat token shape do not (C1, C4, C9).

## Unverified

- Any behaviour on a real iPhone: `Notification` undefined in a Safari tab, `navigator.standalone` versus `display-mode`, `notificationclick` firing, what happens without a user gesture, the exact Apple endpoint host, `Retry-After` on an Apple 429, which manifest icon size iOS picks.
- Whether Apple's push service accepts a body between 4097 and 4182 bytes (single record) or a multi-record body.
- The iPad detection heuristic (`platform === 'MacIntel' && maxTouchPoints > 1`).
- The FCM and Firefox endpoint hosts for the allowlist.
