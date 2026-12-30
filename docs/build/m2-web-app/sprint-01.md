# M2-S1 The web app and its notifications

Milestone: M2 web app
Sprint: M2-S1
Depends on: M1-S3
Requirements: WEB 1-27
Specifications: docs/specs/web-app/web-app.md
Tasks: 7
New dependencies: none

## Goal

A person opens the web app on a phone, grants the notification permission and receives a push notification.
The gateway serves the files of the web app, and the page registers the device for Web Push.
The service worker shows a notification for every push message.

## Prerequisites

The sprint M1-S3 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0.

## Deliveries

- D1: The gateway serves the page, the manifest, the service worker, the icons and the VAPID public key (M2-S1-T01, M2-S1-T01b)
- D2: The page shows the install steps and its state, and it asks for the permission from a tap (M2-S1-T02, M2-S1-T03)
- D3: The page subscribes, registers the device with its key pair and shows the answer of the gateway (M2-S1-T04)
- D4: The service worker shows a notification for every push, and the script shows a notification from a publish request (M2-S1-T05, M2-S1-T06)

## Tasks

### M2-S1-T01 Create the files of the web app

- Size: medium
- Depends on: none
- Implements: WEB-4, WEB-5
- Read: docs/specs/web-app/web-app.md section 4.1 "The files of the web app"
- Files: create `web/index.html`; create `web/manifest.json`; create `web/sw.js`; create `web/icons/icon-192.png`; create `web/icons/icon-512.png`; create `tests/web-app-manifest.test.ts`
- Gives: none
- Uses: none

**Goal.** The repository holds the page, the web app manifest, the service worker and the two icons. The manifest makes a Home Screen web app on iOS.

**Steps**
1. Create `web/manifest.json` with `name` `Symurg`, `short_name` `Symurg`, `start_url` `/`, `scope` `/`, `display` `standalone` and `icons`. Each icon has `src`, `sizes`, `type` `image/png` and `purpose` `any`, for `/icons/icon-192.png` with `192x192` and for `/icons/icon-512.png` with `512x512`.
2. Create `web/icons/icon-192.png` and `web/icons/icon-512.png` with one `bun -e` command that writes an 8-bit RGBA PNG of one colour with `node:zlib` and a CRC table.
3. Create `web/sw.js` as a classic script: the `install` listener calls `self.skipWaiting()` and the `activate` listener calls `self.clients.claim()`.
4. Create `web/index.html`. Its head sets the character set `utf-8`, the viewport `width=device-width, initial-scale=1` and a `link` element with `rel` `manifest` and `href` `/manifest.json`.
5. The body of `web/index.html` holds a paragraph with the id `message`, an ordered list with the id `steps`, an input with the id `token` and a button with the id `control` and the text `Enable notifications`. The list, the input and the button start hidden. The input has a `placeholder` with the text `Connection token`.
6. The list `#steps` has the items `Tap the Share button of Safari.`, `Tap Add to Home Screen.` and `Open the web app from the Home Screen.`

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-4: the manifest has display standalone, start_url and scope` | `tests/web-app-manifest.test.ts` | The parsed `web/manifest.json` has `display` `standalone`, `start_url` `/` and `scope` `/`. |
| `WEB-5: the manifest has a name and two PNG icons` | same | The manifest has `name`, `short_name` and two icons with `type` `image/png` and `purpose` `any`. |
| `WEB-5: the icon files are PNG images of the declared sizes` | same | The bytes 16 to 23 of `web/icons/icon-192.png` hold the width 192 and the height 192, and the bytes of `web/icons/icon-512.png` hold 512 and 512. |

**Acceptance**

```sh
bun test tests/web-app-manifest.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `web/manifest.json` has no member other than `name`, `short_name`, `start_url`, `scope`, `display` and `icons`.
- [ ] `web/index.html` has no script.

### M2-S1-T01b Serve the files of the web app

