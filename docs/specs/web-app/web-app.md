# Web app

Domain: web-app
Identifier: WEB

## 1. Purpose

This specification tells how a person adds the web app to the Home Screen of an iPhone and receives push notifications with it.
It gives the files of the web app, the sign-in through the gateway, the guidance for the Home Screen and the notification permission.
It also gives the subscription, the registration of the notifier and the display of a push notification.

## 2. Scope

This specification includes:

- the files that the gateway serves for the web app
- the sign-in of the person through the gateway
- the guidance for the Home Screen on iOS
- the notification permission, the subscription and the registration of the page
- the display of a push notification and the tap on a notification

This specification does not include:

- the checks and the storage of a device registration. Push notifications has them: PSH-1 to PSH-9.
- the push payload and the sending of a push notification. Push notifications has them: PSH-10 to PSH-49.
- the check of the connection token. Connection has it: CON-9 to CON-12, CON-31 to CON-34 and CON-41 to CON-54.
- the format, the queue and the delivery of messages. Messaging has them: MSG-1 to MSG-63.
- a session, a message list and the reading of messages. No specification includes them.

## 3. Terms

| Term | Definition |
| --- | --- |
| account | An account is the identity that owns devices and receives messages. |
| connection token | A connection token is the short-lived access token that a member presents to the gateway. |
| device | A device is a client installation that is registered to an account. |
| gateway | The gateway is the server process that accepts sessions and HTTP requests. |
| notification permission | The notification permission is the permission of a web app to show notifications on a device. |
| notifier | A notifier is a device that receives push notifications and holds no key. |
| origin | An origin is the scheme, host and port that a client sends in the `Origin` header of a request. |
| push notification | A push notification is the notice that a provider shows on a device. |
| push payload | A push payload is the data that the gateway sends to a provider for one push notification. |
| service worker | A service worker is the background script of a web app that receives push messages and shows notifications. |
| sign-in session | A sign-in session is the server-side record that links a browser cookie to the connection token of an account. |
| token issuer | The token issuer is the OpenID Connect provider that signs the connection tokens. |
| VAPID | VAPID is the standard that identifies the sender of a Web Push notification with a key pair. |
| web app | The web app is the page and the service worker that the gateway serves for push notifications on a phone. |
| web app manifest | A web app manifest is the JSON file that tells a browser how a website runs as an app from the Home Screen. |
| web push subscription | A web push subscription is the endpoint URL and the keys that a browser gives for push notifications. |

## 4. Concepts

### 4.1 The files of the web app

The gateway serves the files of the web app from its own origin.
Table 1 gives the path and the content type of each file.

Table 1: The files of the web app

| Path | Contents | Content type |
| --- | --- | --- |
| `/` | The page of the web app | `text/html` |
| `/manifest.json` | The web app manifest | `application/manifest+json` |
| `/sw.js` | The service worker | `text/javascript` |
| `/app.js` | The script of the page | `text/javascript` |
| `/icons/icon-192.png` | The icon of 192 by 192 pixels | `image/png` |
| `/icons/icon-512.png` | The icon of 512 by 512 pixels | `image/png` |
| `/vapid-public-key.json` | The VAPID public key of the gateway | `application/json` |

The page links its web app manifest in its head.
The page loads its script from `/app.js`.
The service worker at `/sw.js` has the scope `/`, and that scope covers the page.
A browser registers a service worker only on an `https` origin.

### 4.2 The sign-in

The page holds no connection token.
The gateway signs the person in with the authorization code flow of the token issuer.
The page sends the person to `/auth/login`, and the gateway redirects to the authorization endpoint of the issuer.
The redirect carries the client identifier of the web app, the redirect URI, a `state`, a `nonce` and a `code_challenge`.
The issuer redirects to `/auth/callback` with a code, and the gateway exchanges the code at the token endpoint.
The gateway sends the code verifier, the client secret, the redirect URI and a proof of possession with the exchange.
The issuer binds the connection token to the key of that proof.
The gateway creates no sign-in session for a connection token without a `cnf.jkt` claim, and it answers with status 401.
The gateway then creates a sign-in session and sets a cookie with the name `__Host-session`.
The cookie has the attributes `Secure`, `HttpOnly`, `SameSite=Lax` and `Path=/`.
The sign-in session keeps the connection token in the memory of the gateway, and the page never receives it.
The key of the proof stays in the memory of the gateway, and the page never receives it.
The person ends the sign-in with `POST /auth/logout`, and the gateway deletes the sign-in session and the cookie.

