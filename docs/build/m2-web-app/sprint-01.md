# M2-S1 The web app and its sign-in

Milestone: M2 web app
Sprint: M2-S1
Depends on: M1-S5
Requirements: WEB 1-18, 20-21, 23-47; SEC 33-35
Specifications: docs/specs/web-app/web-app.md, docs/specs/security/security-controls.md
Tasks: 12
New dependencies: none

## Goal

The gateway serves the files of the web app and signs the person in with the authorization code flow of the token issuer.
The page shows its state, asks for the notification permission from a tap, subscribes and registers a notifier.
The service worker shows a notification for every push, and a script shows a notification from a publish request.

## Prerequisites

The sprint M1-S5 is merged, and its tests pass.

```sh
bun install
bun run check
```

Expected: exit code 0; exit code 0

## Deliveries

- D1: The gateway serves the page, the manifest, the service worker, the icons and the VAPID public key (M2-S1-T01, M2-S1-T06)
- D2: The page shows its state and asks for the permission from a tap (M2-S1-T02, M2-S1-T02b, M2-S1-T03)
- D3: The page subscribes and registers the device with the cookie of its sign-in session (M2-S1-T04, M2-S1-T08)
- D4: The service worker shows a notification for every push (M2-S1-T05)
- D5: The gateway signs the person in with a bound connection token and keeps it in memory (M2-S1-T07, M2-S1-T07b, M2-S1-T07c)
- D6: The demonstration script shows a notification from a publish request (M2-S1-T08)
- D7: The gateway tells the page whether it has a sign-in session (M2-S1-T09)
- D8: The gateway redirects a failed sign-in to /?signin=failed and the page shows it (M2-S1-T02b, M2-S1-T07c, M2-S1-T09)

## Tasks

### M2-S1-T01 Create the manifest and the icons

- Size: medium
- Depends on: none
- Implements: WEB-4, WEB-5
- Read: docs/specs/web-app/web-app.md section 4.1 "The files of the web app"; docs/specs/web-app/web-app.md section 4.3 "The Home Screen on iOS"
- Files: create `src/webapp/public/manifest.json`; create `src/webapp/public/icons/icon-192.png`; create `src/webapp/public/icons/icon-512.png`; create `scripts/make-icons.ts`; create `tests/webapp-manifest.test.ts`
- Gives: none
- Uses: none

**Goal.** The web app has a manifest that makes it a Home Screen web app. It has two icons of the sizes that a Home Screen needs.

**Steps**
1. Create `src/webapp/public/manifest.json`. The manifest has `name` `Symurg`, `short_name` `Symurg`, `display` `standalone`, `start_url` `/` and `scope` `/`.
2. The manifest has two icons with `purpose` `any`: `/icons/icon-192.png` of 192 by 192 pixels and `/icons/icon-512.png` of 512 by 512 pixels.
3. Create `scripts/make-icons.ts`. The script writes the two PNG files with the built-in compression of the runtime, and it keeps each file small.
4. Run the script one time to create `src/webapp/public/icons/icon-192.png` and `src/webapp/public/icons/icon-512.png`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-4: the manifest is standalone with the start URL /` | `tests/webapp-manifest.test.ts` | The manifest has `display` `standalone`, `start_url` `/` and `scope` `/`. |
| `WEB-5: the manifest has its name and two icons` | same | The manifest has `name`, `short_name` and two icons with `purpose` `any`, and the two files are PNG images of 192 and 512 pixels. |

**Acceptance**

```sh
bun test tests/webapp-manifest.test.ts
bun run check
```

Expected: `2 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `scripts/make-icons.ts` writes the two icons and no other file.
- [ ] The icons hold no text and no personal data.

### M2-S1-T02 Show the state of the page

- Size: medium
- Depends on: M2-S1-T01
- Implements: WEB-6, WEB-7, WEB-8, WEB-9, WEB-10, WEB-11, WEB-13, WEB-38
- Read: docs/specs/web-app/web-app.md section 4.3 "The Home Screen on iOS"; docs/specs/web-app/web-app.md section 4.4 "The states of the page"; docs/specs/web-app/web-app.md section 4.5 "The permission, the subscription and the registration"
- Files: create `src/webapp/public/index.html`; create `src/webapp/public/app.js`; create `tests/webapp-page.ts`; create `tests/webapp-state.test.ts`
- Gives:
  - `PageOptions` in `tests/webapp-page.ts`: `interface PageOptions { userAgent?: string; platform?: string; touchPoints?: number; standalone?: boolean; pushApi?: boolean; permission?: string; session?: boolean; vapidKey?: string; subscription?: unknown; registrationStatus?: number }`
  - `TestPage` in `tests/webapp-page.ts`: `interface TestPage { load(): Promise<void>; state(): string; message(): string; control(): string | null; tap(): Promise<void>; location(): string; requests(): TestPageRequest[] }`
  - `TestPageRequest` in `tests/webapp-page.ts`: `interface TestPageRequest { path: string; method: string; headers: Record<string, string>; body: string }`
  - `startTestPage` in `tests/webapp-page.ts`: `startTestPage(options: PageOptions): Promise<TestPage>`
- Uses: none

**Goal.** The page finds its state from the browser, the Home Screen and the sign-in session. It shows the message and the control of that state.