- Size: medium
- Depends on: M1-S1-T02, M1-S1-T05, M1-S1-T09, M1-S3-T09, M2-S1-T01
- Implements: WEB-1, WEB-2, WEB-3
- Read: docs/specs/web-app/web-app.md section 4.1 "The files of the web app"
- Files: change `src/session/upgrade.ts`; create `src/web-app/routes.ts`; change `src/app.ts`; create `tests/web-app-files.test.ts`
- Gives:
  - `isEncrypted` in `src/session/upgrade.ts`: `isEncrypted(req: Request, address: string, config: Config): boolean`
  - `webAppRoutes` in `src/web-app/routes.ts`: `webAppRoutes(config: Config): Route[]`
- Uses:
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: (req: Request, params: Params, address: string) => Promise<Response> }` (M1-S1-T05)
  - `checkUpgrade` in `src/session/upgrade.ts`: `checkUpgrade(req: Request, address: string, config: Config, limiter: ConnectionLimiter): Outcome<true>` (M1-S1-T09)
  - `startTestGateway` in `tests/harness.ts`: `startTestGateway(env?: Record<string, string>, extraRoutes?: Route[], lines?: string[], transport?: WebPushTransport): Promise<TestGateway>` (M1-S3-T09)

**Goal.** The gateway serves each file of the web app at its path with its content type, on an encrypted connection only. It also gives the VAPID public key to the page.

**Steps**
1. Change `src/session/upgrade.ts`: add `isEncrypted(req, address, config)`, which is true for an `https` URL and for a request with the header `X-Forwarded-Proto: https` from an address in `config.trustedProxies`. `checkUpgrade` uses it for its own check.
2. Create `src/web-app/routes.ts` with `webAppRoutes`. It gives one route for each path of the table: `/`, `/manifest.json`, `/sw.js`, `/icons/icon-192.png`, `/icons/icon-512.png` and `/vapid-public-key.json`.
3. Each route reads its file from the directory `web` below the root of the repository, which it finds with `import.meta.dir`. It answers with the bytes of the file and the content type of the table: `text/html`, `application/manifest+json`, `text/javascript`, `image/png` and `application/json`.
4. A request for which `isEncrypted` is false gets status 403 with `{"error":"forbidden"}` and no file content.
5. The route of `/vapid-public-key.json` answers `{"public_key": config.vapidPublicKey}`, and status 404 with `{"error":"not_found"}` when the key is null.
6. Change `src/app.ts`: add `webAppRoutes(config)` to the routes of the router.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-1: each file of the table is served with its content type` | `tests/web-app-files.test.ts` | A `GET` request to each of the six paths with the header `X-Forwarded-Proto: https` gets status 200 and the content type of the table. |
| `WEB-2: the VAPID public key is served` | same | The answer of `/vapid-public-key.json` is a JSON object whose `public_key` equals the `VAPID_PUBLIC_KEY` of the environment. |
| `WEB-3: a plain connection gets 403` | same | With no trusted proxy and no `X-Forwarded-Proto` header, a `GET` request to `/` gets status 403 and the body `{"error":"forbidden"}`. |

**Acceptance**

