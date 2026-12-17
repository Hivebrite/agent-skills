---
name: hivebrite-jwt-to-embedded-app
description: Move an integration that reads the member's identity from the custom JavaScript JWT (Hivebrite.data.jwt, deprecated) to an Embedded Connected App, in any language. Finds the page scripts and the server code that verify the JWT with the community's Shared Key, rewrites the page side to the iframe snippet and hivebrite.idToken(), the server side to the 60-second ID token checked with the app's own secret and exchanged for a Partner User API token, and lists what has no direct equivalent. Use for "replace Hivebrite.data.jwt", "move our JWT iframe to a connected app", "token in the iframe URL", "custom JS JWT deprecated".
---

# Custom JavaScript JWT → Embedded Connected App

The JWT that Hivebrite exposes to custom JavaScript as `Hivebrite.data.jwt` is deprecated. Its
replacement is an **Embedded Connected App**: a members Connected App with *Embed in your community*
turned on, pasted as an iframe on a custom page, a group custom page or an event tab. The member is
signed in to the app without a login step.

Source of truth, in this order:
1. *How to embed a Connected App in your community's pages*:
   https://support.hivebrite.com/hc/en-us/articles/31639279416220
2. the token exchange reference:
   https://docs.hivebrite.com/partner/user#tag/embedded-apps/POST/auth/v1/embedded-apps/tokens
3. this skill

The guide describes the set-up. This skill is the migration: find the old pattern, map each piece to
the new one, and flag what doesn't carry over. Don't restate the guide to the user; link it.

## 1. Find the legacy pattern