**Steps**
1. Create `src/webapp/public/index.html`. The head links the manifest at `/manifest.json` and holds a `meta` element with the name `signin-session` and the content `no`, the page has one element for the message and one button, and it loads the script `/app.js`.
2. Create `src/webapp/public/app.js`. The script finds iOS in the User-Agent string, and it treats `navigator.platform` `MacIntel` with more than one touch point as iOS. It reads the sign-in session from the element `signin-session`: the page has a session only if the content is `yes`.
3. The page treats the web app as installed if `navigator.standalone` is true or the media query `(display-mode: standalone)` matches.
4. A browser has the Push API if `Notification` is defined, `navigator.serviceWorker` exists and `PushManager` exists in `window`.
5. The page uses the first row of table 2 of the web app specification whose condition is true: `install`, `unsupported`, `signin`, `denied`, `ready`. It shows the message of the row, and the control of the row: none for `install`, `unsupported` and `denied`, `Sign in` for `signin`, and `Enable notifications` for `ready`. The row `signin_failed` is in M2-S1-T02b.
6. The page shows the control `Enable notifications` only after the service worker is registered with the scope `/` and the VAPID public key is loaded from `/vapid-public-key.json`.
7. A tap on the control `Sign in` sends the person to `/auth/login`.
8. Create `tests/webapp-page.ts` with `PageOptions`, `TestPageRequest`, `TestPage` and `startTestPage`. The helper loads the page and its script with fake browser objects, so a test sets the user agent, the permission, the content of the element `signin-session` and the answers of the gateway. `location` gives the address that the page sent the person to.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-6: the page links its manifest and registers the service worker` | `tests/webapp-state.test.ts` | The head of the page has a link to `/manifest.json`, and the script calls the registration of the service worker with `/sw.js` and the scope `/`. |
| `WEB-7: an installed web app on iOS is not in the state install` | same | With an iPhone user agent and `standalone` true, the state is `signin`, and the message is not the install message. |
| `WEB-8: iOS outside the Home Screen shows the install steps` | same | With an iPhone user agent and `standalone` false, the state is `install`, the message is `Add this website to your Home Screen, then open it from there.` and there is no control. |
| `WEB-9: a browser without the Push API is unsupported` | same | Without `PushManager`, the state is `unsupported`, the message is `This browser cannot receive push notifications.` and there is no control. |
| `WEB-38: a page without a sign-in session shows the sign-in control` | same | Without a session, the state is `signin`, the message is `Sign in to receive notifications.` and the control is `Sign in`. A tap on the control gives the location `/auth/login`. |
| `WEB-13: the permission denied shows the message and no control` | same | With the permission `denied`, the state is `denied`, the message is `Notifications are off. Turn them on in Settings.` and there is no control. |
| `WEB-10: the permission default shows the control and the message` | same | With a session and the permission `default`, the state is `ready`, the control is `Enable notifications` and the message is `Tap Enable notifications. Your device then asks for the permission.` |
| `WEB-11: the control appears after the service worker and the key` | same | While the answer of `/vapid-public-key.json` is pending, the control is absent, and after the answer the state is `ready`. |

**Acceptance**

```sh
bun test tests/webapp-state.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The script of the page holds no inline script, so the content security policy of the page needs no exception.
- [ ] The page sends no request besides the registration of the service worker and the VAPID public key before a tap.
- [ ] The page reads no cookie, because the cookie of the sign-in session is `HttpOnly`.

### M2-S1-T02b Show the state of a failed sign-in

- Size: small
- Depends on: M2-S1-T02
- Implements: WEB-47
- Read: docs/specs/web-app/web-app.md section 4.4 "The states of the page"; docs/specs/web-app/web-app.md section 4.5 "The permission, the subscription and the registration"
- Files: change `src/webapp/public/index.html`; change `src/webapp/public/app.js`; change `tests/webapp-page.ts`; create `tests/webapp-signin-failed.test.ts`
- Gives:
  - `PageOptions` in `tests/webapp-page.ts`: `interface PageOptions { userAgent?: string; platform?: string; touchPoints?: number; standalone?: boolean; pushApi?: boolean; permission?: string; session?: boolean; signinFailed?: boolean; vapidKey?: string; subscription?: unknown; registrationStatus?: number }`
- Uses:
  - `startTestPage` in `tests/webapp-page.ts`: `startTestPage(options: PageOptions): Promise<TestPage>` (M2-S1-T02)

**Goal.** The page shows the message and the control of a failed sign-in. The person can then try again without a reload.

**Steps**
1. Change `src/webapp/public/index.html`: the head holds a second `meta` element with the name `signin-failed` and the content `no`.
2. Change `src/webapp/public/app.js`: the script reads the element `signin-failed`. The page treats the token request of the sign-in as failed only if the content is `yes`.
3. The page uses the row `signin_failed` of table 2 after the row `unsupported` and before the row `signin`. The state is `signin_failed`, the message is `Sign in failed. Try again.` and the control is `Sign in`.
4. A tap on the control in the state `signin_failed` sends the person to `/auth/login`.
5. Change `tests/webapp-page.ts`: `PageOptions` has the field `signinFailed`, and the helper sets the content of the element `signin-failed` from it.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-47: a failed token request shows its message and its control` | `tests/webapp-signin-failed.test.ts` | With the content `yes` in the element `signin-failed` and no session, the state is `signin_failed`, the message is `Sign in failed. Try again.` and the control is `Sign in`. |
| `WEB-47: a tap on the control of the failed sign-in goes to the sign-in` | same | A tap on the control in the state `signin_failed` gives the location `/auth/login`. |
| `WEB-47: the state install comes before the state signin_failed` | same | With an iPhone user agent, `standalone` false and the content `yes` in the element `signin-failed`, the state is `install`. |

**Acceptance**

```sh
bun test tests/webapp-signin-failed.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The page shows the control `Sign in` in the state `signin_failed` before the service worker is registered.
- [ ] The script of the page reads no query of its own, because the gateway tells the page the state.

### M2-S1-T03 Ask for the permission from a tap

- Size: small
- Depends on: M2-S1-T02
- Implements: WEB-12, WEB-15, WEB-16
- Read: docs/specs/web-app/web-app.md section 4.5 "The permission, the subscription and the registration"
- Files: change `src/webapp/public/app.js`; create `tests/webapp-subscribe.test.ts`
- Gives: none
- Uses: none

**Goal.** The page asks for the notification permission only from a tap on its control. It then subscribes with the VAPID public key of the gateway and replaces a subscription that the browser refuses or that has expired.