The gateway makes one attempt at the token endpoint and does not retry it.
The gateway ends the token request if the token endpoint does not answer in 10 seconds.
If the token request fails, times out or gets an error answer, the gateway creates no sign-in session.
The gateway then redirects the person to `/?signin=failed`.
The gateway tells the page at `/` that the token request failed when the query holds `signin=failed` and the request has no sign-in session.

### 4.3 The Home Screen on iOS

A website becomes a Home Screen web app when it serves a web app manifest whose `display` member is `standalone` or `fullscreen`.
iOS 16.4 and later supports Web Push for such a web app.
A page that runs in a browser tab on iOS is not a Home Screen web app.
iOS has no `beforeinstallprompt` event, so a page cannot ask the browser for an install prompt.
Thus the page shows the steps for the Home Screen itself when it runs on iOS outside the Home Screen.
The steps are these:

1. Tap the Share button of Safari.
2. Tap Add to Home Screen.
3. Open the web app from the Home Screen.

The page finds iOS in the User-Agent string, because Safari has no `navigator.userAgentData`.
A Safari tab on an iPad reports a Macintosh platform, and the page treats `navigator.platform` `MacIntel` with more than one touch point as iOS.
The page treats the web app as installed if `navigator.standalone` is true or the media query `(display-mode: standalone)` matches.

### 4.4 The states of the page

The page is in one of the states of table 2.
The page uses the first row of table 2 whose condition is true.
The gateway tells the page whether it has a sign-in session when it serves the page at `/`.
The gateway also tells the page at `/` that the token request failed when the query holds `signin=failed` and the request has no sign-in session.
The page cannot read the cookie, because the cookie is `HttpOnly`.
A browser has the Push API if `Notification` is defined, `navigator.serviceWorker` exists and `PushManager` exists in `window`.

Table 2: The states of the page

| State | Condition | Message |
| --- | --- | --- |
| `install` | The page runs on iOS and the web app is not installed. | `Add this website to your Home Screen, then open it from there.` |
| `unsupported` | The browser has no Push API. | `This browser cannot receive push notifications.` |
| `signin_failed` | The gateway tells the page that the token request of the sign-in failed, and the page has no sign-in session. | `Sign in failed. Try again.` |
| `signin` | The gateway has no sign-in session for the page. | `Sign in to receive notifications.` |
| `denied` | The permission is `denied`. | `Notifications are off. Turn them on in Settings.` |
| `ready` | The permission is `default`. | `Tap Enable notifications. Your device then asks for the permission.` |
| `on` | The permission is `granted` and the gateway answered the registration with status 200 or 201. | `Notifications are on for this device.` |
| `failed` | The permission is `granted` and the gateway answered the registration with another status. | `The registration failed. Try again.` |

### 4.5 The permission, the subscription and the registration

The page shows the control `Sign in` in the states `signin` and `signin_failed`.
A tap on the control `Sign in` sends the person to `/auth/login`.
The page shows the control `Enable notifications` in the states `ready` and `failed`.
A tap on `Enable notifications` makes the page ask for the notification permission.
If the browser grants the permission, the page subscribes to push and registers the device.
The page subscribes with `userVisibleOnly` true and the VAPID public key of the gateway as the application server key.
It sends the web push subscription, the device identifier and the platform `webpush` to the path `/v1/webapp/registration`.
The gateway registers a notifier for the account of the sign-in session.
The page keeps its device identifier in the local storage of the browser.
Each time the page opens with the permission `granted`, it asks the browser for a subscription and registers the device again.
The browser gives the existing subscription if it has the same options.
The browser refuses the request if a subscription with other options exists.
A subscription has expired if its `expirationTime` is in the past.
In both cases the page removes the subscription and asks the browser for a new one.
iOS has no `pushsubscriptionchange` event, and iOS can delete the data of a site that the person does not open for some time.
Thus a subscription can be gone at the next open, and the gateway replaces the token of the device.
If the provider tells the gateway that the subscription is gone, the gateway removes the device.
The next open of the page registers the device again.
A tap on the control in the state `failed` registers the device again.

### 4.6 The display of a push notification

The service worker listens to the `push` event and to the `notificationclick` event.
For each `push` event it shows a notification with the title `New message`.
The body of the notification is the `text` field of the push payload.
If the payload is not a JSON object with a `text` field, the body is `You have a new message.`.
A tap on the notification focuses an open window of the web app or opens the start URL of the web app.
iOS revokes the notification permission or the subscription of a web app that receives a push and shows no notification.
Thus the service worker shows a notification for every `push` event, also for a payload that it cannot read.