It lives in two places: the **community side** (HTML blocks in custom pages, group custom pages or
event tabs, or the network's Additional Javascript) and the **app's server**. Search for:

| Look for | What it is |
|---|---|
| `Hivebrite.data.jwt`, `Hivebrite.data && Hivebrite.data.jwt` | the page reads the JWT |
| a `setTimeout` / `setInterval` loop until the JWT is a non-empty string | waiting for the page data |
| `iframe.src = ... + 'token=' + jwt`, `?jwt_token=`, `&token=` | the JWT travels in a URL |
| `window.open(url + '&token=' + Hivebrite.data.jwt)` | the JWT opens another site in a new tab |
| HS256 verification with one secret per community (often named *shared key*, *JWT secret*) | the server trusts the JWT |
| claims `id`, `name`, `primary_email`, `nbf`, and sometimes `external_id`, `firstname`, `lastname`, `email2`, `email3`, `primary_email_choice`, `previous_id` | the old payload: no `exp`, no `aud`, no `iss` |
| a lookup of the member by `primary_email` or `external_id` in another system | the server's identity key |

The page code is often not in the repository: ask the user to paste the HTML block of each page that
holds it (custom page editor, HTML block) and their Additional Javascript. Count the pages: the same
block is often copied onto every event's tab, and each copy must be replaced.

Sort every hit into one of three cases before changing anything:

| Case | Target |
|---|---|
| A. An iframe on a custom page, group custom page or event tab | Embedded Connected App (this skill) |
| B. A button or link that opens another site in a new tab with the JWT in the URL | not embeddable as is: an app in its own tab gets no token. Either move the app into the page (case A), or make it a members Connected App with the normal sign-in on that site: *How to bring your community to your own website with a members Connected App* |
| C. Custom JavaScript that only reads the name or email for display | usually removable; if it must stay, it is case A |

## 2. Prerequisites to check with the user

- *Embed in your community* shows when they create a Connected App. If it doesn't, stop: nothing
  below can be tested yet.
- Whether the community has a Hivebrite **sandbox**, and whether the app has a test host. Both shape
  the rollout (section 6).
- The app has a **server**. A static page can't hold the Client Secret. Serverless functions count,
  including a CRM's or a no-code tool's server-side functions.
- The app's page runs on its **own https origin**, the final one, with no redirect to a login host or
  a CDN, and not a host shared with other customers' sites (the token is delivered to an origin).
- Only members are signed in. Admins without a member session and "Log in as" get no token.

## 3. Map each piece

| Legacy | Embedded Connected App |
|---|---|
| Page script polls `Hivebrite.data.jwt` and builds the iframe `src` | No script. The admin pastes the panel's iframe: `<iframe data-hivebrite-client-id="CLIENT_ID" src="EMBED_URL" ...>` inside a `<div>` with a fixed height |
| JWT in the iframe URL | Nothing secret in the URL. The app's page loads `<community origin>/embedded-apps/sdk.js` and calls `await window.hivebrite.idToken()`; the community page answers by `postMessage` to the app's origin only |
| The frame sends the JWT to the server in a query string | The frame `POST`s `{ id_token }` in a request body to its own server |
| One Shared Key for the whole community, in the Back Office | The app's own Client Secret, shown once when the app is created. Rotate the old Shared Key once nothing reads the JWT any more |
| HS256 check only, token never expires | HS256 **only** (reject `none` and every other `alg`), `aud` = the app's Client ID, `iss` = the Issuer shown in the panel (the community origin), `exp` and `nbf` with a few seconds of leeway. The token lives 60 seconds |
| `primary_email` / `name` in the payload | `sub` = `user:<id>` and `network_id` only, no name or email. Exchange the token (below), then `GET /user/v1/me` returns `id`, `name`, `email`, `email2`, `email3` and `primary_email_choice` |
| `event_id` or other context added to the URL by the script | Still possible (`src="https://app.example.com/embed?event=123"`), but unsigned: the server checks through the User API that the member can see that event or group |
| The server keeps no session, or a cookie | A server session whose opaque id the frame keeps **in memory** and sends as `Authorization: Bearer <session id>`. No third-party cookie (Safari blocks it in a cross-site frame), no `localStorage` |
| Membership or pricing decided from the email in another system | Unchanged if the other system stays the source of truth: look it up with the email from `/user/v1/me`. If the decision follows Hivebrite memberships, `GET /user/v1/me/memberships` lists them |

The exchange, from the server only:

```http
POST https://<API host of the zone>/auth/v1/embedded-apps/tokens
Authorization: Basic base64(CLIENT_ID:CLIENT_SECRET)
Content-Type: application/json

{"grant_type": "urn:ietf:params:oauth:grant-type:token-exchange",
 "subject_token": "<id_token>",
 "subject_token_type": "urn:ietf:params:oauth:token-type:id_token"}
```

API hosts: `api.eu.hivebrite.com`, `api.us.hivebrite.com`, `api.apac.hivebrite.com`,
`api.ch.hivebrite.com`; sandboxes `api.preprod.hivebrite.com` (EU) and `api.sandbox.us.hivebrite.com`
(US). The response is a Bearer access token with **no refresh token**. Each ID token can be exchanged
**once**: on expiry or a `401` from the User API, the server answers its own "session expired", the
frame calls `idToken()` again and the server exchanges the new token. Errors: `invalid_grant` (expired,
reused, other app), `invalid_client` (credentials), `access_denied` (the member or the app can no
longer get a token), `invalid_request`, `invalid_scope`, `token_mint_failed` (retry with a fresh ID
token). Never send the access token to the frame.

Some JWT libraries refuse the Client Secret's length by default (Java Nimbus JOSE+JWT, jjwt, .NET
`Microsoft.IdentityModel.Tokens`): turn their key-length check off, or use one that accepts it, such as
`jose`. Use the secret's UTF-8 bytes as the HMAC key.

## 4. What the app must add

- **`Content-Security-Policy: frame-ancestors <origins from the panel>`** on every HTML response, and
  no `X-Frame-Options`. This is required: without it another site can frame the app and sign a visitor
  in as someone else. A host that can't send this header can't serve an embedded app.