**Steps**
1. Change `src/webapp/public/app.js`: a tap on the control `Enable notifications` calls the request of the permission. The page asks for the permission only from that tap.
2. If the browser grants the permission, the page subscribes with `userVisibleOnly` true and the VAPID public key of the gateway as the application server key.
3. If the browser refuses the subscription, or if the subscription has an `expirationTime` in the past, the page removes the subscription and subscribes again.
4. The page keeps its device identifier in the local storage of the browser. It generates the identifier on the first open, and the identifier matches `[A-Za-z0-9_-]{8,64}`.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-12: the permission is requested only from a tap` | `tests/webapp-subscribe.test.ts` | Without a tap the page does not call the request of the permission, and after a tap on `Enable notifications` it calls it one time. |
| `WEB-15: the subscription uses the VAPID key of the gateway` | same | The options of the subscription have `userVisibleOnly` true and the application server key of `/vapid-public-key.json`. |
| `WEB-16: a refused subscription is replaced` | same | When the browser refuses the subscription one time, the page calls `unsubscribe` one time and subscribes again, and it registers the second subscription. |
| `WEB-16: an expired subscription is replaced` | same | With a subscription whose `expirationTime` is in the past, the page removes it and subscribes again. |

**Acceptance**

```sh
bun test tests/webapp-subscribe.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The page shows no permission request of its own before the tap.
- [ ] The device identifier is generated in the browser and is not derived from the account.

### M2-S1-T04 Register the notifier of the page

- Size: medium
- Depends on: M2-S1-T03
- Implements: WEB-14, WEB-17, WEB-18, WEB-20, WEB-21, WEB-23, WEB-39
- Read: docs/specs/web-app/web-app.md section 4.5 "The permission, the subscription and the registration"; docs/specs/web-app/web-app.md section 4.4 "The states of the page"
- Files: change `src/webapp/public/app.js`; create `tests/webapp-register.test.ts`
- Gives: none
- Uses: none

**Goal.** Each time the page opens with the permission granted, it registers a notifier with the cookie of its sign-in session. The page holds no connection token.

**Steps**
1. Change `src/webapp/public/app.js`: each time the page opens with the permission `granted`, and each time the permission becomes `granted`, the page subscribes and registers the device.
2. The registration is a `POST` request to `/v1/webapp/registration` with the cookie of the sign-in session, the device identifier, the platform `webpush` and the subscription as the `token`. The request has no `Authorization` header.
3. The page stores no connection token in the browser: not in a cookie that the page can read, not in the local storage and not in the page.
4. If the gateway answers with status 200 or 201, the state is `on` and the message is `Notifications are on for this device.`. With another status, the state is `failed`, the message is `The registration failed. Try again.` and the control `Enable notifications` is shown.
5. A tap on the control in the state `failed` registers the device again.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-14: the page registers at each open with the permission granted` | `tests/webapp-register.test.ts` | Two opens of the page with the permission `granted` make two registration requests. |
| `WEB-17: the registration carries the subscription` | same | The body of the registration has the platform `webpush` and the `token` with the `endpoint` and the `keys` of the subscription. |
| `WEB-18: the registration uses the cookie and no Authorization header` | same | The request to `/v1/webapp/registration` has the cookie `__Host-session` and no `Authorization` header. |
| `WEB-20: the device identifier stays the same` | same | The second registration has the same `device_id` as the first, and the gateway answers with status 200. |
| `WEB-21: the state on shows its message` | same | With the answer 201, the state is `on` and the message is `Notifications are on for this device.` |
| `WEB-23: a failed registration shows the control` | same | With the answer 400, the state is `failed`, the message is `The registration failed. Try again.` and the control is `Enable notifications`. A tap registers again. |
| `WEB-39: the page stores no connection token` | same | The document, the cookies that the page can read and the local storage hold no token, and no request of the page has an `Authorization` header. |

**Acceptance**

```sh
bun test tests/webapp-register.test.ts
bun run check
```

Expected: `7 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The page sends the subscription and the device identifier, and no account identifier.
- [ ] The registration uses the same origin as the page, so no cross origin request leaves the browser.

### M2-S1-T05 Show the notification and handle a tap

- Size: medium
- Depends on: M2-S1-T01
- Implements: WEB-24, WEB-25, WEB-26, WEB-27
- Read: docs/specs/web-app/web-app.md section 4.6 "The display of a push notification"
- Files: create `src/webapp/public/sw.js`; create `tests/webapp-worker.ts`; create `tests/webapp-worker.test.ts`
- Gives:
  - `TestNotification` in `tests/webapp-worker.ts`: `interface TestNotification { title: string; body: string }`
  - `TestWorker` in `tests/webapp-worker.ts`: `interface TestWorker { push(payload: unknown): Promise<TestNotification[]>; click(): Promise<string>; openWindow(): void }`
  - `startTestWorker` in `tests/webapp-worker.ts`: `startTestWorker(): Promise<TestWorker>`
- Uses: none

**Goal.** The service worker shows a notification for every push, also for a payload that it cannot read. A tap on the notification brings the web app to the front.

**Steps**
1. Create `src/webapp/public/sw.js`. The service worker listens to the `push` event and to the `notificationclick` event.
2. For each `push` event it shows a notification with the title `New message` and the `text` field of the payload as its body. It shows a notification for every push, also for a payload that it cannot read.
3. If the payload is not a JSON object with a `text` field, the body is `You have a new message.`.
4. A tap on the notification focuses an open window of the web app, or opens the start URL `/` when no window is open.
5. Create `tests/webapp-worker.ts` with `TestNotification`, `TestWorker` and `startTestWorker`. The helper loads the service worker with fake objects for `self`, the clients and the registration.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-24: every push event shows a notification` | `tests/webapp-worker.test.ts` | Three `push` events show three notifications. |
| `WEB-25: the notification has the title and the text of the payload` | same | The payload `{"text":"Build finished"}` gives a notification with the title `New message` and the body `Build finished`. |
| `WEB-26: a payload that cannot be read gives the generic body` | same | The payload `hello` and the payload `{"other":1}` each give the body `You have a new message.` |
| `WEB-27: a tap focuses or opens the web app` | same | With an open window, a tap focuses it and gives the result `focus`. Without a window, a tap opens the URL `/`. |

**Acceptance**

```sh
bun test tests/webapp-worker.test.ts
bun run check
```

Expected: `4 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The service worker shows a notification in the handler of the push event and not later.
- [ ] The service worker reads no field of the payload besides `text`.