```sh
bun test tests/web-app-files.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `src/web-app/routes.ts` names no path outside the six paths of the table.
- [ ] `webAppRoutes` reads no file for a request that is not encrypted.

### M2-S1-T02 Show the install steps and the state of the page

- Size: medium
- Depends on: M2-S1-T01
- Implements: WEB-6, WEB-7, WEB-8, WEB-9, WEB-10, WEB-11, WEB-13
- Read: docs/specs/web-app/web-app.md section 4.2 "The Home Screen on iOS"; docs/specs/web-app/web-app.md section 4.3 "The states of the page"
- Files: change `web/index.html`; create `tests/web-app-page.ts`; create `tests/web-app-state.test.ts`
- Gives:
  - `WebApp` in `tests/web-app-page.ts`: `type WebApp = Record<string, (...args: never[]) => unknown>`
  - `Element` in `tests/web-app-page.ts`: `interface Element { textContent: string; hidden: boolean; value: string }`
  - `PageHarness` in `tests/web-app-page.ts`: `interface PageHarness { webApp: WebApp; window: Record<string, unknown>; navigator: Record<string, unknown>; notification: { permission: string; requests: number }; elements: Record<string, Element>; calls: { register: unknown[][]; fetch: unknown[][] } }`
  - `loadPage` in `tests/web-app-page.ts`: `loadPage(): PageHarness`
- Uses: none

**Goal.** The page finds out whether it is a Home Screen web app, whether the browser has the Push API and what the permission is. It shows the steps for the Home Screen or the message and the control of its state.

**Steps**
1. Add an inline classic script to `web/index.html`. The script sets `window.webApp` to an object with `isIos`, `isInstalled`, `hasPushApi`, `pageState`, `render` and `start`, and it calls `start()` on the `load` event of `window`.
2. `isIos` is true when the User-Agent string contains `iPhone`, `iPad` or `iPod`, and when `navigator.platform` is `MacIntel` and `navigator.maxTouchPoints` is above 1. `isInstalled` is true when `navigator.standalone` is true or `window.matchMedia("(display-mode: standalone)").matches` is true.
3. `hasPushApi` is true when `Notification` is defined, `navigator.serviceWorker` exists and `PushManager` exists in `window`.
4. `pageState(input)` gives the name of the first state of the table whose condition is true, or an empty string when no condition is true. The input has `ios`, `installed`, `pushApi`, `permission` and `status`.
5. `render(state)` puts the message of the state into the element `message`, shows the element `control` only in the states `ready`, `token` and `failed`, shows the element `token` in the states `ready`, `token` and `failed`, and shows the element `steps` only in `install`.
6. The element `control` has the text `Enable notifications`.
7. `start()` calls `navigator.serviceWorker.register("/sw.js", { scope: "/" })` and `fetch("/vapid-public-key.json")`. When both have answered and `fetch` gave status 200, it reads `Notification.permission` and calls `render` with the state of the page.
8. Create `tests/web-app-page.ts` with `loadPage`. It reads the script of `web/index.html`, runs it with `new Function` and stubs for `window`, `navigator`, `document`, `fetch`, `Notification`, `localStorage` and `crypto`. The stub of `crypto` has `getRandomValues` and `randomUUID` and no `subtle`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-6: the page links the manifest and registers the worker` | `tests/web-app-state.test.ts` | The head of `web/index.html` has a `link` element with `rel` `manifest` and `href` `/manifest.json`, and after `start()` the calls hold `register` with `/sw.js` and `{ scope: "/" }`. |
| `WEB-7: the web app is installed in standalone mode` | same | `isInstalled()` is true with `navigator.standalone` true, true when the media query matches, and false with neither. |
| `WEB-8: a tab on iOS shows the install steps` | same | With an iPhone User-Agent, `navigator.standalone` false and the Push API, `render` shows `Add this website to your Home Screen, then open it from there.`, hides `control` and shows `steps`. |
| `WEB-8: a tab on an iPad shows the install steps` | same | With a Macintosh User-Agent, `navigator.platform` `MacIntel`, `navigator.maxTouchPoints` 5 and `navigator.standalone` false, `isIos()` is true and `render` shows `Add this website to your Home Screen, then open it from there.` and hides `control`. |
| `WEB-9: a browser without the Push API shows no control` | same | With `Notification` undefined, `render` shows `This browser cannot receive push notifications.` and hides `control`. |
| `WEB-10: the state ready shows the control and the token field` | same | With the Push API and the permission `default`, `render` shows `Tap Enable notifications. Your device then asks for the permission.`, shows `control` with the text `Enable notifications` and shows `token`. |
| `WEB-11: the control waits for the worker and the key` | same | With a pending `register` and a pending `fetch`, `control` is hidden, and after both resolve `control` is shown. |
| `WEB-13: the state denied shows no control` | same | With the permission `denied`, `render` shows `Notifications are off. Turn them on in Settings.` and hides `control`. |

**Acceptance**