## 5. Requirements

### The files of the web app

- **WEB-1** The gateway must serve each file of table 1 at its path with its content type.
- **WEB-2** The gateway must serve the VAPID public key in a JSON object with the key `public_key`.
- **WEB-3** The gateway must not serve a file of the web app on a connection that is not encrypted.
- **WEB-4** The web app manifest must have `display` `standalone`, `start_url` `/` and `scope` `/`.
- **WEB-5** The web app manifest must have `name`, `short_name` and two PNG icons with `purpose` `any`.
- **WEB-6** The page must link its web app manifest and register the service worker with the scope `/`.

### The sign-in

- **WEB-28** The gateway must answer the path `/auth/login` with a redirect to the authorization endpoint of the token issuer.
- **WEB-29** The redirect of `/auth/login` must carry the client identifier, the redirect URI, a `state`, a `nonce` and a `code_challenge`.
- **WEB-30** The gateway must exchange the code of `/auth/callback` at the token endpoint with the code verifier and the client secret.
- **WEB-31** The gateway must reject a callback whose `state` does not match the sign-in request.
- **WEB-32** The gateway must set the cookie `__Host-session` with `Secure`, `HttpOnly`, `SameSite=Lax` and `Path=/`.
- **WEB-33** The gateway must keep the connection token of a sign-in session in memory and not send it to the browser.
- **WEB-34** The gateway must answer the path `/v1/webapp/registration` with status 401 if the request has no valid sign-in session.
- **WEB-35** The gateway must reject a registration whose `Origin` header is not the origin of the gateway.
- **WEB-36** The gateway must register a notifier for the account of the sign-in session and answer with status 201 or 200.
- **WEB-37** The gateway must delete the sign-in session and the cookie on `POST /auth/logout`.
- **WEB-39** The page must not store a connection token in the browser.
- **WEB-40** The gateway must send a proof of possession with the token request of the sign-in.
- **WEB-41** The gateway must create no sign-in session for a connection token without a `cnf.jkt` claim.
- **WEB-42** The gateway must tell the page at `/` whether the request has a valid sign-in session.
- **WEB-43** The gateway must make one attempt at the token endpoint of the sign-in and must not retry it.
- **WEB-44** If the token endpoint does not answer in 10 seconds, the gateway must end the token request.
- **WEB-45** If the token request fails, times out or gets an error answer, the gateway must redirect the person to `/?signin=failed`.
- **WEB-46** The gateway must tell the page at `/` that the token request failed when the query holds `signin=failed`.
  A request with a sign-in session gets no such notice.

### The states of the page

- **WEB-7** The page must treat the web app as installed if `navigator.standalone` is true or the media query `(display-mode: standalone)` matches.
- **WEB-8** In the state `install`, the page must show the message of table 2 and no control.
- **WEB-9** In the state `unsupported`, the page must show the message of table 2 and no control.
- **WEB-10** In the state `ready`, the page must show the control `Enable notifications` and the message of table 2.
- **WEB-11** The page must show the control only after the service worker is registered and the VAPID public key is loaded.
- **WEB-12** The page must request the notification permission only from a tap on the control `Enable notifications`.
- **WEB-13** In the state `denied`, the page must show the message of table 2 and no control.
- **WEB-38** In the state `signin`, the page must show the message of table 2 and the control `Sign in`.
- **WEB-47** In the state `signin_failed`, the page must show the message of table 2 and the control `Sign in`.

### The subscription and the registration

- **WEB-14** Each time the page opens or the permission becomes `granted`, the page must subscribe and register the device.
- **WEB-15** The page must subscribe with `userVisibleOnly` true and the VAPID public key of the gateway as the application server key.
- **WEB-16** If the browser refuses a subscription or the subscription has expired, the page must remove it and subscribe again.
- **WEB-17** The page must send the web push subscription as the `token` of a device registration with the platform `webpush`.
- **WEB-18** The page must send its registration to the path `/v1/webapp/registration` with the cookie of its sign-in session.
- **WEB-20** The page must keep its device identifier in the local storage of the browser and send it with every registration.
- **WEB-21** In the state `on`, the page must show the message of table 2.
- **WEB-23** In the state `failed`, the page must show the message of table 2 and the control `Enable notifications`.

The numbers WEB-19 and WEB-22 are out of use.

### The display of a push notification

- **WEB-24** The service worker must show a notification for every `push` event.
- **WEB-25** The notification must have the title `New message` and the `text` field of the push payload as its body.
- **WEB-26** If the push payload is not a JSON object with a `text` field, the service worker must show the body `You have a new message.`
- **WEB-27** When the person taps a notification, the service worker must focus the app or open it.