### M2-S1-T06 Serve the files of the web app

- Size: medium
- Depends on: M2-S1-T01, M2-S1-T02, M2-S1-T05
- Implements: WEB-1, WEB-2, WEB-3, SEC-33, SEC-34
- Read: docs/specs/web-app/web-app.md section 4.1 "The files of the web app"; docs/specs/security/security-controls.md section 4.1 "Secure by default"
- Files: create `src/webapp/routes.ts`; change `src/server.ts`; create `tests/webapp-files.test.ts`
- Gives:
  - `WebappFile` in `src/webapp/routes.ts`: `interface WebappFile { path: string; contentType: string; body: Uint8Array }`
  - `loadWebappFiles` in `src/webapp/routes.ts`: `loadWebappFiles(dir: string): Promise<Map<string, WebappFile>>`
  - `webappRoutes` in `src/webapp/routes.ts`: `webappRoutes(config: Config, files: Map<string, WebappFile>): Route[]`
- Uses:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)

**Goal.** The gateway serves the page, the script, the manifest, the service worker, the icons and the VAPID public key. Every file has the security headers of the specification.

**Steps**
1. Create `src/webapp/routes.ts` with `WebappFile`, `loadWebappFiles` and `webappRoutes`. The routes serve each file of table 1 of the web app specification at its path with its content type, and the script at `/app.js` with the content type `text/javascript`.
2. The path `/vapid-public-key.json` answers a JSON object with the key `public_key`. The path `/` serves `index.html`.
3. A file of the web app is served only on an encrypted connection. A request on a plain connection gets status 403.
4. Every file of the web app is served with the headers `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`.
5. The page is served with the header `Content-Security-Policy` and the value `default-src 'self'`. The script is a file of the same origin, so the policy needs no exception.
6. Change `src/server.ts`: it loads the files from `src/webapp/public` at start and adds the routes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-1: each file is served with its content type` | `tests/webapp-files.test.ts` | A `GET` request for each path of table 1 gets status 200 and the content type of the table. |
| `WEB-2: the VAPID public key is served as JSON` | same | A `GET` request for `/vapid-public-key.json` gives a JSON object with the key `public_key` and the configured key. |
| `WEB-3: a file on a plain connection gets 403` | same | With `secure` false, a `GET` request for `/` gets status 403. |
| `SEC-33: each file has the security headers` | same | A `GET` request for `/` has the headers `X-Content-Type-Options: nosniff` and `Referrer-Policy: no-referrer`. |
| `SEC-34: the page has the content security policy` | same | A `GET` request for `/` has the header `Content-Security-Policy` with the value `default-src 'self'`. |

**Acceptance**

```sh
bun test tests/webapp-files.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] `src/webapp/routes.ts` reads no file after the start.
- [ ] The routes of the web app are not behind the check of a connection token.

### M2-S1-T07 Sign the person in through the gateway

- Size: medium
- Depends on: M2-S1-T06
- Implements: WEB-28, WEB-29, WEB-30, WEB-31, WEB-32, WEB-33, WEB-37, SEC-35
- Read: docs/specs/web-app/web-app.md section 4.2 "The sign-in"; docs/specs/security/security-controls.md section 4.2 "Secrets"
- Files: create `src/webapp/signin.ts`; change `src/server.ts`; change `tests/issuer.ts`; create `tests/webapp-signin.test.ts`
- Gives:
  - `SigninSession` in `src/webapp/signin.ts`: `interface SigninSession { id: string; token: string; claims: TokenClaims; createdAt: number }`
  - `SigninSessions` in `src/webapp/signin.ts`: `interface SigninSessions { create(token: string, claims: TokenClaims): string; get(id: string): SigninSession | undefined; remove(id: string): void; size(): number }`
  - `createSigninSessions` in `src/webapp/signin.ts`: `createSigninSessions(clock: Clock, random: (bytes: number) => Uint8Array): SigninSessions`
  - `sessionOf` in `src/webapp/signin.ts`: `sessionOf(request: Request, sessions: SigninSessions): SigninSession | undefined`
  - `signinRoutes` in `src/webapp/signin.ts`: `signinRoutes(sessions: SigninSessions, config: Config, keys: IssuerKeys, fetchFn: typeof fetch, random: (bytes: number) => Uint8Array, clock: Clock): Route[]`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `TokenClaims` in `src/auth/tokens.ts`: `interface TokenClaims { subject: string; audience: string; scopes: string[]; expiresAt: number; notBefore: number; jkt: string }` (M1-S1-T07)

**Goal.** The gateway signs the person in with the authorization code flow of the token issuer. The connection token stays in the memory of the gateway, and the browser receives only a cookie.