```sh
bun test tests/web-app-state.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `web/index.html` loads no script from another path.
- [ ] `start()` asks for no permission.

### M2-S1-T03 Ask for the permission and subscribe to push

- Size: small
- Depends on: M2-S1-T02
- Implements: WEB-12, WEB-15, WEB-16
- Read: docs/specs/web-app/web-app.md section 4.4 "The permission, the subscription and the registration"
- Files: change `web/index.html`; create `tests/web-app-subscribe.test.ts`
- Gives: none
- Uses:
  - `loadPage` in `tests/web-app-page.ts`: `loadPage(): PageHarness` (M2-S1-T02)

**Goal.** A tap on the control asks for the notification permission and then subscribes to push with the VAPID public key of the gateway. A subscription that the browser refuses or that has expired is replaced.

**Steps**
1. Change `web/index.html`: add `subscribe` and `onTap` to `window.webApp`. The click handler of the element `control` calls `onTap`, and `onTap` calls `Notification.requestPermission()` as its first statement.
2. When the answer of `requestPermission` is `granted`, `onTap` calls `subscribe()` and then `render`. When the answer is `denied`, `onTap` calls `render` with the state of a denied permission.
3. `subscribe()` decodes the `public_key` of the answer of `/vapid-public-key.json` from base64url into a `Uint8Array` with `atob`. It calls `registration.pushManager.subscribe({ userVisibleOnly: true, applicationServerKey: key })` and gives the subscription.
4. `subscribe()` first calls `pushManager.getSubscription()`. A subscription whose `expirationTime` is a number below `Date.now()` is removed with `unsubscribe()` before the new `subscribe` call.
5. When `pushManager.subscribe` rejects, `subscribe()` removes the subscription of `getSubscription()` with `unsubscribe()` and calls `pushManager.subscribe` again, one time.
6. No other function of the script calls `Notification.requestPermission`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-12: the permission is asked only from a tap` | `tests/web-app-subscribe.test.ts` | After `start()` and a `render`, `notification.requests` is 0, and after `onTap()` it is 1. |
| `WEB-15: the subscription has the options of the gateway` | same | The recorded options of `pushManager.subscribe` have `userVisibleOnly` true and an `applicationServerKey` whose bytes equal the bytes of the `public_key` of the stub answer. |
| `WEB-16: an expired subscription is replaced` | same | With a subscription whose `expirationTime` is 1000 and a clock at 2000, the stub records 1 call of `unsubscribe` and a `subscribe` call with the endpoint `https://push.example/new`. |
| `WEB-16: a refused subscription is replaced` | same | When the first `pushManager.subscribe` rejects with `InvalidStateError`, the stub records 1 call of `unsubscribe` and a second `subscribe` call. |

**Acceptance**