Refer to PSH-45 of Push notifications for the notifier that the registration creates.

## 6. Verification

A procedure that begins with `On an iPhone` needs a person with an iPhone, because the writer had no device.
The other procedures need a desktop browser with the Push API.
A procedure that subscribes or sends a push notification also needs network access to the push service of the browser.

| Requirement | Procedure |
| --- | --- |
| WEB-1 | Send a `GET` request to each path of table 1. Make sure that each answer has status 200 and the content type of table 1. |
| WEB-2 | Send a `GET` request to `/vapid-public-key.json`. Make sure that the answer is a JSON object and `public_key` equals the VAPID public key of the configuration. |
| WEB-3 | Send a `GET` request to `/` over plain HTTP to a gateway with no trusted proxy. Make sure that the gateway answers with status 403 and sends no page. |
| WEB-4 | Read `/manifest.json`. Make sure that `display` is `standalone`, `start_url` is `/` and `scope` is `/`. |
| WEB-5 | Read `/manifest.json`. Make sure that it has `name`, `short_name` and two icons of the type `image/png` with `purpose` `any`. |
| WEB-6 | Open the page in a desktop browser. Read the service worker registration and the manifest link of the page. Make sure that the registration has the scope `/` and the link names `/manifest.json`. |
| WEB-28 | Open `/auth/login` in a desktop browser. Read the address of the redirect. Make sure that the address is the authorization endpoint of the issuer. |
| WEB-29 | Open `/auth/login`. Read the query of the redirect. Make sure that the query has `client_id`, `redirect_uri`, `state`, `nonce` and `code_challenge` with the method `S256`. |
| WEB-30 | Sign in through `/auth/login` with a test issuer. Read the request log of the test issuer. Make sure that the token request has the code verifier, the client secret and the redirect URI. |
| WEB-31 | Open `/auth/callback` with a code and a `state` that the gateway did not issue. Make sure that the gateway answers with status 400. |
| WEB-32 | Sign in. Read the header `Set-Cookie` of the answer. Make sure that the cookie has the name `__Host-session` and the attributes `Secure`, `HttpOnly`, `SameSite=Lax` and `Path=/`. |
| WEB-33 | Sign in and read the page and its storage in a desktop browser. Make sure that no connection token is in the page, in a cookie that the page can read or in the local storage. |
| WEB-34 | Send a `POST` request to `/v1/webapp/registration` without a cookie. Make sure that the gateway answers with status 401. |
| WEB-35 | Send a `POST` request to `/v1/webapp/registration` with a valid cookie and the header `Origin: https://evil.example`. Make sure that the gateway answers with status 403. |
| WEB-36 | Sign in and grant the permission in a desktop browser. Read the devices of the account at the gateway. Make sure that the device of the browser is a notifier of the account. |
| WEB-37 | Sign in. Send a `POST` request to `/auth/logout`. Send a `POST` request to `/v1/webapp/registration` with the old cookie. Make sure that the gateway answers the second request with status 401. |
| WEB-39 | Sign in and read the local storage and the session storage of the page. Make sure that neither storage holds a connection token. |
| WEB-40 | Sign in through `/auth/login` with a test issuer. Read the request log of the test issuer. Make sure that the token request has a `DPoP` header with a valid proof of possession. |
| WEB-41 | Sign in with a test issuer that returns a connection token without a `cnf` claim. Make sure that the gateway answers with status 401 and sets no cookie. |
| WEB-42 | Send a `GET` request to `/` without a cookie. Make sure that the answer tells the page that it has no sign-in session. Sign in through `/auth/login` with a test issuer and send a `GET` request to `/` with the cookie `__Host-session`. Make sure that the answer tells the page that it has a sign-in session. |
| WEB-43 | Sign in through `/auth/login` with a test issuer whose token endpoint answers with status 500. Read the request log of the test issuer. Make sure that the log holds one token request. |
| WEB-44 | Sign in through `/auth/login` with a test issuer whose token endpoint does not answer. Read the times in the log of the gateway. Make sure that the token request ends 10 seconds after it starts. |
| WEB-45 | Sign in through `/auth/login` with a test issuer whose token endpoint answers with status 500. Make sure that the gateway redirects the person to `/?signin=failed`. Repeat with a test issuer whose token endpoint does not answer. Make sure that the gateway redirects the person to `/?signin=failed`. Repeat with a test issuer that refuses the connection. Make sure that the gateway redirects the person to `/?signin=failed`. |
| WEB-46 | Send a `GET` request to `/?signin=failed`. Make sure that the answer tells the page that the token request failed. Send a `GET` request to `/`. Make sure that the answer does not tell the page that the token request failed. Send a `GET` request to `/?signin=failed` with the cookie of a sign-in session. Make sure that the answer does not tell the page that the token request failed. |
| WEB-7 | On an iPhone with iOS 16.4 or later, sign in and open the web app from the Home Screen. Make sure that the page shows the control `Enable notifications` and no install message. |
| WEB-8 | On an iPhone with iOS 16.4 or later, open the page in a Safari tab. Make sure that the page shows `Add this website to your Home Screen, then open it from there.` and no control. Repeat on an iPad with iPadOS 16.4 or later. Make sure that the page shows the same message. |
| WEB-9 | Open the page in a desktop browser without the Push API. Make sure that the page shows `This browser cannot receive push notifications.` and no control. |
| WEB-10 | Open the page in a desktop browser with the Push API and the permission `default`. Sign in. Make sure that the page shows the control `Enable notifications` and `Tap Enable notifications. Your device then asks for the permission.` |
| WEB-11 | Open the page in a desktop browser with a slow network. Make sure that the control appears after the service worker is registered and `/vapid-public-key.json` has answered. |
| WEB-12 | On an iPhone with iOS 16.4 or later, sign in and open the web app from the Home Screen. Make sure that iOS shows no permission request. Tap `Enable notifications`. Make sure that iOS asks for the notification permission. |
| WEB-13 | On an iPhone with iOS 16.4 or later, sign in, tap `Enable notifications` and deny the permission. Make sure that the page shows `Notifications are off. Turn them on in Settings.` and no control. |
| WEB-38 | Open the page in a desktop browser without a sign-in session. Make sure that the page shows `Sign in to receive notifications.` and the control `Sign in`. |
| WEB-47 | Sign in through `/auth/login` in a desktop browser with a test issuer whose token endpoint answers with status 500. Make sure that the page shows `Sign in failed. Try again.` and the control `Sign in`. Tap the control. Make sure that the browser goes to `/auth/login`. |
| WEB-14 | On an iPhone with iOS 16.4 or later, sign in, tap `Enable notifications` and grant the permission. Make sure that the gateway receives a device registration. Close the web app and open it again. Make sure that the gateway receives a second registration. |
| WEB-15 | Grant the permission in a desktop browser with the Push API. Read the options of the subscription in the browser. Make sure that `userVisibleOnly` is true and `applicationServerKey` is the VAPID public key of the gateway. |
| WEB-16 | Start the gateway with another VAPID key pair. Open the page in a desktop browser that holds a subscription of the old key. Make sure that the page registers a subscription with the new key. Open the page with a subscription whose `expirationTime` is in the past. Make sure that the page registers a subscription with a new endpoint. |
| WEB-17 | Grant the permission in a desktop browser with the Push API. Read the device registration at the gateway. Make sure that the platform is `webpush` and the token has the `endpoint` and the `keys` of the subscription of the browser. |
| WEB-18 | Sign in with a desktop browser and grant the permission. Read the request at the gateway. Make sure that the registration request has the cookie `__Host-session` and no `Authorization` header. |
| WEB-20 | Grant the permission in a desktop browser with the Push API. Read the `device_id` of the registration. Open the page again. Make sure that the second registration has the same `device_id` and the gateway answers with status 200. |
| WEB-21 | Grant the permission in a desktop browser with the Push API. Make sure that the page shows `Notifications are on for this device.` |
| WEB-23 | Start the gateway with an empty endpoint allowlist. Sign in and grant the permission in a desktop browser with the Push API. Make sure that the page shows `The registration failed. Try again.` and the control `Enable notifications`. Start the gateway again with an allowlist that contains the host of the subscription. Tap the control. Make sure that the gateway receives a new registration and the page shows `Notifications are on for this device.` |
| WEB-24 | On an iPhone with iOS 16.4 or later, send three push notifications to the web app from the gateway. Make sure that the iPhone shows three notifications and keeps the permission. |
| WEB-25 | Send a push notification with the display text `display-marker-4` to the web app. Make sure that the notification has the title `New message` and the body `display-marker-4`. |
| WEB-26 | Send a push message that is not JSON to the subscription of the web app. Make sure that the notification has the title `New message` and the body `You have a new message.` |
| WEB-27 | On an iPhone with iOS 16.4 or later, send a push notification to the web app and tap it. Make sure that the web app opens or comes to the front. |