**Steps**
1. Create `src/webapp/signin.ts` with `SigninSession`, `SigninSessions`, `createSigninSessions`, `sessionOf` and `signinRoutes`. `sessionOf` reads the cookie `__Host-session` of a request and gives its session or `undefined`. The sign-in sessions are in memory: a map from a random identifier to the connection token and its claims. They are not in the data directory.
2. The route `GET /auth/login` redirects to the authorization endpoint of the token issuer. The redirect carries the client identifier, the redirect URI, a `state`, a `nonce` and a `code_challenge` with the method `S256`.
3. The gateway keeps the `state`, the `nonce` and the code verifier of the sign-in request in memory for 5 minutes.
4. The route `GET /auth/callback` checks that the `state` matches a sign-in request, and exchanges the code at the token endpoint with the code verifier, the client secret and the redirect URI. A callback whose `state` does not match gets status 400. The limits of the token request and the answers of a failed token request are in M2-S1-T07c.
5. The gateway verifies the connection token, creates a sign-in session and sets the cookie `__Host-session` with the attributes `Secure`, `HttpOnly`, `SameSite=Lax` and `Path=/`. The token is not sent to the browser.
6. The route `POST /auth/logout` reads the session of the request with `sessionOf`, deletes the sign-in session and the cookie, and answers status 204.
7. Change `tests/issuer.ts`: the test issuer serves the authorization endpoint and the token endpoint of the authorization code flow. The token endpoint binds the connection token to the key of the `DPoP` header, or to a test key without that header. An option returns a token without the claim or with another key.
8. Change `src/server.ts`: it creates the sign-in sessions and adds their routes.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-28: the login path redirects to the authorization endpoint` | `tests/webapp-signin.test.ts` | A `GET` request to `/auth/login` answers status 302 with a `Location` that starts with the authorization endpoint of the issuer. |
| `WEB-29: the redirect carries the parameters of the request` | same | The `Location` has the parameters `client_id`, `redirect_uri`, `state`, `nonce` and `code_challenge`, and the method is `S256`. |
| `WEB-30: the callback exchanges the code` | same | The test issuer receives at its token endpoint the parameters `code`, `code_verifier`, `client_secret` and `redirect_uri`. |
| `WEB-31: a callback with another state gets 400` | same | A callback with a `state` that no sign-in request made gets status 400. |
| `WEB-32: the cookie has its attributes` | same | The answer of the callback sets the cookie `__Host-session` with `Secure`, `HttpOnly`, `SameSite=Lax` and `Path=/`. |
| `WEB-33: the token is not sent to the browser` | same | The body and the headers of the answer of the callback do not contain the string `token-marker-1`, and the value of the cookie is not the token. |
| `WEB-37: the logout deletes the session and the cookie` | same | After `POST /auth/logout`, the answer deletes the cookie and the session is gone. |
| `SEC-35: a sign-in session is not in the data directory` | same | After a sign-in, no file of the data directory contains the identifier of the session or the string `token-marker-1`, and the sessions of a new gateway process hold no session for that identifier. |

**Acceptance**

```sh
bun test tests/webapp-signin.test.ts
bun run check
```

Expected: `8 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The identifier of a sign-in session has 32 random bytes and is not derived from the token.
- [ ] A sign-in request that is older than 5 minutes is removed from memory.

### M2-S1-T07b Bind the sign-in token to the gateway

- Size: medium
- Depends on: M2-S1-T07
- Implements: WEB-40, WEB-41
- Read: docs/specs/web-app/web-app.md section 4.2 "The sign-in"; docs/specs/connection/connection.md section 4.4 "The proof of possession"
- Files: change `src/auth/dpop.ts`; change `src/webapp/signin.ts`; create `tests/webapp-binding.test.ts`
- Gives:
  - `createProof` in `src/auth/dpop.ts`: `createProof(key: CryptoKey, method: string, url: string, token: string | undefined, clock: Clock, random: (bytes: number) => Uint8Array): Promise<string>`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `jwkThumbprint` in `src/auth/dpop.ts`: `jwkThumbprint(jwk: JsonWebKey): Promise<string>` (M1-S1-T08)
  - `verifyToken` in `src/auth/tokens.ts`: `verifyToken(token: string, config: Config, keys: IssuerKeys, clock: Clock): Promise<Outcome<TokenClaims>>` (M1-S1-T07)

**Goal.** The gateway sends a proof of possession with the token request of the sign-in. It creates a sign-in session only for a connection token that is bound to the key of that proof.

**Steps**
1. Change `src/auth/dpop.ts`: add `createProof`. It signs a JWT of the type `dpop+jwt` with the key, and its header carries the public key. The claims are `jti`, `htm`, `htu` and `iat`, and `ath` when the caller gives a connection token.
2. Change `src/webapp/signin.ts`: the route `GET /auth/login` generates a key pair and keeps it in memory with the `state`, the `nonce` and the code verifier.
3. The route `GET /auth/callback` sends the proof of `createProof` for the method `POST` and the URL of the token endpoint with the exchange of the code.
4. The callback verifies the connection token with `verifyToken` and compares the `jkt` of its claims with the thumbprint of the key of the sign-in request, which `jwkThumbprint` computes. A token without a `cnf.jkt` claim, or with another thumbprint, gets status 401, sets no cookie and creates no sign-in session.
5. The key of a sign-in request is removed from memory with the sign-in request.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-40: the token request carries a proof of possession` | `tests/webapp-binding.test.ts` | The test issuer receives at its token endpoint a `DPoP` header whose proof is valid for the method `POST` and the URL of the token endpoint. |
| `WEB-41: a token without a cnf claim gets 401` | same | With an issuer that returns a connection token without a `cnf` claim, the callback answers status 401, sets no cookie and creates no sign-in session. |
| `WEB-41: a token bound to another key gets 401` | same | With an issuer that returns a connection token whose `cnf.jkt` is the thumbprint of another key, the callback answers status 401 and sets no cookie. |

**Acceptance**

```sh
bun test tests/webapp-binding.test.ts
bun run check
```

Expected: `3 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The key of a sign-in request and the proof of possession never reach the browser.
- [ ] The callback creates no sign-in session for a token that is not bound to the key of its sign-in request.

### M2-S1-T07c Handle a failed sign-in request

- Size: medium
- Depends on: M2-S1-T07, M2-S1-T07b
- Implements: WEB-43, WEB-44, WEB-45
- Secondary: SEC-26
- Read: docs/specs/web-app/web-app.md section 4.2 "The sign-in"; docs/specs/security/security-controls.md section 4.5 "Revocation of an account"
- Files: change `src/webapp/signin.ts`; change `src/server.ts`; change `tests/issuer.ts`; create `tests/webapp-signin-failure.test.ts`
- Gives:
  - `signinRoutes` in `src/webapp/signin.ts`: `signinRoutes(sessions: SigninSessions, config: Config, keys: IssuerKeys, fetchFn: typeof fetch, random: (bytes: number) => Uint8Array, clock: Clock, revocations: Revocations): Route[]`