```sh
bun test tests/web-app-subscribe.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `web/index.html` calls `Notification.requestPermission` only in `onTap`.
- [ ] The page decodes the application server key without `crypto.subtle`.

### M2-S1-T04 Register the device with its key pair

- Size: medium
- Depends on: M2-S1-T03
- Implements: WEB-14, WEB-17, WEB-18, WEB-19, WEB-20, WEB-21, WEB-22, WEB-23
- Read: docs/specs/web-app/web-app.md section 4.4 "The permission, the subscription and the registration"
- Files: change `web/index.html`; create `tests/web-app-register.test.ts`
- Gives: none
- Uses:
  - `loadPage` in `tests/web-app-page.ts`: `loadPage(): PageHarness` (M2-S1-T02)

**Goal.** The page registers its device with the web push subscription, its device identifier and an X25519 public key that it generates itself. It shows the message of the answer of the gateway.

**Steps**
1. Add `x25519` and `makeDeviceKeys` to `window.webApp`. `x25519(scalar, point)` is the Montgomery ladder of RFC 7748 over BigInt with the prime `2^255 - 19`: it clamps the scalar, reduces the point and gives 32 bytes. `makeDeviceKeys()` takes 32 random bytes from `crypto.getRandomValues` and gives the private key and the public key `x25519(privateKey, 9)` in base64url without padding.
2. `deviceKeys()` reads the keys from `localStorage` under `symurg.device_keys`. When they are absent it calls `makeDeviceKeys()` and stores them. The same public key goes into every registration as long as the stored keys exist.
3. `deviceId()` reads the identifier from `localStorage` under `symurg.device_id`. When it is absent it stores a new identifier from `crypto.randomUUID()`.
4. `register(subscription)` sends `POST /v1/devices` with the header `Authorization` set to `Bearer` and the token of the element `token`, the header `Content-Type: application/json` and the body with `device_id`, `platform` `webpush`, `token` `subscription.toJSON()` and `public_key`. It gives the status of the answer.
5. `start()`: when `Notification.permission` is `granted`, it calls `subscribe()` and then `register`, and it renders the state of the status. `onTap`: after a granted permission it does the same.
6. The status 200 or 201 gives the state `on`, the status 401 the state `token`, and another status the state `failed`.
7. In the states `token` and `failed` the page shows the element `token` and the element `control`. A tap on the control then calls `register` again with the token of the element, without a new permission request.
8. The page reads the token from the element at each registration and stores no token.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-14: the page subscribes and registers on each open` | `tests/web-app-register.test.ts` | With the permission `granted`, `start()` records 1 call of `pushManager.subscribe` and 1 `POST` request to `/v1/devices`, and `onTap()` records a second `POST` request. |
| `WEB-17: the registration carries the subscription` | same | The body of the request has `platform` `webpush` and a `token` with the `endpoint`, `keys.p256dh` and `keys.auth` of the stub subscription. |
| `WEB-18: the registration carries the connection token` | same | The request has the header `authorization` with the value `Bearer token-marker-1` of the element `token`. |
| `WEB-19: the device key pair is an X25519 key pair` | same | In the sandbox of `loadPage`, which has no `crypto.subtle`, `x25519` of the private key `77076d0a7318a57d3c16c17251b26645df4c2f87ebc0992ab177fba51db92c2a` and the base point gives `8520f0098930a754748b7ddcb43ef75a0dbf3a0d26381af4eba4a98eaa9b4e6a`, the `public_key` of the request decodes to 32 bytes, and the second request has the same `public_key`. |
| `WEB-20: the device identifier stays the same` | same | Two registrations have the same `device_id`, and it matches `[A-Za-z0-9_-]{8,64}`. |
| `WEB-21: a registration with status 201 shows the state on` | same | With the answer status 201, `render` shows `Notifications are on for this device.` |
| `WEB-22: a registration with status 401 shows the state token` | same | With the answer status 401, `render` shows `The connection token is not valid. Paste a new token.` and shows `token` and `control`, and `onTap()` sends a second `POST` request. |
| `WEB-23: a registration with status 400 shows the state failed` | same | With the answer status 400, `render` shows `The registration failed. Try again.` and shows `token` and `control`, and `onTap()` sends a second `POST` request. |

**Acceptance**