- A state for every rejection of `idToken()`:

  | `code` | Show |
  |---|---|
  | `unauthorized` | signed out, with a link to sign in to the community |
  | `too_many_requests`, `server_processing_error` | keep the session, retry on the next user action |
  | `unavailable`, `not_framed`, `timeout` | "Open this from the community" |

  Call `idToken()` on load, on a user action, or after the server says the session ended; never on a
  timer.
- A safe view when the app is opened on its own address: no member data.

## 5. What doesn't carry over

Tell the user these up front:

- **Height and other page ↔ frame messages.** The embed delivers the token and nothing else. The
  admin sets the height on the wrapper `<div>` (the HTML block stretches the iframe to it). Automatic
  resizing, scroll-to-top, cookie-consent hand-off or redirects driven by `postMessage` between the
  page and the frame stay custom JavaScript on the page if they are kept. Keep that script free of any
  token handling.
- **New-tab flows** (case B): the app can't be embedded there.
- **Where it signs the member in**: custom pages (the post-sign-in landing page and public pages
  included), group custom pages, and event tabs of community and group events. It shows signed out on
  the homepage, Back Office previews, a Journeys custom-page step, a group's own domain, and for
  visitors on public pages.
- **Copies**: an embed pasted on a page keeps the Embed URL of the day it was copied. If the app moves,
  every page needs the new snippet.
- **Who can embed it**: anyone who edits a page the embed runs on (group admins, event managers) can
  paste any embeddable app of the community. Enable embedding only on apps that's acceptable for.

## 6. Roll it out without breaking the live pages

Propose this order to the user, and don't skip a step:

1. **Sandbox first.** If the community has a Hivebrite sandbox, build and test everything there: a
   Connected App of its own on the sandbox (its own Client ID and Secret, an Embed URL on the app's test
   host, the sandbox origin in `frame-ancestors`), and a copy of the page. Ask the user whether one
   exists; the customer success team knows. Move to production only once the checks in section 7 pass
   on the sandbox.
2. **A new page beside the old one.** Never edit the live page that reads the JWT. Create a **new**
   custom page, group page or event tab with the embed, and leave the old one untouched. Keep the new
   one in draft, or restricted to a test role, until it passes on production.
   Offer to make the copies and the edits yourself when the Hivebrite Admin MCP is connected (one
   connection per environment: sandbox, then production). For each network or group custom page:
   read it with `get-customizable-page`, create the copy with `create-customizable-page` (`draft: true`,
   or `accessible_status: access_restricted` with a test `role_ids`), and change only the copy's HTML.
   Never update the original. Pages built with blocks in the page builder may not survive this copy:
   ask the user to check the copy looks the same before going on. Event tabs aren't exposed by the
   Admin MCP: write the new tab's HTML and have the admin paste it as a new tab in the Back Office.
3. **Cutover and fallback.** Cutover is publishing the new page (or tab, or menu link) and
   unpublishing the old one. Fallback is the reverse. Neither needs a code change.
4. **The JWT stays on until the new flow fully works.** The old pages are the fallback and need the
   JWT. Don't rotate or turn off the Shared Key, and don't delete the old pages, until every page runs
   the new flow, the old ones are unpublished, and real use has gone through the new flow for a period
   agreed with the user without a fallback. Then rotate the Shared Key, turn the JWT off, and delete
   the old pages.

## 7. Prove it

1. Re-search the repository and every pasted page block: no `Hivebrite.data.jwt`, no `token=` built
   from it, no use of the Shared Key.
2. The server rejects an ID token with another `alg`, another `aud`, another `iss`, or an `exp` in the
   past, and a token exchanged twice gets `invalid_grant`.
3. Every HTML response of the app carries `frame-ancestors` with the panel's origins, and no
   `X-Frame-Options`.
4. Nothing sent to the frame contains the access token or the Client Secret; nothing logs the ID token.
5. On the published page, signed in as a member (not "Log in as"): the app shows that member with no
   login step. On its own address: the "Open this from the community" state.
6. Report what is left to do by hand: the sandbox rehearsal, the new pages to create beside the old
   ones, the cutover, any case B flow, and, last, the Shared Key to rotate once the new flow fully works.