- Uses:
  - `Clock` in `src/clock.ts`: `interface Clock { now(): number }` (M1-S1-T01)
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `IssuerKeys` in `src/auth/issuer.ts`: `interface IssuerKeys { keys(kid: string): Promise<Outcome<CryptoKey[]>>; refresh(): Promise<Outcome<void>>; sweep(): Promise<void>; readable(): boolean }` (M1-S1-T06)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `SigninSessions` in `src/webapp/signin.ts`: `interface SigninSessions { create(token: string, claims: TokenClaims): string; get(id: string): SigninSession | undefined; remove(id: string): void; size(): number }` (M2-S1-T07)

**Goal.** The gateway gives the token request of the sign-in a timeout and makes no second attempt. A failed token request and a revoked account create no sign-in session.

**Steps**
1. Change `src/webapp/signin.ts`: the route `GET /auth/callback` makes one attempt at the token endpoint and does not retry it. The token request carries the signal of `AbortSignal.timeout(config.signinTimeoutSeconds * 1000)`. The route reads the setting `SIGNIN_TIMEOUT_SECONDS` from the configuration.
2. If the token request fails before an answer, if the token endpoint does not answer in `signinTimeoutSeconds` seconds, or if it answers with a status that is not 200, the callback creates no sign-in session and sets no cookie. The callback then answers status 302 with the `Location` `/?signin=failed`.
3. The callback removes the sign-in request and its key from memory when it creates no sign-in session.
4. The callback asks the revocations whether the account of the connection token is revoked before it creates the sign-in session. A revoked account gets status 403, and the callback creates no sign-in session and sets no cookie.
5. Change `src/server.ts`: it passes the revocations to `signinRoutes`.
6. Change `tests/issuer.ts`: an option makes the token endpoint answer with status 500, another option makes it never answer, and a third option makes it refuse the connection. The token endpoint counts the token requests that it receives.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-43: the token endpoint gets one request` | `tests/webapp-signin-failure.test.ts` | With a test issuer whose token endpoint answers with status 500, the log of the issuer holds one token request, and the callback creates no sign-in session. |
| `WEB-44: the token request ends after 10 seconds` | same | With a test issuer whose token endpoint does not answer, the token request ends 10 seconds after it starts, and the callback creates no sign-in session. The test sets a timeout of 15 seconds. |
| `WEB-45: an error answer redirects to the failed sign-in` | same | With a test issuer whose token endpoint answers with status 500, the answer of the callback has status 302, the `Location` `/?signin=failed` and no `Set-Cookie` header. |
| `WEB-45: a timeout redirects to the failed sign-in` | same | With a test issuer whose token endpoint does not answer, the answer of the callback has status 302, the `Location` `/?signin=failed` and no `Set-Cookie` header. |
| `WEB-45: a refused connection redirects to the failed sign-in` | same | With a test issuer whose token endpoint refuses the connection, the answer of the callback has status 302, the `Location` `/?signin=failed` and no `Set-Cookie` header. |
| `SEC-26: a callback for a revoked account gets 403` | same | After the revocation of the account of the connection token, the callback answers status 403, sets no cookie and creates no sign-in session. |

**Acceptance**

```sh
bun test tests/webapp-signin-failure.test.ts
bun run check
```

Expected: `6 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The gateway sends no second request to the token endpoint.
- [ ] A callback that creates no sign-in session leaves no sign-in request and no key in memory.

### M2-S1-T08 Register a notifier for a sign-in session

- Size: medium
- Depends on: M2-S1-T04, M2-S1-T07
- Implements: WEB-34, WEB-35, WEB-36
- Secondary: SEC-26, SEC-35, PSH-19, PSH-20, PSH-28, PSH-30, PSH-31, PSH-32
- Read: docs/specs/web-app/web-app.md section 4.5 "The permission, the subscription and the registration"; docs/specs/push/push-notifications.md section 4.1 "Device registration"; docs/specs/push/push-notifications.md section 4.8 "The checks of a web push endpoint"; docs/specs/security/security-controls.md section 4.5 "Revocation of an account"
- Files: change `src/webapp/signin.ts`; change `src/server.ts`; create `scripts/demo-m2.ts`; create `tests/webapp-registration.test.ts`
- Gives:
  - `registrationRoute` in `src/webapp/signin.ts`: `registrationRoute(sessions: SigninSessions, devices: Devices, checks: DeviceChecks, revocations: Revocations, audit: Audit, config: Config): Route[]`