```sh
bun test tests/web-app-register.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `web/index.html` calls no method of `crypto.subtle`.
- [ ] The page stores no connection token in the local storage.

**Common mistakes.** Do not use `crypto.subtle.generateKey` for the device key: iOS 16.4 has no X25519 in Web Crypto. Do not generate a new key pair on every open: the gateway then writes a `device_key_changed` audit event each time.

### M2-S1-T05 Show the notification and handle a tap

- Size: small
- Depends on: M2-S1-T01
- Implements: WEB-24, WEB-25, WEB-26, WEB-27
- Read: docs/specs/web-app/web-app.md section 4.5 "The display of a push notification"
- Files: change `web/sw.js`; create `tests/web-app-worker.ts`; create `tests/web-app-worker.test.ts`
- Gives:
  - `WorkerHarness` in `tests/web-app-worker.ts`: `interface WorkerHarness { clients: { focus(): Promise<void> }[]; push(data: unknown): Promise<void>; click(): Promise<void>; shown: { title: string; body: string }[]; focused: number; opened: string[] }`
  - `loadWorker` in `tests/web-app-worker.ts`: `loadWorker(): WorkerHarness`
- Uses: none

**Goal.** The service worker shows a notification for every push message, with the display text of the payload. A tap on the notification brings the web app to the front.

**Steps**
1. Change `web/sw.js`: add a `push` listener. The handler reads `event.data` and calls `event.waitUntil` with the promise of `self.registration.showNotification`.
2. The title is `New message`. The body is the `text` field of `event.data.json()` when that call gives an object with a string `text`, and `You have a new message.` otherwise.
3. A `push` event whose `data` is null or whose `json()` throws gets the same fallback body. The handler catches the error and shows the notification.
4. Add a `notificationclick` listener. It calls `event.notification.close()` and then `self.clients.matchAll({ type: "window", includeUncontrolled: true })`.
5. When the list has a client, the handler calls `focus()` on the first one. Otherwise it calls `self.clients.openWindow("/")`.
6. Create `tests/web-app-worker.ts` with `loadWorker`. It reads `web/sw.js`, runs it with `new Function` and a stub `self`, and records each call of `showNotification`, `focus` and `openWindow`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-24: every push event shows a notification` | `tests/web-app-worker.test.ts` | Three push events, one with the payload `{"text":"a"}`, one with the text `not json` and one with `data` null, give 3 calls of `showNotification`. |
| `WEB-25: the notification has the title and the display text` | same | The call for the payload `{"text":"display-marker-4"}` has the title `New message` and the body `display-marker-4`. |
| `WEB-26: a payload that is not JSON gets the generic body` | same | The call for the text `not json` has the title `New message` and the body `You have a new message.` |
| `WEB-27: a tap focuses the app or opens it` | same | With one client in the list, `click()` records 1 call of `focus` and 0 calls of `openWindow`, and with an empty list it records `openWindow` with `/`. |

**Acceptance**