- Uses:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Audit` in `src/log/logger.ts`: `type Audit = (event: AuditEvent, account: string, address: string, result: string) => void` (M1-S1-T03)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `Revocations` in `src/auth/revocation.ts`: `interface Revocations { revoke(account: string): Promise<void>; remove(account: string): Promise<void>; isRevoked(account: string): Promise<boolean>; list(): Promise<string[]> }` (M1-S1-T10)
  - `Devices` in `src/devices/devices.ts`: `interface Devices extends DeviceReader { register(account: string, input: RegisterInput): Promise<Outcome<RegisterResult>>; remove(account: string, deviceId: string): Promise<boolean>; touch(account: string, deviceId: string): Promise<void> }` (M1-S2-T01)
  - `DeviceChecks` in `src/devices/routes.ts`: `interface DeviceChecks { subscription(value: unknown): Outcome<unknown>; endpoint(endpoint: string): Promise<Outcome<void>> }` (M1-S5-T04)
  - `SigninSessions` in `src/webapp/signin.ts`: `interface SigninSessions { create(token: string, claims: TokenClaims): string; get(id: string): SigninSession | undefined; remove(id: string): void; size(): number }` (M2-S1-T07)
  - `sessionOf` in `src/webapp/signin.ts`: `sessionOf(request: Request, sessions: SigninSessions): SigninSession | undefined` (M2-S1-T07)

**Goal.** The gateway registers a notifier for the account of a sign-in session with the checks and the storage of the device path. A script shows a notification from a publish request to the service worker.

**Steps**
1. Change `src/webapp/signin.ts`: add `registrationRoute` with the route `POST /v1/webapp/registration`. It reads the sign-in session of the request with `sessionOf`. A request without a valid session gets status 401, and a request whose `Origin` header is not the origin of the gateway gets status 403.
2. A sign-in session whose account is revoked gets status 403 and registers no notifier. The route asks the revocations before it registers.
3. The route runs the checks of the device path on the registration: the subscription check on the `token` and the endpoint check on the endpoint of the subscription. A failure of either check gives status 400.
4. The route registers a notifier for the account of the session through `devices.register` with the device identifier, the platform `webpush`, the `endpoint` and the `keys` of the subscription as the token and no key package. It writes the audit event `device_registered`.
5. The route answers status 201 for a new device and status 200 for a known device. A failure of the registration gives status 400.
6. Change `src/server.ts`: it passes the devices, the checks of the device routes, the revocations and the audit function to the route of the registration.
7. Create `scripts/demo-m2.ts`. The script starts a test push service and a test gateway whose endpoint allowlist holds the host of the test push service, signs in through `/auth/login` and `/auth/callback`, and registers a notifier with a subscription of the test push service.
8. The script opens a session for the service `p1`, creates the service group of the account and `p1`, and publishes a message to the account of the notifier. It prints `web push notification sent for topic alerts` when the test push service receives the request, runs the service worker with the payload, prints `notification shown with title New message`, and stops the gateway.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-34: a registration without a session gets 401` | `tests/webapp-registration.test.ts` | A `POST` request to `/v1/webapp/registration` without a cookie, and with an unknown cookie, get status 401. |
| `WEB-35: another origin gets 403` | same | A request with the `Origin` header `https://evil.example` gets status 403, and a request with the origin of the gateway gets status 201. |
| `WEB-36: the gateway registers a notifier of the account` | same | The device of the registration is a notifier of the account of the sign-in session, and a second registration gets status 200. |
| `PSH-30: the token is the endpoint and the keys` | same | The token of the device in the store has the `endpoint` and the `keys` of the subscription, and no file of the data directory holds the endpoint in clear text. |
| `PSH-28: an invalid subscription gets 400` | same | A registration whose token has no `endpoint`, a `p256dh` key of 64 bytes or an `auth` secret of 15 bytes gets status 400. |
| `PSH-19 PSH-20 PSH-31 PSH-32: an endpoint that is not permitted gets 400` | same | With an empty allowlist, the endpoint `https://push.apple.com/push` gets status 400. With the allowlist `*.push.apple.com`, the endpoint `https://push.example/push` gets status 400. With the allowlist `fcm.googleapis.com`, the endpoint `http://fcm.googleapis.com/push` gets status 400. With the allowlist `127.0.0.1`, the endpoint `https://127.0.0.1/push` gets status 400. With the allowlist `push.example` and a resolver that gives `10.0.0.1` for `push.example`, the endpoint `https://push.example/push` gets status 400. |
| `SEC-26: a registration for a revoked account gets 403` | same | After the revocation of the account of the sign-in session, a registration with its cookie gets status 403, and the account has no device. |
| `SEC-35: the cookie of a restarted gateway gets 401` | same | After a sign-in, a stop of the gateway and a start on the same data directory, a registration with the old cookie gets status 401. |

**Acceptance**

```sh
bun test tests/webapp-registration.test.ts
bun run scripts/demo-m2.ts
bun run check
```

Expected: `8 pass`, `0 fail`; `notification shown with title New message`; exit code 0

**Done when**
- [ ] The route of the registration accepts no connection token in a header.
- [ ] The route of the registration holds no allowlist and no table of addresses of its own.
- [ ] `scripts/demo-m2.ts` writes no token, no key and no secret.

### M2-S1-T09 Tell the page whether it has a sign-in session

- Size: small
- Depends on: M2-S1-T02, M2-S1-T02b, M2-S1-T06, M2-S1-T07
- Implements: WEB-42, WEB-46
- Read: docs/specs/web-app/web-app.md section 4.4 "The states of the page"; docs/specs/web-app/web-app.md section 4.2 "The sign-in"
- Files: change `src/webapp/routes.ts`; change `src/server.ts`; change `tests/webapp-files.test.ts`; create `tests/webapp-session.test.ts`
- Gives:
  - `webappRoutes` in `src/webapp/routes.ts`: `webappRoutes(config: Config, files: Map<string, WebappFile>, sessions: SigninSessions): Route[]`
- Uses:
  - `Config` in `src/config.ts`: `interface Config // every setting of the gateway with its default` (M1-S1-T02)
  - `Route` in `src/http/router.ts`: `interface Route { method: string; path: string; handler: Handler }` (M1-S1-T05)
  - `WebappFile` in `src/webapp/routes.ts`: `interface WebappFile { path: string; contentType: string; body: Uint8Array }` (M2-S1-T06)
  - `SigninSessions` in `src/webapp/signin.ts`: `interface SigninSessions { create(token: string, claims: TokenClaims): string; get(id: string): SigninSession | undefined; remove(id: string): void; size(): number }` (M2-S1-T07)
  - `sessionOf` in `src/webapp/signin.ts`: `sessionOf(request: Request, sessions: SigninSessions): SigninSession | undefined` (M2-S1-T07)

**Goal.** The answer of the path `/` tells the page whether the request has a sign-in session, and whether the token request of the sign-in failed. The page can then show the state `signin`, the state `signin_failed` or the state of a session.

**Steps**
1. Change `src/webapp/routes.ts`: `webappRoutes` takes the sign-in sessions. For the path `/`, the route reads the session of the request with `sessionOf` and serves the page with the content `yes` in the element `signin-session`. Without a session it serves the content `no`.
2. For the path `/`, the route reads the query of the request. If the query holds `signin=failed` and the request has no session, the route serves the content `yes` in the element `signin-failed`. In every other case it serves the content `no`.
3. The answer of `/` keeps the content type and the security headers of the other files and adds the header `Cache-Control: no-store`, so a browser does not reuse the session state of an earlier answer.
4. The other paths of the web app serve their file as it is and carry no session state.
5. Change `src/server.ts`: it passes the sign-in sessions to the routes of the web app.
6. Change `tests/webapp-files.test.ts`: it builds the routes of the web app with the sign-in sessions, so the assertions of the files hold for the new signature.

**Tests**

| Test name | File | Asserts |
| --- | --- | --- |
| `WEB-42: a request without a session gets the state no` | `tests/webapp-session.test.ts` | A `GET` request to `/` without a cookie has status 200, and the body holds `name="signin-session" content="no"`. |
| `WEB-42: a request with a session gets the state yes` | same | After a sign-in through `/auth/login` and `/auth/callback`, a `GET` request to `/` with the cookie `__Host-session` has status 200, and the body holds `name="signin-session" content="yes"`. |
| `WEB-42: an unknown cookie gets the state no` | same | A `GET` request to `/` with the cookie `__Host-session=unknown-id` has status 200, and the body holds `name="signin-session" content="no"`. |
| `WEB-42: the answer of the page is not stored` | same | The answer of a `GET` request to `/` has the header `Cache-Control: no-store`. |
| `WEB-46: the query signin=failed tells the page that the token request failed` | same | A `GET` request to `/?signin=failed` without a cookie has status 200, and the body holds `name="signin-failed" content="yes"` and `name="signin-session" content="no"`. A `GET` request to `/` with the cookie of a session holds `name="signin-failed" content="no"`. A `GET` request to `/?signin=failed` with the cookie of a sign-in session holds `name="signin-failed" content="no"`. |

**Acceptance**

```sh
bun test tests/webapp-session.test.ts
bun run check
```

Expected: `5 pass`, `0 fail`; exit code 0

**Done when**
- [ ] The body of the page holds no identifier of a sign-in session and no connection token.
- [ ] The routes of the web app read the session only for the path `/`.

## Carried

None.

## Not by test

| Requirement | How it is verified |
| --- | --- |
| WEB-7 | The test `WEB-7` of `tests/webapp-state.test.ts` covers the state in a fake browser. On an iPhone with iOS 16.4 or later, a person signs in and opens the web app from the Home Screen. The page shows the control `Enable notifications` and no install message. |
| WEB-8 | The test `WEB-8` of `tests/webapp-state.test.ts` covers the state in a fake browser. On an iPhone with iOS 16.4 or later, a person opens the page in a Safari tab. The page shows `Add this website to your Home Screen, then open it from there.` and no control. An iPad shows the same message. |
| WEB-12 | The test `WEB-12` of `tests/webapp-subscribe.test.ts` covers the tap in a fake browser. On an iPhone, a person opens the web app from the Home Screen and sees no permission request. A tap on `Enable notifications` makes iOS ask for the permission. |
| WEB-13 | The test `WEB-13` of `tests/webapp-state.test.ts` covers the state in a fake browser. On an iPhone, a person taps `Enable notifications` and denies the permission. The page shows `Notifications are off. Turn them on in Settings.` and no control. |
| WEB-14 | The test `WEB-14` of `tests/webapp-register.test.ts` covers the two opens in a fake browser. On an iPhone, a person grants the permission, closes the web app and opens it again. The gateway receives a second registration. |
| WEB-24 | The test `WEB-24` of `tests/webapp-worker.test.ts` covers the push events in a fake worker. On an iPhone, a person sends three push notifications to the web app. The iPhone shows three notifications and keeps the permission. |
| WEB-27 | The test `WEB-27` of `tests/webapp-worker.test.ts` covers the tap in a fake worker. On an iPhone, a person taps a notification. The web app opens or comes to the front. |

## Sprint check

```sh
bun run check
bun test tests/webapp-manifest.test.ts tests/webapp-state.test.ts tests/webapp-signin-failed.test.ts tests/webapp-subscribe.test.ts tests/webapp-register.test.ts tests/webapp-worker.test.ts tests/webapp-files.test.ts tests/webapp-signin.test.ts tests/webapp-binding.test.ts tests/webapp-signin-failure.test.ts tests/webapp-registration.test.ts tests/webapp-session.test.ts
```

Expected: exit code 0; `0 fail`

## Demonstration

A person runs the script of the sprint and watches a notification go from a publish request to the service worker.

```sh
bun run scripts/demo-m2.ts
```

Expected: `web push notification sent for topic alerts` and `notification shown with title New message`

## Skills

Baseline for each task: none.
Sprint list: none

| Task | Skills | Why |
| --- | --- | --- |
| M2-S1-T01 | none | The manifest and the icons are static files. |
| M2-S1-T02 | none | The states of the page are plain functions over the browser objects. |
| M2-S1-T02b | none | The state of a failed sign-in is one more row of the table of states. |
| M2-S1-T03 | none | The permission and the subscription use the Push API of the browser. |
| M2-S1-T04 | none | The registration is a fetch request with the cookie of the session. |
| M2-S1-T05 | none | The service worker is a classic script with two listeners. |
| M2-S1-T06 | none | The static routes are a plain module over the router. |
| M2-S1-T07 | none | The sign-in uses the authorization code flow with the built-in fetch and cryptography. |
| M2-S1-T07b | none | The proof of possession uses the built-in cryptography of the runtime. |
| M2-S1-T07c | none | The timeout and the failure of the token request use the built-in fetch. |
| M2-S1-T08 | none | The registration route and the demonstration script need no skill. |
| M2-S1-T09 | none | The session state of the page is one replacement in the served file. |