```sh
bun test tests/web-app-worker.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0.

**Done when**
- [ ] `web/sw.js` has no `import` and no `export`.
- [ ] The `push` handler of `web/sw.js` fetches nothing.

**Common mistakes.** Do not register the worker as a module: `web/sw.js` is a classic script. Do not open a URL other than `/` on a tap: iOS opens the root of the web app.

### M2-S1-T06 Add the demonstration of the web app

- Size: medium
- Depends on: M1-S1-T01, M1-S1-T06, M1-S3-T04, M1-S3-T06, M1-S3-T06b, M2-S1-T02, M2-S1-T05
- Implements: none
- Read: docs/specs/web-app/web-app.md section 4.1 "The files of the web app"; docs/specs/web-app/web-app.md section 4.5 "The display of a push notification"
- Files: create `scripts/demo-m2.ts`
- Gives: none
- Uses:
  - `manualClock` in `src/clock.ts`: `manualClock(startMs: number): Clock & { advance(ms: number): void }` (M1-S1-T01)
  - `startTestIssuer` in `tests/issuer.ts`: `startTestIssuer(): Promise<TestIssuer>` (M1-S1-T06)
  - `startApp` in `src/app.ts`: `startApp(env: Record<string, string | undefined>, clock?: Clock, extraRoutes?: Route[], transport?: WebPushTransport): Promise<Outcome<App>>` (M1-S3-T06)
  - `startTestProvider` in `tests/provider.ts`: `startTestProvider(): Promise<TestProvider>` (M1-S3-T04)
  - `makeSubscription` in `tests/webpush-subscription.ts`: `makeSubscription(endpoint: string): { subscription: { endpoint: string; keys: { p256dh: string; auth: string } }; privateKey: Buffer; publicKey: Buffer; authSecret: Buffer }` (M1-S3-T06b)
  - `decryptPayload` in `tests/webpush-subscription.ts`: `decryptPayload(body: Buffer, privateKey: Buffer, publicKey: Buffer, authSecret: Buffer): string` (M1-S3-T06b)
  - `loadPage` in `tests/web-app-page.ts`: `loadPage(): PageHarness` (M2-S1-T02)
  - `loadWorker` in `tests/web-app-worker.ts`: `loadWorker(): WorkerHarness` (M2-S1-T05)

**Goal.** A script shows the web app from the files of the gateway to the notification of the service worker. It sends a push notification through the `web-push` package and decrypts it.

**Steps**
1. Create `scripts/demo-m2.ts`. The script starts a test issuer, a test provider and the app with a temporary data directory, a publish credential, a manual clock and the transport `{ ca: provider.ca, resolve: () => Promise.resolve(["93.184.216.34"]), agent: provider.agent }`.
2. The script generates a VAPID key pair with `generateVAPIDKeys` of the `web-push` package and writes the private key into a file of mode `0600`. It sets `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY_FILE`, `VAPID_SUBJECT` `mailto:ops@example.org` and `WEBPUSH_ENDPOINT_ALLOWLIST` `localhost`.
3. It sends a `GET` request to each path of the table with the header `X-Forwarded-Proto: https`, and it prints `web app files served`.
4. It registers the device `a2-device-1` for `a2` with the platform `webpush`, the header `Authorization: Bearer <token>`, a device public key of 32 bytes and the subscription of `makeSubscription(provider.webpushUrl)`, and it prints `device registered with status 201`.
5. It sends a publish request to `a2` on the topic `alerts` with the display text `display-marker-4` and no session.
6. It advances the clock until the test provider records the Web Push request, decrypts the recorded bytes with `decryptPayload`, and prints `web push notification sent for topic alerts` and `payload text display-marker-4`.
7. It loads `web/sw.js` with `loadWorker`, calls `push` with the decrypted payload, and prints `notification shown with title New message`.
8. It stops the app and the test provider and exits with code 0.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| (none) | | The commands of Acceptance show the result. |

**Acceptance**

```sh
bun run scripts/demo-m2.ts
bun run check
```

Expected: `web push notification sent for topic alerts`; exit code 0.

**Done when**
- [ ] `scripts/demo-m2.ts` writes no token, no secret and no private key.
- [ ] `scripts/demo-m2.ts` prints no endpoint of a subscription.

## Carried

None.

## Not by test

| Requirement | How it is verified |
| --- | --- |
| WEB-7 | A person opens the web app from the Home Screen of an iPhone with iOS 16.4 or later and sees the control `Enable notifications` and no install message. |
| WEB-8 | A person opens the page in a Safari tab on an iPhone with iOS 16.4 or later and sees `Add this website to your Home Screen, then open it from there.` and no control. |
| WEB-8 | A person opens the page in a Safari tab on an iPad with iPadOS 16.4 or later and sees `Add this website to your Home Screen, then open it from there.` and no control. |
| WEB-12 | A person opens the web app from the Home Screen, sees no permission request, taps `Enable notifications` and gets the permission request of iOS. |
| WEB-13 | A person taps `Enable notifications` on an iPhone, denies the permission and sees `Notifications are off. Turn them on in Settings.` and no control. |
| WEB-14 | A person grants the permission on an iPhone, and the gateway receives one device registration for the first open and one for the second open. |
| WEB-19 | A person with an iPhone on iOS 16.4 grants the permission, and the gateway receives a registration whose `public_key` has 32 bytes. |
| WEB-24 | A person sends three push notifications to the web app on an iPhone and sees three notifications, and the permission stays. |
| WEB-27 | A person taps a notification on an iPhone, and the web app opens or comes to the front. |

## Sprint check

```sh
bun run check
bun test tests/web-app-manifest.test.ts tests/web-app-files.test.ts tests/web-app-state.test.ts tests/web-app-subscribe.test.ts tests/web-app-register.test.ts tests/web-app-worker.test.ts
```

Expected: exit code 0; `0 fail`.

## Demonstration

A person runs the script of the sprint and watches a push notification go from a publish request to the notification of the service worker.

```sh
bun run scripts/demo-m2.ts
```

Expected: `web push notification sent for topic alerts` and `notification shown with title New message`.

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M2-S1-T01 | none | The manifest, the icons and the page are static files. |
| M2-S1-T01b | none | The static routes are a plain module over the router. |
| M2-S1-T02 | none | The states of the page are plain functions over the browser objects. |
| M2-S1-T03 | none | The permission and the subscription use the Push API of the browser. |
| M2-S1-T04 | none | The key pair uses a small X25519 implementation in the page. |
| M2-S1-T05 | none | The service worker is a classic script with two listeners. |
| M2-S1-T06 | none | The demonstration script needs no skill. |
