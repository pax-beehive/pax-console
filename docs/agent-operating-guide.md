# Agent Operating Guide

External-session notices have a dismiss button. The dedicated Zustand session-notice store persists only dismissal choices, scoped by user, agent, and session in browser storage; hiding a notice never changes session source, sync policy, or runtime behavior. Other sessions and accounts retain their notices.

## Search scope and turn authorization

An agent can search all its own sessions without requesting access. Every
ordinary tool search supplies `scope: {agent_ids: ["self"], session_ids: ["*"]}`;
Manager resolves `self` from the authenticated caller. Searching other agents
or the entire workspace requires temporary access for the active turn.

Session settings includes Session search access for preauthorizing the next
prompt. Queries, agent IDs and session IDs accept either a single `*` or one
explicit value per line. Agent scope also accepts `self`. A query entry is a
complete search query, not one term authorizing unrelated additional terms.
These limits govern extra access; the default own-agent access stays available.
The scope travels as `search_access: {queries: [...], agent_ids: [...],
session_ids: [...]}` on `/conversation`, queued turn creation/updates and
steering. Initialization and permission resumes do not carry this field.

The Home composer passes its choice into the first Workbench prompt. A choice
is consumed after a prompt is accepted or a queued/steering request succeeds;
an error retains it for retry. Changes made while sending belong to the next
prompt and are not cleared by an older acceptance. Editing a queued prompt
preserves its selected scope unless a new scope is supplied.

Manager expires extra access with the business turn, including cancellation.
Explicit `search_access` preauthorization creates the extra grant before dispatch.
Without it, search starts within the calling agent, including under PAX auto
approve (`pax:auto_approve`). A wider search without a matching grant returns 403. PAX auto approve immediately approves an explicit `workspace_request_access`
request; it never creates a whole-workspace grant merely because a turn starts.
The summary states are Only this agent, Auto-approve requests, and Next turn
preauthorized. Chinese uses 会话搜索授权 with 仅当前智能体, 按需自动授权,
and 下一轮已预授权. The automatic state describes approval after an explicit
request; opening settings does not preauthorize anything. Agent-native permissions
or a legacy approval mode alone do not promise that policy. Mid-turn expansion
requests appear in a separate panel. It uses server-side workspace/search and
current agent/session/turn filters with a separate turn-scoped cache, and submits
Allow this turn or Deny without a native permission-resume conversation. The
panel shows agents, queries and sessions; legacy records without agent scope
mean all the user's agents. Cancelled/revoked and expired pending requests are
removed on refresh in both the session panel and Home Inbox. A request without
`expires_at` has no pending time limit, but still ends with its turn. The agent
can continue working or cancel a request while awaiting a decision.
Search scope expansion is unavailable in encrypted sessions. The Console keeps
no capability secrets and adds no per-search audit.

## WorkOS authentication

Production login starts at `/auth/login`. The region-directory gateway (Worker or direct regional service) owns
PKCE callbacks, encrypted HttpOnly session cookies, refresh and logout; no
WorkOS secrets belong in Next.js or browser storage. Logout is a native
same-origin POST to `/auth/logout`, allowing the server to revoke the WorkOS
session through its redirect. `NEXT_PUBLIC_PAX_LOGOUT_URL` remains a legacy
GET override for installations using a different authentication gateway.

The gateway binds a verified WorkOS subject to the original directory identity.
Existing user IDs, regions and resources remain unchanged. Browser REST and
WebSocket traffic stay on the configured same-origin gateway. Manager independently
validates the regional gateway assertion and existing resource permissions.
Deploy this UI after the gateway and both Managers support WorkOS; publishing
source alone is not an authentication cutover.

A bootstrap 401 is a normal signed-out state. RegionGate and AuthGate automatically
replace the current page with `/auth/login?returnTo=...` before mounting account
queries. Preserve the relative path, query and hash. A tab-scoped 15-second
redirect guard prevents rapid callback loops; the visible sign-in link remains
available. Successful bootstrap clears the guard. Outages retain retry controls.
AuthGate treats current-user HTTP 5xx, timeout, network and empty-profile failures
as account-loading errors. Show the localized account error and a Retry action.
Confirmed authentication failures still use SignInRedirect before rendering
account data. Keep raw server messages and API paths out of the account screen.

Production AuthKit branding is versioned in `branding/workos/`. Build its non-secret
`updateAppBranding` payload with `node scripts/workos-branding-payload.mjs`; this
only prints JSON and does not publish. Publish explicitly to the production
branding ID and verify desktop/mobile, English/Chinese, and sign-up screens.
The desktop content panel uses sanitized HTML/CSS; mobile hides it. Authentication
providers, email verification and MFA policy are independent of branding.

## Public company and policy documents

`workers/public-pages/` independently serves `/about`, `/privacy`, and `/terms`
through the `pax-public-pages` Cloudflare Worker. `/about` is the OAuth homepage;
it links the policy documents and the existing Next.js product overviews.
These are static documents, with no application credentials, account fetches,
or data bindings. The Worker permits only exact GET/HEAD document paths and
rejects prefix siblings; it never proxies to the application. Do not expand its
three route prefixes to root, API, or workbench paths. The Console image
workflow does not deploy this Worker. See its README for deployment and
anonymous access checks. AppProviders' existing public overview paths remain
unchanged because these documents do not pass through Next.js.

## Harness and ACP adapter upgrades

Node detail's advanced settings expose Claude/Codex/Pi CLI and ACP adapter upgrades. `NodeHarnessUpgrade` accepts an optional version (blank means latest) and displays the resolved installed version from the command result, including after reload. It sends upgrades through the same-origin
`POST /api/v1/user/:user_id/nodes/:node_id/harness/upgrade` proxy route. ACP upgrades select a running daemon connection; native CLI upgrades omit it. Store the request ID before dispatch and
recover it after reload; retries reuse that ID. The component selector distinguishes
native CLI and ACP adapter updates. With Pi ACP >=0.7.0, paxd binds the SDK from the connection's Pi CLI installation and verifies its runtime version after restart. Explicit PI_ACP_SDK_ROOT connections retain their separate SDK installation. A received ACK is pending, and
only the daemon command's applied result is displayed as verified. Poll progress
with the existing command query; keep server state in TanStack Query. The
installation backend supports npm global packages and official native Claude
installations with direct symlink launchers. Native Claude requires the updated
paxl backend; it verifies official downloads and retains an independent rollback
binary. The existing command, restart and runtime verification flow is shared.
Homebrew and npx wrappers remain unsupported.

## Settings workspace

Home offers **Create sandbox** alongside the first-agent setup on desktop
and mobile. **My sandbox** in Home and **Settings → Devices** opens `/sandbox`
for the same account. The matching hosted device card also shows the sandbox
recovery action and its status. **Devices → Add device** handles computer pairing.
The sandbox controls check whether
the authenticated regional Manager serves `/api/v1/sandbox` with a same-origin
GET. Creating requires an explicit click and sends `POST /api/v1/sandbox`
without a Node or Agent ID. My sandbox, Agent sign-in, and the selected sandbox
conversation resume an existing sandbox with `POST /api/v1/sandbox/resume`
and its Node ID. When Manager reports the same sandbox ready with a generation
but the device is offline, `POST /api/v1/sandbox/restart` includes that generation
and the existing Node ID. Poll queued and starting requests and use the Node ID in the
Manager's ready response. Queued requests wait for a host, and a confirmed full
host shows that it is waiting for a slot. Startup failures display a localized
reason and a retry action. The success state links to the device and to Add
agent so the user can choose when to connect a harness.

`settings/settings-catalog.ts` is the one settings directory: six groups,
twelve entries, descriptions, and legacy-route matching. The desktop sidebar and
the `/settings` overview both render it, so every screen size lists the same
entries in the same groups. `/settings` is the overview everywhere. Desktop
Settings uses a dedicated 272px sidebar with a Back to workspace link; it
replaces the ordinary app navigation rather than adding another rail. The
workspace sidebar's persisted collapsed state is preserved and restored on
exit. Narrow screens navigate from the overview and per-page back links.
Navigation retains the existing authenticated routes and query ownership.

`settings/use-settings-visibility.ts` decides who sees an entry. The
Administrator group (Runtime configuration, Model gateway, Service status, Customers, Push
subscriptions, Summary developer) follows `canSeeAdminFeatures`, so it is
hidden while an administrator previews as a user. Its `/admin/*` routes count
as settings routes: they show the settings sidebar, and the workspace sidebar
and mobile tab bar do not list them. The overview's Agent sign-in & usage entry
names each agent that has to sign in again with its device ("Claude Code on
home-server needs sign-in"; up to three, otherwise two and a count) and opens
the sign-in page on the first one. `agents-needing-sign-in.ts` asks each online
device once per agent type. Allowed actions appears only
while the account has an unrevoked approval grant; its route stays reachable.
Secretary, Notifications, and Voice input declare a `feature` and are listed
only while `useFeatures` reports it enabled for the account; their routes are
wrapped in `FeatureRoute` and return to the overview otherwise. Add an
`audience` or a `feature` to a catalog entry rather than filtering in a
component, and wrap a new feature's route in `FeatureRoute` as well. Browser
scripts that open one of these routes with mocked API traffic must answer
`/user/self/features` with the feature enabled.

The account menu names the signed-in account and its region
(`features/region/account-region.ts`, absent when regions are disabled), then
lists the Language section, Settings and Contact us, Reload and Preview as
user, and Sign out. `/settings/language` changes the same language preference
and shows the account region.

Show a failed request with `ErrorNotice` (`components/ui/error-notice.tsx`).
`publicErrorMessage` turns the error into a sentence the person can act on;
the server's own wording is added for administrators only, and for everyone
when the server rejected their input (400/422). Throw `UserMessageError` for a
message the interface already wrote for the person. Revoking an API key or an
allowed action asks for confirmation first.

A confirmed action that fails keeps its `ConfirmDialog` open: pass the error as
`error` and the dialog shows it with `ErrorNotice`. When the only visible result
of a successful action is a row disappearing, say what happened with
`SuccessNotice` (`components/ui/success-notice.tsx`); My devices does this after
deleting a device or an agent, until the next action starts.

Manager answers a paxd command with 202 whether or not paxd took it; the outcome
is in the body (`dispatch_error`, `command_status`). Pass the response of an
agent connection command through `acceptedDaemonCommand`
(`features/devices/daemon-commands.ts`) inside the mutation. It throws a
`UserMessageError` when the device could not be confirmed to have received the
command or refused it, so the failure reaches the same `ErrorNotice` as a failed
request. Flows that track a command record of their own (paxd restart and
upgrade, harness upgrade, the connect step) read the body themselves.

`SettingsPageHeader` gives each section a title and purpose description.
Notification controls explain device scope and separate subscription actions
from completed-reply and approval-request descriptions. Unknown notification
state remains unknown until device confirmation completes; switching sections
must never expose an Enable action for an already enabled subscription.
Projects retain their own project/target panes inside the Settings workspace.
My devices (`resources/my-devices-page.tsx`) lists each device as a
`DeviceCard` with its agents inside; it has no Devices/Agents tabs and no
active-only filter, so offline devices stay listed. Everyone can rename, update
and delete a device, and open an agent's settings (`AgentSettingsDialog`: name,
description, local-session syncing, session limit), sign-in page, restart and
deletion. Syncing and the session limit live on the device, so they are editable
only while it is online. The sign-in hint is read once per device and agent
type and keeps only a yes/no. `/nodes/[id]` and `/agents/[id]` are runtime
details for administrators; `ResourceDetailRoute` returns everyone else to My
devices.
`/settings/advanced` is the Advanced settings directory (API keys and Manual
device registration) on every screen size; existing deep links continue to
work, and `/settings/security` opens Allowed actions. See
`docs/settings-inventory.md` for the feature inventory.

`node scripts/settings-workspace-browser.mjs` checks the overview, the account
menu, and the ten everyday entries at desktop and mobile widths: active links,
the narrow-screen directory and back links, and overflow. A second pass signs in
as an administrator with a standing grant to check Service status and Allowed
actions. It uses fictional account/API data and saves screenshots under
`PAX_SETTINGS_SCREENSHOTS` (default `/tmp/pax-settings-workspace`).
`PAX_SETTINGS_PREVIEW_URL` defaults to `http://127.0.0.1:3375`; against
`next dev`, either start the server with `PAX_ALLOWED_DEV_ORIGINS=127.0.0.1` or
point the variable at `http://localhost:3375`, because the dev server blocks
other origins.
The push audit retains its original mobile Settings list/back-link flow while
keeping warm query caches. Real push-provider and OS display claims remain excluded.

### Agent sign-in and session authentication recovery

To enable Pax free quota, open **Settings → Agent sign-in & usage**, select the
sandbox and choose the Agent type. If several Agents of that type are connected,
select the Agent that should receive the lease. The button is also available
after connecting an eligible Agent during onboarding. Personal provider sign-in
remains available independently, including Pi's terminal `/login` instructions.
In a sandbox conversation, the composer shows activation, setup progress, and
any failure or retry action for the selected Agent. The user can still send a
prompt using personal provider credentials.
Authorization remains active across sandbox restarts and is shown under
**Settings → Agent sign-in & usage**. **Disable Pax free quota** revokes the
selected Agent's authorization even while its sandbox is offline.

Settings > Agent sign-in (`/settings/agent-sign-in`) signs in native agent CLIs on
an owned, connected device. The Agent type options are the distinct `agent_type`
values of agents registered in PAX for the selected device (`useNodeAgents`, a
Manager record); the page never lists or probes tools installed on the device.
Agent types are PAX ids such as `claude-code`, `codex` or `kimi`; the legacy
`harness=claude` URL value maps to `claude-code`. A missing or unregistered linked
agent type falls back to the first registered one, and a device without
registered agents shows an empty state. Without a linked device, an account
with a single device shows that device; a linked or picked device is never
replaced by another one. The top of the page lists the other agents that need
sign-in, each with its device, and picking one shows it; the agent being shown
is reported by its own card and drops out once it signs in on the page. The
page shows an account card
(status, account email, plan and credential badges, and the only Refresh, which
re-reads sign-in status and plan usage) and a separate Plan usage card. Methods
are named by account: Claude Code offers "Claude account (Pro / Max)" and
"Anthropic Console (API billing)"; Codex offers "ChatGPT account" (device code),
"OpenAI API key", and "Access token", each with a one-line hint. When signed in,
sign-in controls stay collapsed behind "Re-authenticate", which reuses the method
that produced the current credential (`auth_method` claude.ai -> subscription,
api_key -> Console for Claude Code; chatgpt, api_key, access_token for Codex)
and starts immediately unless a key or token must be pasted; "Use a different
method" opens the picker. When auth status reports
`unsupported`, the page says sign-in is not available for that agent type yet and
hides the sign-in controls. Opening the page only checks status;
the user explicitly starts, submits, or cancels an attempt. A `logged_in` result
still offers Re-authenticate because local credential presence does not establish
that a provider will accept the next request.

Successful status responses may include optional native `account` metadata with
`email`, `display_name`, `organization`, and `plan`. The green credential status
shows the reported email (or display name) and optional account details; it never
infers the harness account from the signed-in PAX user or credential method.
API-key/access-token methods without identity show “This sign-in method does not
report account details.” Older or incomplete status responses show “Account
details are unavailable on this device.” Account details stay in the mounted
login state and disappear while starting a new login, in non-success states,
after status errors, and when the selected device or agent type changes.

When credentials are detected, or sign-in is unsupported for the agent type, the
section also mounts Plan usage (`agent-usage.tsx`) at full width below the status
row. `useNodeHarnessUsage` reads GET
`/api/v1/user/:user_id/nodes/:node_id/harnesses/:harness/usage` with
`cache: no-store` through TanStack Query, keyed by user, device and agent type,
with a 60-second stale time, no focus refetch, no retries and no persistence; a
the account card's Refresh re-reads it through the panel's `refreshKey`. Usage contains no credentials, so it may use
the Query cache, but it never joins the ephemeral sign-in state.

Plan usage is data-driven: the console has no per-harness usage code. An
`available` view lists `items`, one compact row each, using the item's own
English `label`:

- `percent`: an accessible meter named by the label, `N% used`, and the time until
  `resets_at` (the "resets in" prefix shows from the `sm` breakpoint and is always
  available to screen readers).
- `amount`: `used / limit unit` with a meter when a limit is present, otherwise
  `used unit`. `usd`, `eur` and `cny` show two decimals and the currency code;
  `credits`, `tokens` and `requests` show whole numbers and the unit word.
- `status`: the label and its short `value`, such as Extra usage `off`.

Unknown item kinds are skipped. Bars use the item `severity` when present, else
warning from 80% and critical at 100%. The heading row carries `observed_at`
freshness ("Updating…" while re-reading). The card is hidden for agent types
whose usage is `unsupported` and which also lack native sign-in. `unsupported` means the sign-in method has no
plan limits. `unavailable` uses `error_code`: `cli_unsupported` asks to update the
agent named by `harness_label` (fallback: the formatted agent type),
`daemon_unsupported` asks to update PAX, and other codes show a generic
unavailable message. Loading or failed usage never changes the sign-in status
line, the green check or Re-authenticate, and switching the device or agent type
never shows the previous device's usage. paxd and the native CLI each cache usage
for about a minute, so values can be up to about two minutes old; `observed_at` is
when paxd completed its read.

`agent-sign-in-settings.tsx` owns device/method selection and password inputs;
`agent-sign-in-flow.ts` owns ephemeral status, polling, cancellation and expiration;
`agent-sign-in-methods.ts` is the table of sign-in methods per agent type.
Nodes remain in TanStack Query. Login challenges, authorization codes, keys and
tokens stay outside query/mutation caches, browser storage and durable command
records. Inputs clear immediately on dispatch, attempt changes, terminal states
and errors, and disappear on unmount. Requests use `cache: no-store`; provider
links allow only the native supported HTTPS hosts/paths, open with no referrer,
and never serve as arbitrary redirects. Native error bodies are not displayed.

The same-origin API forwards GET
`/api/v1/user/:user_id/nodes/:node_id/harnesses/:harness/auth/status` and POST
`.../auth/login`. Status accepts an optional native login `session_id`; login
accepts `command_id`, `operation`, and method/code/session fields appropriate to
start, submit or cancel. A successful operation response means accepted, not
verified login. Poll the returned handle until a terminal state. Refresh status
reconciles the latest owned attempt, including after a daemon restart. Manager
must authorize node ownership and forward over authenticated node control without
persisting secrets. Old Manager/paxd versions, offline nodes, conflicts and timeouts
have explicit recovery text.

Session recovery links carry `node_id`, `harness` (the session's agent type), and the original conversation's
`session_id`. The page never substitutes a different device for a missing linked
device. The original conversation ID is used only for the fixed
`/?session_id=<encoded ID>` return link; it is distinct from the native login
attempt handle. Authentication notices inspect actual session/runtime error
records only: generic JSON-RPC `-32000` alone is insufficient; established
`Authentication required` errors and explicit OAuth failures can trigger recovery.
Assistant prose and tool output do not create a sign-in notice.

Credentials belong to the OS account/environment running paxd. Other system
accounts or configurations may need their own sign-in. Existing agent/ACP
processes can require a restart to pick up new credentials; this page never
restarts active conversations. Return to the session and retry, then restart its
idle agent explicitly if required. Real-account provider authorization remains
a manual check; component tests use fictional challenges and credentials.

## Customer analytics and focus-only polling

Device opt-in is in Settings > Notifications (`/settings/notifications`).
`features/notifications/push-client.ts` serializes browser operations, requests
permission only from the enable action, waits for root worker activation, and
registers through the authenticated same-origin API. localStorage stores only
owner/receiver/key IDs and the local opt-in flag. Reconciliation never prompts,
honors remote revocation, replaces expired/invalidated subscriptions, and checks
the returned owner before saving a binding. Logout cleanup is bounded to three
seconds and then continues the normal gateway form submission.

NotificationSettings keeps unknown/checking separate from confirmed off. A
device confirmation belongs to the current owner/client and exact config
snapshot/revision; cached queries alone cannot enable actions. Reconciliation
failure retains an unknown status and an explicit refresh. A successful enabled
confirmation refreshes receiver metadata before committing the visible state;
temporarily missing local/server registration data never exposes Enable as if
the receiver were confirmed off. Notification text may contain a short reply preview.

`public/push-sw.js` has no fetch handler or authenticated caching. Preserve its
JavaScript content type, root scope and no-store headers. It displays the
Manager's bounded reply preview for standard turns (200 Unicode code points),
with a generic fallback for older Managers or missing replies. An optional
`occurred_at` Unix-millisecond payload field is passed to the native notification
`timestamp`; the title and body remain unchanged. Use the persisted completion or
approval-creation time, not delivery/retry time. Missing or invalid timestamps keep
the browser default. This supports original-time display on Chrome for Android
without expiring unread notifications or changing read cleanup. Clicks prefer
the window whose creation URL matches, focus before navigation, and open a new
window if reuse fails. Always navigate to the notification target, even when
Client.url matches: it is the document creation URL and remains stale after
Home switches sessions with history.replaceState. Focusing alone can leave a
different session on screen. This intentionally navigates/reloads an already
open target rather than treating the creation URL as current application state.
Only top-level, same-origin clients are reused. Validated session
links use Home's `/?session_id={encoded_id}` route; Home resolves node/agent
context and applies ordinary auth. The worker also converts older `/sessions/{id}`
notification links into this Home route. Deploy this compatible Console before
the Manager starts generating Home links. It works
without an open app page. Native
OS permission can still prevent display. Test pushes go to the real Manager
queue, not an in-page Notification constructor. Managers need stable
`PAX_WEB_PUSH_PUBLIC_KEY`, `PAX_WEB_PUSH_PRIVATE_KEY`, `PAX_WEB_PUSH_KEY_ID`, and
`PAX_WEB_PUSH_SUBSCRIBER` values before `test_enabled` becomes true. Keep private
material out of Next.js/browser configuration. With the companion Manager
completion integration, `turn_completion_enabled` becomes true when sending is
configured. Automatic alerts cover correlated, successful standard-session
turns, including completion after the app page closes. Encrypted-session
completion remains unsupported and the settings page states that limit.

When `approval_required_enabled` is true, the settings page also describes
approval reminders. The worker displays `approval.required` with the fixed title
`Approval needed` and body `Your session is waiting for your approval. Tap to
review the request.` It opens the same Home session route for review; clicking
the notification never submits an approval. Manager checks pending status,
expiry, ownership, session access, and Pax Auto Approve before delivery. Requests
covered by a saved approval bypass the pending-request path. Deploy this Console
worker before enabling the companion Manager change. Older Managers omit the
optional capability flag, so settings do not promise unsupported alerts.

The session workbench dismisses read turn notifications on this device only.
`completedReplyTargets` requires a durable `turn_done` and the final assistant
reply matching the rendered timeline. An IntersectionObserver watches a marker
after that reply, inside the timeline scroll root; only a visible, focused page
acknowledges it. Opening the app, receiving a terminal signal, or seeing the top
of a long reply is insufficient. Refocus, history updates and session changes
re-evaluate the markers. No permission prompt or worker registration is added.
The browser derives the existing version-1 Manager notification ID from SHA256
of Go-JSON `[user_id, agent_id, session_id, turn_id]`; `read-turns.test.ts` pins
Go-generated vectors, including HTML/Unicode escaping. Coordinate changes to
Manager's stableID contract with this client. Only opaque IDs go to the worker.
The push worker closes exact matching tags through getNotifications/close and
stores at most 512 opaque ID/timestamp receipts in IndexedDB, expiring them
lazily after 24 hours. This handles delayed pushes and worker restarts without
conversation content or cross-device read state. Pushes still call
showNotification before checking receipts; storage failures leave late alerts
visible, while explicit reads still try to close already displayed alerts.

`node scripts/notification-dismiss-browser.mjs` targets port 3356 (override
`PAX_PUSH_PREVIEW_URL`). It exercises the actual Home workbench, real visibility
observer, page/worker messaging and IndexedDB. Account/history and OS display
are fictional fixtures. Loading, unfocused and offscreen replies preserve the
alert; reading its end dismisses only that turn, including a late push after
the app page closes. Other turns/sessions and manual tests remain visible.

Android's small status icon uses the dedicated transparent, monochrome
`public/pax-notification-badge.png`. The full-background app image belongs only
in the notification's `icon`; using it as `badge` produces a solid white block.
Regenerate the badge from the original `pax-icon.svg` geometry with
`node scripts/generate-notification-badge.mjs`; pass `--check` to validate the
96x96 PNG, transparent margin and generated asset without writing it.

`node scripts/notification-settings-browser.mjs` targets local port 3355 (override
`PAX_PUSH_PREVIEW_URL`). It uses fictional API/permission/subscription fixtures,
installs the real worker, and observes its showNotification call after leaving
the app page. It also checks reply preview rendering and actual WindowClient
navigation to a fictional session page. It also holds reconciliation while
returning through client navigation with warm query caches, checks the checking
state and observes DOM mutations for any actionable Enable flash. Synthetic clicks lack browser user
activation, so OS focus is an explicit fixture. It does not prove native OS
display, native notification clicks, or real Android delivery.

The audit also opens the target, changes the same document to another session
via replaceState, and verifies that clicking the target notification actually
returns to its URL and document content. The pre-fix worker fails this Chromium
regression because its Client.url remains the document creation URL, as defined
by the [Service Workers specification](https://www.w3.org/TR/service-workers/#client-url).

`/admin/notifications` is the adjacent Push subscriptions administrator page.
Both pages share `AdminAnalyticsNav`; mobile keeps the Customers bottom item
active for either page. The page honors the effective admin view and queries
`/api/pax/api/v1/user/self/notification-subscriptions`. Manager authorization
remains authoritative. The canonical Worker aggregates fixed US/HK origins;
authorization denial hides cached protected data and outages stay explicitly
partial. Keep regional receiver identities and pagination separate.

`use-subscriptions.ts` reuses the focused scheduler below, with keys scoped to
admin identity, filters and regional cursors. A filter change remounts the
results observer and cancels the old request. Summary counts cover all filtered
records, not just the page. Receiver details use the current snapshot. Never
display endpoint URLs, subscription keys or provider bodies. Subscription
state, last reported permission and latest delivery are distinct. Missing
attempt metadata means `No delivery attempts`; a pending task with zero attempts
is `Not attempted yet`, and provider acceptance is not device display. Customer
details link using the pre-merge `(region, user_id)` references.

Browser QA: `node scripts/subscription-dashboard-browser.mjs` against a local
Next server on 3354 (override `PAX_SUBSCRIPTIONS_PREVIEW_URL`). Fixtures stay in
the test script and screenshots go to `/tmp/pax-notification-audit`.

`/admin/customers` is an administrator-only metadata dashboard. Both navigation
surfaces and the page honor preview-as-user; the Manager independently checks
the current administrator policy. The Worker fans a single same-origin request
out to the fixed US/HK origins, without D1 lookups or provisioning. A regional
authorization denial fails the whole request; outages retain explicitly stale
regional data. Never turn a missing region into a successful zero count.

`features/analytics/use-focused-query.ts` keeps its TanStack observers disabled
and uses `focused-polling.ts` as the sole automatic request scheduler. Fetch only
when visible, `document.hasFocus()` is true, online, and mounted. Blur, hidden,
pagehide, offline and unmount clear timers and cancel in-flight fetches. There
is one request at a time, no catch-up loop, a freshness cooldown on focus, and
exponential error backoff capped at five minutes. Authentication failures stop
the scheduler. Do not add TanStack mount/focus/reconnect/retry triggers to these
queries. QueryProvider's focus listener also pauses existing shell intervals
when a visible window loses OS focus.

Analytics refreshes every 15 seconds while focused. CustomerVisitTracker posts
at most once per minute while a signed-in Console is focused. Neither uses
background beacons, service workers or scheduled backend jobs. Filters and
details use the loaded snapshot. Visit timestamps begin with this release;
legacy `users.last_seen_at` is not reliable visit evidence. Encrypted records
are shown as activity, never counted as confirmed user sends. Non-admin is an
explicit permission filter, not an inferred external-customer classification.

Local browser check: start Next on port 3349, then run
`node scripts/customer-analytics-browser.mjs`. It intercepts API calls with
fictional accounts, verifies two minutes without focus produce zero requests,
and captures desktop/mobile screenshots under `/tmp/pax-customer-audit/`.

This file is for coding agents working on PAX Console. Keep it short, factual, and current. When architecture or integration behavior changes, update this file together with `docs/architecture.zh.md`.

## Model gateway administration

`/admin/model-gateway` is a separate Administrator entry in the shared Settings
catalog, beside Runtime configuration; it also appears in `AdminAnalyticsNav`.
It follows the current effective-admin check and disappears in Preview as user.
The page does not mount its query for a non-admin or preview user, and removes
its user-scoped cache when that view closes or authorization is lost.

`src/features/api/hosting-admin.ts` owns GET/PATCH
`/api/v1/user/self/hosting-admin` through the existing same-origin `/api/pax`
client. It targets the signed-in account's current regional Manager; it does
not change regional routing or WorkOS authentication. Install the matching
Manager hosting administration routes and persistent store before publishing
the page. Administration remains available with hosting disabled, a zero pool,
and disabled models; opening it never sends a generation request.

TanStack Query owns the snapshot, monthly pool/user ledger, model policies,
request outcomes and audit records under `["hosting-admin", userId, filters]`.
Forms own unpersisted drafts and their original revision. Writes require an
explicit Save, never automatically retry, and preserve drafts after errors.
A 409 refreshes server state and requires Reload this form before resubmission.
Model updates include `expected_model_base`, so upstream configuration changes
cannot silently approve a new provider/model. Provider identities are read-only;
API keys, prompts and provider response bodies are not part of these contracts.
Budgets use integer microdollars and monthly periods are authoritative in Manager.
The standalone UI has no dependency on optional free-agent/sandbox lifecycle code.

Monthly token caps are optional: zero means unlimited tokens. User allowance
summaries derive that state from `quota.granted_tokens === 0`, display Unlimited
tokens instead of an exhausted zero balance, and retain spent/reserved token
counts. A zero `remaining_tokens` is only a sentinel for unlimited grants.
Dollar budgets and the shared pool remain enforced. Positive token caps retain
their existing meaning, and the editors explain zero for defaults and overrides.

The pool badge describes its monetary balance (`Funded`, `Zero budget`, or
`Exhausted`), independently of the runtime's Hosting enabled/disabled banner.
`pool.available` also depends on runtime readiness and accounting periods, so a
false value never establishes that dollars were spent. A separate notice explains
when funded credit cannot currently serve requests.

Add model defaults to a searchable OpenRouter catalog through
`apiFetch<ModelCatalog>("/api/v1/user/self/hosting-admin/catalog?provider=openrouter")`.
The configured API base (normally `/api/pax`), credentials, cancellation, deadline
and Manager `JsonResponse` envelope are owned by the existing API client. The
region Worker decrypts the WorkOS session and signs the exact Manager method/path;
Manager's existing administrator guard authorizes catalog reads. Do not bypass
this path with a Next BFF or copy cookies/identity headers in the browser.

Manager owns the fixed public OpenRouter fetch, filtering, conservative integer
accounting rates/caps, and five-minute server cache after authorization. The
browser receives no provider key, route or base URL. Conditional rates are
identified explicitly. A failed or empty catalog never creates a fallback model
list. OpenAI and Anthropic remain secondary manual provider choices using trusted
server routing profiles. Deploy Manager's catalog endpoint before this client.
Selection fills the upstream ID, rates and output cap. The operator reviews the
public alias, moderation and editable accounting fields before an explicit
`model_create` PATCH on the same hosting-admin endpoint. Creation always sends
`enabled: false`; Manager assigns the policy version. A saved catalog entry is
not proof that a provider is connected or generation is ready. Duplicate identity
409 keeps the form editable; stale revision 409 requires an explicit reload and
retains the creation draft. Losing admin access removes the draft and catalog
query. Deploy matching Manager creation support and trusted gateway provider
profiles before publishing this workflow.

## Runtime feature flags and configuration administration

Use the exports from `src/features/flags` for `FeatureKey`, `useFeatures`,
`useFeature`, and `FeatureRoute`. Do not reproduce stage or beta-email logic in
components. `GET /api/pax/api/v1/user/self/features` returns the current user's
resolved booleans. TanStack Query owns this response under
`["features", userId, previewAsUser]`, with a 60-second stale time and window-focus
refresh. The existing Zustand `previewAsUser` state adds `?as=user`, so Manager
computes the ordinary-user view. Loading and errors without cached data are
disabled; a refetch error can retain cached flags. Only a 404 response enables
the legacy `canSeeAdminFeatures` fallback for older Managers.

Collaboration navigation on desktop and mobile uses `collaboration`; its route
wrapper also checks `FeatureRoute` before mounting page queries. Home polls
received envelopes and team invites only when collaboration is enabled and
silently handles a feature denial from a stale flag.
Session Knowledge capsules/injections uses `knowledge_capsules`. Browser and Android
control are in development: the session Browser panel, the browser approval
requests above the conversation, the device runtime Browser section and
`/nodes/[id]/browser` use `browser_control`; the session Android panel and the
device runtime Android section use `android_control`. Keep Customers, Push
subscriptions, Summary developer, and the preview switch on the existing
effective-admin check. Settings organization and individual Settings entry
gates belong to their owning modules; they can import the shared flags exports.
`FeatureRoute` hides children while the first result loads, then redirects a
disabled `/settings/*` route to `/settings` and other disabled routes to `/`.
Its optional `fallbackHref` accepts only those two targets. It guards direct
links but never replaces server authorization.

`/admin/config` contains the regional feature flags, service configuration, and
audit tabs. The sidebar entry is administrator-only; unauthorized direct visits
return to Home. Render the Manager's registry metadata rather than maintaining
a second registry in Console. Reuse `src/components/ui` primitives and route
every label through `t()` with English and zh-CN translations.

Feature stages use `FeatureStageControl` in `components/admin/config`, wrapping
the shared `ui/discrete-slider.tsx` four-stop rail in the list and editor. The stops
describe access scope, not workflow progress. Keep the list's effective value
derived from Query: pointer movement previews only; release, a different stop
label, or a keyboard commit opens the editor with that proposed stage. Edit
opens the same editor at the effective stage. Do not send writes from a slider
event. Cancelling the drawer discards its draft and restores the list; cancelling
or pressing Escape in the impact confirmation returns to the editor first.
Leaving Beta hides the email field but retains its draft for this editor, with
an explicit notice that the list is not used by the selected stage.

All configuration calls use `apiFetch` and
`/api/pax/api/v1/admin/config`, including test, audit, reset, and revert actions.
Append `region=us|hk` to select a target using the same server-side regional
routing and trusted identity forwarding used by customer analytics and
subscription administration. The browser must not fetch a Manager origin
directly or create a second regional identity mechanism. The paired regional
gateway must route this configuration prefix and Manager's existing
`foreignAdminTarget` policy must permit it; deploy that support before relying
on cross-region configuration operations.

Snapshot keys are `["runtime-config", userId, region]`; paginated audit keys are
`["runtime-config-audit", userId, region, key ?? ""]`, with 50 records per page.
Server snapshots and audit records remain in TanStack Query. Region, tab,
drawer selection, and other client interactions are UI state. Never copy
resolved entries or audits into Zustand. `config-admin-store` owns region/tab;
`config-editor-store` creates isolated, non-persisted page and drawer drafts.
Secret inputs remain uncontrolled and are cleared before dispatch. Mutation
variables cache only the action and retained closures cannot re-read plaintext.
Inputs always start empty; only the Manager's masked display can be shown.

Every write, reset, and revert requires a reason (at most 500 characters) and
the target entry's `expected_version`. Reset uses DELETE to remove the database
override; revert restores an audit record's old value, including stored secrets
without exposing them. A 409 refreshes the current entry and shows a conflict;
never retry with a new version automatically. Confirm changes to `off` or `ga`
with the affected feature, regions, and user scope. Use `Badge` for `db`, `env`,
and `default` sources and display pending-restart/vault/degraded state from the
response.

Applying to both regions performs sequential independent writes, using each
region's version and reporting each result. Preserve a successful result when
the other region conflicts or fails; this operation is not atomic. Explicit
review refreshes only failed regions, and retry writes only those regions with
their reviewed versions. Lock the payload and operation during retries. Start new
change explicitly reloads the draft and includes all selected regions again;
reset retries remain DELETE, and secret retries require re-entering the same secret. Keep completed results
visible until a new operation is explicitly started. Copying
US values to HK accepts only non-secret values. Connection tests send the group
and unsaved overrides to `/test` and never persist configuration. A test result
belongs to its region and group; switching regions must not carry it forward.

## Public product overview

`/overview` (English) and `/zh/overview` (Simplified Chinese) are public
Server Component product pages for PaxWorkspace. Only those exact paths bypass
RegionGate in AppProviders; neither mounts account queries. Both share the
layout, diagram, and typed copy in `src/app/overview/`. All workbench routes
keep their existing region/auth flow. Root metadata defaults to noindex, follow;
each overview opts into indexing, has a self-canonical and localized share/JSON-LD
metadata, and links both languages plus English x-default through hreflang.
The static sitemap lists both pages. Language switches are ordinary links, with
no browser-language redirects or cookies. Each page's content wrapper declares
its language; the workbench and root document retain English. See
`docs/public-overview.md` for narrow Cloudflare Access paths and rollout checks.
Do not treat a local 200 as proof of public production access.

## Mobile layout

ConsoleLayout owns visual viewport sizing through `useConsoleViewport` at all
screen widths, including iPad hardware-keyboard accessory bars. Update shell
height/offset CSS variables in one animation frame, without React state updates
or per-composer keyboard padding/scrollIntoView. Lock document scrolling only
while the console is mounted; keep scrollable work areas inside the shell and
mark chat/context scroll roots with `data-viewport-scroll` to preserve reading
position or bottom anchoring. Mobile navigation is positioned inside the shell.
Do not resize the shell during pinch zoom or disable user zoom. WebKit touch
form controls use at least 16px even at tablet/desktop breakpoints.

`SessionDraftInput` alone subscribes to draft text on every keystroke. Session
controls subscribe only to whether the draft is nonempty; submission, queue,
and steer handlers read the current Zustand draft synchronously. Home's new
message draft uses the user-scoped `home:{user_id}` key in the same in-memory
store. Never debounce draft writes or subscribe Home/the timeline to raw draft
text. Completion scrolls its own list and focuses the input with preventScroll.

Existing sessions expose secure secret delivery in the composer + menu, including
E2EE sessions. Reuse NodeSecretChannelPush and the
node-level channel API; never store plaintext in chat drafts or query caches.
Only a successful file receipt is appended to the originating draft (preserving
existing text); the user reviews/sends it. Keep the node-detail entry available.

Session headers keep the title, Project / Agent, and immutable workspace visible.
Rename and runtime reset live in Session actions. One panel-right button opens
Artifacts / Browser (`browser_control` flag) / Android (`android_control` flag) /
Knowledge (`knowledge_capsules` flag); tool evidence is a contextual tab.
Mobile resources use a bottom sheet; desktop keeps a right panel. Home's left
hamburger opens recent sessions, not a duplicate horizontal tab strip.
SessionSettings provides one modal surface for both new and existing sessions:
mobile bottom sheet, desktop centered dialog. Its local context owns only page
navigation, while configuration values and permission mutations keep their
existing owners. Use the shared SettingsRow / SettingsChoice / SettingsToggle
primitives. Model, reasoning, and permission choices replace the panel content;
do not nest a dropdown or native select. Broad permission confirmation also
stays inside this panel and must complete before committing. Back/Cancel never
commit, selection returns home, and closing restores trigger focus. Page
changes focus the heading and reset internal scrolling; reopening starts fresh.
Creation-only controls are wrapped in SessionSettingsHome so they do not leak
onto option or confirmation pages.
E2EE activation displays a readable, non-interactive notice for 2.4 seconds;
the persistent Encrypted state lives in the settings summary and switch. Do not
leave a floating status or click tooltip over the workspace. Home agent choices
use a portaled popover anchored below the trigger with viewport collision handling,
so the composer clipping boundary cannot hide them. Changing agents preserves
the encrypted creation intent.
Image/browser preview close controls use an accessible label without a tooltip.
A tooltip on a dialog's initially focused close button can remain open over
the content; preserve autofocus and keyboard dismissal without that bubble.
MessageAttachment receives its message's attachment list as a gallery. Navigate
only resolvable raster images in attachment order, skip non-images, disable
boundary arrows, and hide navigation for one image. Buttons and Left/Right
keys update the title and position counter. Preview errors/retries belong to
the current image independently of the message thumbnail; render only the
selected image through the existing authenticated attachment endpoint.

The turn-footer gauge represents context used/window (not per-turn tokens).
Its needle and colored arc share a clamped continuous ratio and green-to-red
hue; absent/invalid capacity is neutral and does not imply zero usage.

Mobile layout: keep Queue/Steer/Stop directly accessible on both mobile and
desktop; Steer has its own button beside Queue. Bound the permission
trigger width without shortening its accessible name or menu labels. Do not
show the unavailable voice action on mobile. Project selects use a visible
custom chevron and dark surface while retaining native selection. RunBadge
icon/text must share a no-wrap inline flex container. The mobile topbar has a
44px minimum height plus safe-area padding; reload lives in the user menu.
Inline code flows with surrounding prose; use inline layout with overflow-wrap:anywhere and cloned box decoration, not inline-block. Preserve literal backslashes inside code spans during streaming; they do not escape a closing backtick.

## Encrypted transport boundary

Pairing lifecycle is owned by `pairing-lifecycle.ts` and `use-browser-pairing.ts`.
The owner-only GET `/agents/{agent_id}/e2ee/pairings/{pairing_id}` reports pending,
approved, expired, or superseded. Try retrieving a matching approved package
before interpreting a terminal request; approval deadlines do not expire packages.
Definitive rejected creations drop only their local pending record. Lost responses
and 5xx keep recovery material, and Create new request always sends a fresh ID.
Expired/superseded requests stop approval polling and never disable regeneration.
Unknown/network errors allow checking again and regeneration; automatic retries
are bounded by the known server deadline or the legacy ten-minute estimate.
An explicit check, focus return, or reload may recover an approved package later.
Terminal browser recovery records and server rows are retained, not bulk-deleted.
Deploy the Manager lifecycle/supersession changes before this Console update.
BDD acceptance scenarios live in `docs/e2ee-pairing-lifecycle.feature` and are
covered by lifecycle, transport-recovery, hook-race, and pairing-page Vitest suites.

Home checks the selected agent's browser root-key availability before enabling
E2EE. Missing or unreadable keys show an agent-scoped Pair E2EE link; pending
checks cannot enable encryption. Agent changes preserve encrypted intent but
block submission until the selected agent has a key, without plaintext fallback.
Recheck local availability when the window regains focus after pairing. Store
only readiness in React state; the runtime still validates keys at creation.

The Browser-to-paxd E2EE implementation lives in `src/features/e2ee`.
Keep envelope construction, HKDF/AES-GCM, SSE parsing, and IndexedDB key access
out of React components. The Manager must receive only the serialized encrypted
envelope; never add a root key, plaintext ACP method/params, prompt, tool output,
or native request ID to an HTTP request or log.

The v1 envelope compatibility contract is covered by
`src/features/e2ee/envelope.test.ts` and the matching paxd Go test vector.
Changing the HKDF info, AAD order, JSON normalization, nonce encoding, or
envelope field names requires changing both implementations and their shared
vector in the same rollout.

`src/features/e2ee/transport.ts` owns the encrypted command POST and encrypted
event SSE. Preserve `Last-Event-ID`; advance the cursor only after every frame in
the decrypted batch has been accepted by the caller. For an ambiguous command
POST failure, retain the value returned by `prepareEncryptedCommand` and call
`postEncryptedCommand` again with that exact envelope; re-encrypting the same
business command would change its nonce/ciphertext and correctly conflict at the
Manager. `root-key-store.ts` stores
one development root key per agent in IndexedDB. The manual save/remove tool under Settings /
Privacy & security / Encrypted chats is shown to administrators only, and the `/e2ee` lab is an
administrator route (`AdministratorRoute`); everyone else pairs devices from Encrypted chats. Root keys must not be put in TanStack Query, localStorage, server
components, URL state, or the Manager API.

Encrypted ACP event plaintext carries the paxd-projected `turn_id` beside its
`frames`. The Console must attach that ID to every normalized live event and
replace the locally optimistic `pending-turn:*` ID with it. Canonical encrypted
history uses the same turn ID, allowing the shared timeline reconciler to hand
an active turn from live events to durable history without rendering both.

Manager session resources expose `transport: "manager" | "e2ee"`. The first
encrypted command durably marks that session as `e2ee`; Manager startup also
backfills the marker from existing encrypted commands, events, or canonical
history. Home shows encrypted sessions in the normal session rail with an
`Encrypted` badge. The shared Session workbench selects encrypted history,
event SSE, prompt, and cancel transport only from this server-owned marker.
Never switch a workbench merely because a local root key exists: one agent can
own both plaintext and encrypted sessions. Missing browser key material leaves
an E2EE session visibly locked and must not fall back to `/conversation`.

Home's new-session composer exposes an `Encrypted` toggle. The selection is
passed to the shared workbench as creation intent, not inferred from key
presence. Encrypted creation must check the browser key before creating a
Manager session, create that session, send encrypted `session/new`, wait for its
ACP response, and only then publish the assigned session to Home and send the
initial encrypted prompt. Do not save a Project Target before `session/new`
succeeds. The normal toggle-off path must remain on `/conversation`.

The E2EE workbench currently supports durable history, live frames, prompt, and
cancel and encrypted attachments. Queue, steer, and Manager-projected permission decisions
remain disabled on encrypted turns until their payloads have encrypted ACP
equivalents. `/e2ee` remains a diagnostic lab rather than the product entry.

## Non-Negotiable Project Facts

- Project root: `/Users/jiahangzhang/code-base/project/pax-console`
- Human architecture doc: `docs/architecture.zh.md`
- Canonical design doc: `docs/pax-console-design.md`
- API reference snapshot: `docs/api.json`
- Local browser hostname: `https://paxworkspace.net`
- PAX Manager upstream: `https://api.paxworkspace.net`
- Browser WebSocket upstream: `wss://api.paxworkspace.net`
- Default browser API base: `/api/pax`
- Do not make browser REST calls directly to `https://api.paxworkspace.net` unless the user explicitly asks to debug CORS.

## Required Mental Model

```txt
Browser
  -> paxworkspace.net
  -> Next.js app
  -> /api/pax/* same-origin proxy
  -> api.paxworkspace.net

Browser agent tunnel
  -> wss://api.paxworkspace.net/api/v1/user/self/agents/{agent_id}/tunnel
```

Cloudflare Access and CORS complexity should be isolated in the Next route handler:

```txt
src/app/api/pax/[...path]/route.ts
```

Do not spread Cloudflare cookie handling into React components.

Home has one recent-session rail, grouped by date, with Project filtering and
Project / Agent context per row. Pass the selected `primary_project_id` into both
the paginated session request and its Query key; never filter only loaded pages.
All projects includes unassigned sessions. Agent, Node and archive filters still
apply. Keep scroll pagination and a Load more sessions button for short lists.
Changing the Project filter preserves the open workbench instance and does not
change creation context. Identity/workspace headers share 20px mobile and 24px
desktop horizontal padding; rail text uses 24px left padding.
Projects are logical, owner-scoped, nestable
work groups. Targets bind an Agent to a directory intent. Creation has two
header rows: Project / Agent, then Workspace. Resolve only enabled targets for
that pair: default, then sole match; otherwise require a choice. The workspace
picker separates Saved workspaces and Enter a path. Manual input only commits
on Use this path. Save as workspace target is unchecked by default; persist a
new target only when opted in and native session assignment succeeds. Reuse a
matching enabled target. Scope both path and save intent to Project / Agent;
never implicitly switch agents. Wait for targets to load before project creation.
The Session's optional
`primary_project_id` is immutable. Do not overload that singular field for
future multi-Project labels; use a separate association model.

## Local Development

Expected local env:

```txt
NEXT_PUBLIC_PAX_API_BASE_URL=/api/pax
NEXT_PUBLIC_PAX_USER_SCOPE=self
PAX_MANAGER_URL=https://api.paxworkspace.net
PAX_CF_AUTHORIZATION=<generated by pnpm auth:local>
```

The hosted direct-tunnel default is `wss://api.paxworkspace.net`. During the
cross-account migration, a browser loaded from `ws.lakeward.net` keeps the
legacy `wss://api.lakeward.net` endpoint. Preserve
`NEXT_PUBLIC_PAX_WS_BASE_URL` as the explicit build-time override for a local
or alternate WebSocket origin. `pnpm auth:local` resolves its application URL
from
`PAX_ACCESS_APP_URL`, then `PAX_MANAGER_URL`, then the hosted API default, and
writes that computed URL back to `.env.local` as `PAX_MANAGER_URL`.

The production same-origin REST proxy may use
`PAX_MANAGER_URL=http://pax-manager:9879` on the private Docker network. It
must continue forwarding the inbound `Cf-Access-Jwt-Assertion` so Manager can
validate the matching old or migration Access account without crossing the
other account's public Access boundary.

Optional: `NEXT_PUBLIC_PAX_LOGOUT_URL` overrides the topbar "Sign out"
target. It defaults to `/cdn-cgi/access/logout`, Cloudflare Access's
same-origin logout endpoint. Sign out navigates the browser straight to
that URL (see `LOGOUT_URL` in `src/features/api/client.ts`); it does not
go through the `/api/pax` proxy.

`next.config.ts` must keep:

```ts
allowedDevOrigins: ["paxworkspace.net", "*.console-dev.paxworkspace.net"];
```

Additional LAN origins may be supplied at dev startup through the
comma-separated `PAX_ALLOWED_DEV_ORIGINS` environment variable. Do not hardcode
developer-machine IP addresses in `next.config.ts`.

It also sets `Cache-Control: no-store, max-age=0` for `/_next/:path*`. Keep this while developing through `paxworkspace.net`; otherwise Cloudflare/browser caching can serve stale Turbopack chunks after UI layout changes.

Use `pnpm dev` for local development. It first runs the local Cloudflare Access
token sync and writes `PAX_CF_AUTHORIZATION` into `.env.local`, then starts
Next.js. Normal development should open:

```txt
http://localhost:3000
```

If the app is accessed through Cloudflare Tunnel, open:

```txt
https://paxworkspace.net
```

Tunnel mode is for validating the real Cloudflare Access entrypoint, cookie
forwarding, and browser WebSocket behavior.

For team development, prefer localhost plus automatic `pnpm dev` auth sync over
one Cloudflare Tunnel per developer. Use `PAX_SKIP_AUTH_LOCAL=1 pnpm dev` only
when intentionally debugging without token refresh.

To test against a local `pax-manager`, point the server-side proxy upstream at
the local port and keep browser API calls on `/api/pax`:

```txt
NEXT_PUBLIC_PAX_API_BASE_URL=/api/pax
NEXT_PUBLIC_PAX_USER_SCOPE=self
PAX_MANAGER_URL=http://localhost:19879
PAX_CF_AUTHORIZATION=local-dev
```

Then start:

```bash
PAX_SKIP_AUTH_LOCAL=1 pnpm dev
```

`PAX_SKIP_AUTH_LOCAL=1` only prevents `scripts/sync-cloudflare-access-token.mjs`
from overwriting `.env.local`; it does not satisfy the proxy identity check.
Keep `PAX_CF_AUTHORIZATION` set. Use a real Cloudflare token if the local
manager validates JWTs; `local-dev` is only for local manager configurations
with dev auth bypassed.

## Cloud Run Deployment

Production is expected to run as a Dockerized Next.js service on Cloud Run,
usually created with Cloud Run "Connect repository" against the GitHub repo.
The root `Dockerfile` builds `next.config.ts` with `output: "standalone"` and
runs the generated `.next/standalone/server.js` on `PORT=8080`.

Expected Cloud Run env:

```txt
NEXT_PUBLIC_PAX_API_BASE_URL=/api/pax
NEXT_PUBLIC_PAX_USER_SCOPE=self
PAX_MANAGER_URL=https://api.paxworkspace.net
```

Do not set `PAX_CF_AUTHORIZATION` as a production fixed secret. Production
should receive the user's Cloudflare Access identity at `paxworkspace.net` and
forward it through the same-origin `/api/pax` proxy.
Direct browser agent tunnels connect to `wss://api.paxworkspace.net` and require a
Cloudflare Access session valid for that API hostname.

## State Ownership

Icon-only toggles use the shared `Button` tooltip. Enable `tooltipOnClick` when
the explanation must also appear after a touch/click; keep the toggle's state
available through `aria-pressed` and its action through `aria-label`.

TanStack Query owns server data:

```txt
current user
resolved feature flags
regional runtime configuration/audit records
nodes
agents
sessions
messages
mailbox history
teams
team members/invites/agents
friends
envelopes
knowledge capsules/injections
metrics
pagination
cache/refetch/invalidation
```

Zustand owns client-only UI state:

```txt
active ids
sidebar state
drawer state
composer drafts
local filters
temporary UI selections
admin preview-as-user mode
```

The mobile Home workbench also keeps a user-scoped open-session workset in
`localStorage`. Persist only the ordered `session_id` list; session names, run
state, and ownership continue to come from the TanStack Query session list.
Closing a top tab is UI-only: it must not archive or delete the durable session,
stop a turn, or cancel the agent. Only the active tab mounts
`SessionWorkbench`.

Admin-only tools and remaining experimental UI must use the shared effective
admin view. A real admin can enable `Preview as user` from the top-right user
menu; flagged features then use Manager's `?as=user` calculation, and
administrator tools remain hidden. Knowledge panels use the
`knowledge_capsules` flag; fake inquiries, image attachment, and voice input
retain their existing effective-admin policy. Tool evidence and the read-only Session
Artifacts panel remain available to all session users. The Artifacts panel
supports list, refresh, signed preview, and download; it does not expose the
legacy browser upload control.
The Collaboration navigation group uses `useFeature("collaboration")` on both
desktop and mobile. Its availability follows Manager's stage and trial list,
including the ordinary-user preview.

Workspace search is available to every authenticated user, including admins
using Preview as user. It is an owner-scoped production feature, not an
admin-only experimental control.

Never duplicate server resources such as nodes, agents, sessions, messages,
teams, friends, envelopes, or knowledge capsules into Zustand.

## REST API Rules

`apiFetch` keeps a twelve-second deadline through JSON body consumption, including
when a query supplies its own AbortSignal. It forwards caller cancellation and
cleans up timers/listeners after settlement. TimeoutError is distinct from caller
AbortError. Secretary progress exposes a timeout and Refresh action immediately
without automatic immediate retries; its ordinary thirty-second polling remains.

### Workspace search

`/search?q=...&kind=...` is the authenticated search surface. The shell exposes
Search in both desktop and mobile navigation. The desktop quick-search field
uses a native GET form to this route. `kind` is `all`, `session`, `message`, or
`summary`; the URL owns the submitted query and kind, while input drafts,
source selection, paragraph view, and source pagination stay local to the page.

`src/features/api/workspace-search.ts` owns raw POST search and source read
requests. `workspace-search-groups.ts` owns the Console's grouped search and
per-group match pagination. Both use `apiFetch(userPath(...))` through `/api/pax`; do not add
browser-to-Elasticsearch traffic or owner IDs to request bodies. Manager
derives the owner from authentication and rechecks the source in PostgreSQL.
Console requests POST `/search` with `group_by: "session"` and a limit of twenty
groups, not twenty documents deduplicated in the browser. The response retains
an empty `hits` array and adds `groups`, each with an opaque `key`, the current
canonical session `title` (or a standalone source title), optional agent/session IDs, up to three best-first
`matches`, and `matches_has_more`. Summary or standalone groups may lack a
session ID; never infer one from a summary subject or group key. The default raw
search/MCP response remains unchanged when grouping is omitted.
Deploy Manager's grouped search support and complete its index migration before
publishing this Console. An unavailable grouped projection returns 503 rather
than a partially grouped raw-document page. The Console's
`workspace-search-results.ts` handles only the exact migration-readiness 503
(`Grouped search requires the search index migration to finish`) by starting a
fresh raw search. This mode displays individual matches and counts documents,
not sessions; its next pages retain the raw mode and cursor. A grouped
continuation never falls back with its grouped cursor. Other service failures,
authentication failures, invalid queries, and version conflicts retain their
existing error states. Try grouped search or submitting the same query resets
the complete result stream and attempts a new grouped first page.

Additional matches use the same POST `/search` with the original query, kind
and session filters, the exact `group_key`, and a separate raw-hit cursor;
omit `group_by`. Only request this stream after an explicit Load more matches
action. Its first page may repeat initial matches, so merge by exact ref,
including the summary revision or message hash/canonicalization version. An
empty filtered page may still have a continuation. `matches_has_more` promises
only more candidates to check, not an exact authorized total. Group pagination
uses its own opaque cursor. A grouped `pagination_limited: true` without a
continuation means Manager reached its bounded group window; show a hint to
narrow the query instead of implying every result has been displayed.

Search splits terms on Unicode White_Space (`strings.Fields` on Manager),
deduplicates them case-insensitively and matches them in the same indexed/current
object, in any order. Each term may match its title or body as a contiguous
literal substring, including single Chinese characters and literal punctuation.
More distinct matching terms rank first, so all-keyword matches precede partial
matches. ASCII identifier-boundary match counts break ties, then newest. This
is one ranked result stream, with no separate keyword-fallback request. Manager enforces
at most 16 distinct nonempty terms and the
existing 256-character limit; Console keeps the raw internal query whitespace,
shows limit guidance and surfaces input errors without client-only term
rejection. This does not invoke a model or perform semantic expansion.

TanStack Query owns group pages, per-group match pages, and source reads. Keys
include the authenticated user, query, kind/session filters, page size, and
the exact group or source ref. Grouped and raw match cursors never share a
query key. Group reads always revalidate on mount; enabling a previously
disabled expansion also rechecks a warm cache. Wait for entry revalidation
before showing cached data. A new user, query, or kind remounts the selection
surface. Never put snippets, receipts, source bodies,
or search cursors in Zustand or localStorage. The opaque search cursor belongs
only to that search; it is not a Secretary processing checkpoint. An expired
cursor requires restarting the result set. Submitting the same query also
restarts it so newly indexed messages can appear.
Authentication failures hide cached results and the selected source. Explicit
restart clears the selection before resetting the query, so a recent source
cache cannot reappear while authentication is being checked again.

`src/components/search` renders one compact card per returned group. The
results fill the available width until a source is selected; do not mount a
placeholder beside them. Selection opens the desktop 42% results / remaining
source split. Closing the source restores the single full-width result pane.
Session-backed cards use the canonical session name; the next two lines contain the best matching
source's actual snippet. The disclosure expands one-line source rows with an
inline type label and ellipsis. Counts describe currently displayed matches,
not a full-result total. Selecting a card previews its best hit; selecting a
source row previews that exact hit. The source reader reads
the hit's exact content hash or summary revision. Message views default to
the backend-selected view and can expand to first, last, or full visible text;
long views are paginated and context messages open by their own exact refs.
A version conflict offers an explicit current-version read. Summary coverage
and child-summary links retain their frozen versions, including when the
original message has since changed. Permission and deletion failures display
an unavailable state. A search hit never authorizes a subsequent read.
Nested source selections retain the previous reader and its exact ref, view,
pagination and reading position. Back returns one level, including from message
evidence to its originating summary; Close returns to the unchanged result
list. Choosing a different search result starts a new reader path. On mobile,
the detail fills the result area and replaces the search controls with compact
Back/Close navigation. Returning restores expanded cards and result scrolling;
the shell and bottom Search navigation remain in place. A 401/403 from group,
match or source reads hides all cached search content until access is checked
again.

The summary pane is read-only. Summary publication belongs to Secretary via
the Manager API/MCP adapter; Console does not generate summaries or start a
background agent. SearchBox accepts normal controlled-input and form props.
Literal highlights split each term with Unicode White_Space, deduplicate them
case-insensitively, find longest terms first and merge overlapping intervals.
They preserve original Unicode text boundaries and render React text nodes,
never raw HTML or query-built regular expressions. NEL is a separator; BOM is
literal. Browser case folding is only for presentation; Manager remains the
authority for validation and matching. Deploy the paired Manager multi-term
query change before this Console hint/highlight update; no index rebuild is
needed for this query behavior.

Message sources open Home using `/?session_id=...&message_id=...`, with the
canonical PAX session and message IDs. Session-only sources retain the normal
session link. Home preserves a message target through session resolution and
legacy URL normalization; choosing another session clears it. A target in
an unloaded or filtered-out session resolves its node/agent context through
`useUserSession` and the canonical permission-checked GET `/sessions/{session_id}`;
do not scan session-list pages or require an online agent. Known context keeps
the existing scoped detail route. Exact session ID and context are checked
before mounting its workbench; denied/missing sessions show unavailable, and
temporary failures offer Retry session without exposing another session or
cached denied metadata. Deploy the paired canonical metadata Manager endpoint
before this Console change. A target in
loaded durable history is scrolled into view and briefly highlighted. Preserve
its canonical boundary when compacting adjacent text segments, assemble its
existing parts, and expand a selected long user message.

For unloaded targets, `runtime/session-message-window.ts` resolves the current
message through the owner-checked source read, verifies its session, agent and
positive safe sequence, then reads two bounded history pages: up to 26 records
before `seq + 1` (including the target), and 25 after `seq`. No full-history
search loop is added. The resulting focused window has its own identity-scoped
TanStack cache, older/newer cursors and Back to latest control. It never replaces
the latest history cache or owns live-turn calibration. A missing target or
denied read cannot be presented as a successful jump; cached target content is
hidden on errors and during entry revalidation. Window caches are discarded on
exit; revisiting rechecks the anchor and current history access. Changing
targets/identity cancels old reads. Sending, queueing or steering returns to
latest so live output remains visible, without remounting the session runtime.
These links show
current session history; frozen summary evidence remains in the source reader.

See `scripts/search-smoke/README.md` for real browser verification against the
isolated Manager/PostgreSQL/Elasticsearch fixture stack. Do not use production
data for this fixture runner.

Use:

```ts
apiFetch(userPath(userId, "/..."));
```

from:

```txt
src/features/api/client.ts
src/features/api/resources.ts
```

Do not add `Content-Type: application/json` to GET requests. It can trigger unwanted CORS preflights if the base URL is ever remote.

Keep resource hooks thin. Components should compose hooks rather than build URLs manually.

Session history uses the session-scoped endpoint:

```txt
GET /api/v1/user/{user_id}/sessions/{session_id}/history
```

PAX Manager resolves and authorizes the owning agent from the durable session.
The legacy agent-scoped history endpoint remains backend-compatible, but new
Console reads must not derive history ownership from the currently selected
agent.

The paxd control tunnel supports one outstanding query request/response per
node. UI reads for daemon status, harnesses, and connections must be sequenced;
do not launch them with `Promise.all`. Commands are
asynchronous: mutation responses acknowledge receipt, then the UI polls the
agent connection inventory until the requested generation, restart nonce, and
runtime phase have converged. The command ACK is not the runtime completion
signal. Connection inventories include disabled entries and may retain soft-deleted
history. Hide `desired_state: deleted` rows from actionable lists and counts, and
recognize them as completed removal even when an older runtime status remains.
Stopped/disabled connections remain visible. Never wait for physical row deletion.

Agent detail also mounts `NodeDaemonControl`, scoped by exact `cloud_agent_id`.
Its Edit settings action exposes the shared Slots/runtime form; discovery,
creation, and harness inventory remain node-only. Never infer a connection from
its name or pick the first connection when an agent has no matching binding.
Both entry points use the same node query cache and command reconciliation.

Collaboration and knowledge resources are normal user-scoped REST resources:

```txt
/teams and /team-invites
  Team membership, invites, and team agent grants. Invite UI must explicitly
  send member/operator; do not rely on the backend default role.

/friends
  Accepted friend relationships gate envelope delivery.

/envelopes
  Mailbox-like cross-user delivery for knowledge capsule payloads.

/knowledge-capsules and /sessions/{session_id}/knowledge-injections
  Reusable session knowledge and system_handoff delivery into sessions.

/attachments
  User prompt attachments are input-only. Browser code creates an attachment,
  dispatches the returned upload ticket by `upload.protocol`, completes it
  through the manager, and only then references the returned `attachment_id`
  inside `/conversation` content blocks. `s3_presigned_put` sends one direct
  PUT with the exact ticket headers. A 412 from that write-once PUT is an
  ambiguous stored success, so the browser continues to manager completion;
  the manager's HEAD validation remains authoritative. Other non-2xx responses
  fail. `gcs_resumable` retains the legacy initialize-then-PUT handshake.
  Unknown protocols must fail before uploading. Attachments are not agent-bound.
  Home and session composers share ComposerDropZone for multi-file drops into
  the input surface; keep the file-picker path as well. Only file drags prevent
  browser defaults, with nested drag feedback cleared on leave/cancel/drop.
  Reuse the same upload pipeline and an in-flight guard. Encrypted sessions
  reject file drops and picker uploads; encryption cannot be enabled mid-upload.
  ComposerAttachmentStatus uses neutral upload/waiting feedback, and a compact
  dismissible error with technical details collapsed. Do not style ordinary
  upload progress or waiting for the current turn as a warning.

/artifact-publications/{publication_id} and
/artifact-publications/{publication_id}/content/main
  Agent publish_artifact output is output-only. The browser never uploads file
  bytes itself; the only browser-initiated publications are local file fetches
  below (`origin = "user_fetch"`), which paxd uploads. The session timeline
  detects `message_type = "pax:artifact"`, polls
  publication state until `available` or `failed`, and uses the publication
  content endpoint for preview/download URLs. Treat publication ids as the UI
  card key; do not manage lifecycle by artifact id.

/sessions/{session_id}/artifact-fetches/check?path= and
/sessions/{session_id}/artifact-fetches
  Local file links (`LocalFileLink`, used by MarkdownMessage local hrefs, tool
  input paths, and diff headers) always show the real path as the tooltip and
  copy only the clean absolute path. SessionWorkbench mounts
  `LocalFileFetchProvider`; it is disabled for E2EE sessions, offline
  nodes/agents, and unsaved sessions, and absent elsewhere (artifact viewer,
  standalone pages), so those links stay copy-only. Clicking an enabled link
  runs check (`{allowed, path, filename, size_bytes?, denial?}`), shows the
  full path for confirmation, then POSTs `{path}`: `accepted: true` returns an
  ArtifactPublication polled with `useArtifactPublication` and rendered with
  `PublicationArtifactViewer`; `accepted: false` returns
  `denial: {code, rule, message}`. HTTP 503 means the node is offline and 409
  means an E2EE session. The "already fetched" map is client-only Zustand state
  (`useLocalFileFetchStore`). Behavior scenarios: `docs/local-file-links.md`.

  A complete standalone `visualize` block in Markdown is another local-file
  entry point. It displays the filename and reuses this manual check/fetch flow;
  both `{path}` and `{path, mode: "wide"}` payloads are accepted. Incomplete
  streaming output and code examples remain text. Missing/invalid paths are not
  converted. No publication, upload, or visualization execution starts on render.
  `remark-local-file-references.ts` also converts complete Codex file citations
  (`:codex-file-citation{path="..." ...}`) into the same manual file links. These
  may be standalone or inline. Code/link examples, escaped markers, unfinished
  directives, and invalid/non-local paths remain literal. Citation metadata
  (kind/purpose/sheet/range/page) does not change the fetch target or start work.

/artifact-uploads, /artifacts, and /sessions/{session_id}/artifacts
  The Session Artifacts panel reads artifacts through TanStack Query and lets
  every session user preview or download content through manager-issued signed
  URLs. The Console no longer exposes the legacy browser upload flow.
  SessionArtifactsPanel owns local list/preview navigation. Selecting a row
  replaces the list with an auto-loading shared viewer; Back to artifacts
  restores the list scroll position and focused row. Do not append the preview
  below the full list. Resource panel headings, tabs, and close controls stay
  fixed while content scrolls independently.
```

## Conversation Runtime Rules

Session runtime display state has one durable authority: the session API's
`runtime_status` field (`idle`, `running`, `waiting_approval`, or `unknown`). Lists,
details, Home work items, and mobile activity dots must not fall back to
`status`, `run_status`, ACP frames, observer state, or agent connectivity. The
current workbench may optimistically overlay `running` or `waiting_approval`
while that window owns an explicitly submitted conversation turn. A local ACP
`end_turn`, conversation error, or acknowledged stop immediately overlays
`done`, `error`, or `cancelled` even when the last `runtime_status` snapshot is
still active. This overlay also controls the current window's composer, stop,
queue, and stream behavior, but is never persisted as session status.
The active workbench polls session detail every 5 seconds; other session
consumers retain their own fallback intervals. ACP `end_turn` and observer
replayed terminal markers immediately invalidate session runtime/detail/list
queries; this notification is separate from durable `turn_done` and must not
transfer history ownership early. Detail runtime transitions also invalidate
session lists, covering an end-frame refresh that raced the final paxd snapshot.
`useUserSession` stamps each successful result with client-only
`runtimeSnapshotRequestedAt`, captured before the request starts. After an owned
turn is accepted, a read started after acceptance returning `idle` clears its
local streaming/approval overlay. Do not require first observing `running` or
matching `latest_turn_id`: that field belongs to the durable history head and
can lag execution. Cached/pre-acceptance requests cannot finish a new prompt.
Use `runtime_turn_instance_id` to distinguish a newer live turn from a local
terminal overlay. Match observer/history completions to the owned turn and
ignore callbacks from aborted streams. A terminal overlay controls both the
header and composer, and cannot mask a newer server-owned turn.
The composer derives its busy state from the same resolved status as RunBadge
for both Manager and E2EE sessions. Queue-following and observer subscriptions
may remain active after completion; they do not themselves block a fresh prompt.
Encrypted session bootstrap continues to block prompts until initialization finishes.
paxd snapshots are the only durable runtime writer. A node-control disconnect
preserves the last execution state and timestamp; it does not turn it into
`unknown`. The workbench badge shows `paxd offline` when the node API reports
`online: false`, without changing the execution state. Node lists poll every
15 seconds by default, every five seconds in the workbench, and refresh on
foreground return; offline nodes continue polling so recovery clears the badge.
Legacy `unknown` values
remain blocked until a new snapshot or explicit reset.
E2EE workbenches follow the same canonical
status rule; their local decrypted stream may optimistically overlay an owned
turn but must never replace a server-reported active or unknown state with idle.

After Manager admits a prompt, it owns ACP execution and durable completion
independently of the `/conversation` SSE reader. If the workbench unmounts
before `turn_started`, the submission waits for acknowledgement before
detaching its reader. A rejected submission leaves its draft available.
A recoverable `/conversation` SSE transport failure, including EOF before a
terminal envelope, keeps the run
displayed as `running` and immediately hands ownership to the session `/events`
observer, even if the canonical running snapshot has not arrived yet. A
successful observer connection clears the transport notice; observer
`turn_done` or `no_running_turn` completes the local display and starts a
whole-turn history calibration. Every page must be read and the result must
contain that turn's `turn_done` marker before committing; failures are retried
on subsequent metadata polls without discarding the displayed transcript.
A same-session active-turn conflict or already-sent approval response attaches
to `/events` without repeating the POST.

For a rare false-alive projection, the workbench overflow menu calls:

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/runtime/reset
Content-Type: application/json

{ "expected_turn_instance_id": "<runtime_turn_instance_id>" }
```

This is a compare-and-reset request. The UI must echo the current read-only
turn instance ID, confirm the action, explain that it does not cancel or
terminate the underlying task, and invalidate session detail plus both session
list query families after acceptance.

The current runtime files are:

```txt
src/features/runtime/agent-tunnel-runtime.ts
src/features/runtime/use-agent-tunnel.ts
src/features/runtime/conversation-run.ts
src/features/runtime/use-conversation-run.ts
src/features/runtime/normalize-tunnel-frame.ts
src/features/runtime/merge-session-events.ts
src/features/runtime/session-events.ts
```

The session workbench sends user prompts through the manager-side conversation
run endpoint:

```txt
POST /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/conversation
Accept: text/event-stream
Content-Type: application/json
```

On creation screens, sending with no text or attachments initializes an empty
session immediately. If no workspace is selected automatically or manually,
the new session uses `/tmp` and keeps any selected project. There is no separate Advanced / Create empty action.
Use a leading-edge 500 ms repeat guard plus an in-flight lock shared by keyboard
and button submission. Existing sessions never send an empty user message.
Manager transport uses `initialize_only: true` with creation-only workspace,
Project and permission fields; it must not manufacture a prompt or turn. E2EE
uses its normal encrypted native bootstrap with an empty initial prompt and
skips session/prompt. Preserve native-assignment ordering and transport safety.
Home passes a one-shot initialInitializeOnly intent to the shared workbench.
Clear the session composer synchronously when submission starts, before waiting
for `turn_started` or the send promise. Restore the exact draft on rejection only
if it has not been edited since submission. Acceptance and completion must not
clear later input, even identical text; a stream failure after acceptance must
not restore the already-sent prompt. Keep the repeat and in-flight guards intact.
After a plaintext session is assigned, the same permission selector remains
available. Selecting a choice posts to the session-scoped permission endpoint;
the UI only accepts the returned effective session config after Manager has
successfully applied the corresponding live ACP mode or config option.

For plaintext sessions, the workbench also reads the agent's durable session
configuration snapshot:

```txt
GET   /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}/configuration
PATCH /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}/configuration/options/{config_id}
POST  /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}/configuration/refresh
```

Manager updates this snapshot from `session/new`,
`session/set_config_option` responses, and
`session/update:update.sessionUpdate=config_option_update`. The Console polls
the snapshot every 10 seconds, so model, reasoning, and boolean fast-mode
changes reported during an active turn become visible without recreating the
session. Select changes are restricted to values in the latest advertised
catalog. Permission-category `mode` remains owned by the permission selector.

ACP has no standard read-only model-list query. The refresh endpoint re-applies
the current model config value (or the first non-permission config when no
model option exists) through `session/set_config_option`; that method's
response is the fresh complete `configOptions` snapshot. This request may run
alongside an active prompt, but other config controls for the session are
serialized. Treat refresh as a deliberate no-op write, not a read-only RPC.
When an agent reports legacy `models.currentModelId/availableModels` without a
standard model option, Manager projects an editable `model` option into the REST
snapshot. The existing selector submits advertised IDs through the same PATCH
endpoint; Manager uses `session/set_model` and persists the selected ID only
after acknowledgement. Standard model options take precedence. A rejected or
busy-agent request leaves the displayed selection unchanged. Legacy model
switching does not refresh the catalog or invent reasoning controls. Older
Managers that expose only `legacy_models` remain display-only. E2EE sessions do
not expose this Manager-owned snapshot. Both paxd and any direct tunnel client must advertise
`clientCapabilities.session.configOptions.boolean={}` during initialize so
agents can include boolean options such as fast mode.

Failures before the SSE stream starts use the standard JSON API envelope:

```json
{
  "data": null,
  "code": 409,
  "message": "project is archived"
}
```

After the stream starts, failures arrive as an SSE error envelope with both
`status_code` and `message`. The Console preserves those values in `ApiError`
and displays them as `HTTP <status>: <message>`.

While a turn is running, the workbench stop button calls:

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/turn/stop
Idempotency-Key: <client-generated command id>
Content-Type: application/json
```

with `{ "reason": "user_requested" }`. This sends a manager-side stop command
and does not abort the browser's active SSE reader; live updates can continue
until the backend and agent finish cancelling.

The session observer automatically reconnects when the browser `fetch` stream
fails at the network layer, ends before a terminal event, or receives a
transient 408/429/502/503/504 response. It keeps the same history cursor and
buffered timeline, uses capped exponential backoff, and stops retrying on
authentication, other non-transient API errors, unmount, or session change.

While a turn is running, composer submit queues the current draft through:

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/turn/queue
Idempotency-Key: <client-generated command id>
Content-Type: application/json
```

with `{ "input": "..." }`. The backend keeps one replaceable queued draft per
session; sending queue again before dispatch claims the slot replaces the
pending draft. Manager persists the slot and sends it when an applied paxd
snapshot confirms the session is idle, independently of the browser stream.

The steer button calls:

```txt
POST /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/turn/steer
Idempotency-Key: <client-generated command id>
Content-Type: application/json
```

with `{ "input": "..." }`. This is manager-side stop plus queue: it sends the
ACP `session/cancel` notification for the current prompt, then runs the queued
prompt after paxd reports idle. Closing the page does not cancel the queued
dispatch, and pending slots survive Manager restart. The existing
`/conversation` SSE request is not the queued turn owner.

The workbench observes background or second-window turns through:

```txt
GET /api/v1/user/{user_id}/agents/{agent_id}/sessions/{session_id}/events?turn_id=<turn_id>&after_seq=<head_seq>
Accept: text/event-stream
```

For a standalone `/sessions/{session_id}` route, the frontend first locates the
session in the paginated flat sessions list and uses its authoritative
`node_id` and `agent_id` for queue and observer requests. It must not fall back
to the first available agent while that lookup is pending.

The endpoint is pinned to one business turn. Omit `turn_id` only on the first
connection to select the active turn (running or waiting for approval); an idle
session emits `no_running_turn` without replay. Reconnect sends that same
`turn_id` and the last committed `head_seq` as `after_seq`. The legacy
`after_message_id` is rejected, not silently ignored.

The stream starts with `turn_start`, replays the complete durable turn as
`history_item`, and commits the batch with `head`. Subsequent items replace
message versions by `message_id`; `history_remove` removes superseded display
rows. `session_seq` orders rows but does not change when text grows, so reconnect
must refresh the prefix even when a watermark is supplied. A cursor ahead of
the target turn returns 409. The browser immediately retries that same turn
with no cursor. A second 409 on the cursor-free request surfaces as an error.

Manager currently checks the durable turn every 500 ms and sends changed
versions. The browser also polls session metadata every five seconds while visible and
uses durable history to repair gaps and calibrate completed turns. `applyObserverTranscript` stages a reconnect batch
until `head`, retaining the prior view if replay disconnects halfway through.
A committed snapshot replaces that turn's previous history/conversation view.
A durable `turn_done` marker ends the stream. History retakes ownership only
after every page of the target turn has been fetched successfully. `resync` reconnects to the same turn. Legacy ACP observer
normalization remains for compatibility with older servers.

Deploy Manager and Console together: old Console uses a rejected cursor
parameter, and the snapshot contract is not supported by the old Manager.

New sessions usually send `{ "input": "..." }`; when prompt attachments are
present, the browser sends structured `content` blocks instead:

```json
[
  { "type": "text", "text": "Please inspect this file" },
  { "type": "attachment", "attachment_id": "att_..." }
]
```

Continued sessions add `"session_id": "sess_*"`. A `turn_started` acknowledgement
clears only the attachments included
in that submission; do not wait for the response stream to finish or clear files
added for a later prompt. Keep sent attachment names and MIME types on the live
user event, and recover them from durable `session/prompt` resource links for
history. User message bubbles show file labels and lazy image thumbnails for
PNG, JPEG, GIF, WebP, AVIF, and BMP. Clicking a thumbnail opens a keyboard-accessible
dialog with the full image; failed loads retain the filename and a retry action.
`GET /attachments/{attachment_id}/content` goes through the same-origin proxy;
Manager checks ownership, completion, and storage bucket before issuing a
short-lived signed object redirect with `Cache-Control: private, no-store`.
History recovers IDs only from the direct `att_<48 hex digits>` parent directory
in Paxd's localized file URI. Unknown legacy resources remain labels; never use
node-local `file://` paths as browser image URLs. Queue/steer endpoints remain
text-only. The browser reads the POST response body as a stream of default SSE
`data:` messages. Each message is a PAX envelope:

```txt
type=session       Save the returned manager session id and replace the URL.
type=turn_started  Adopt the opaque business turn_id before visible output.
type=acp           Pass envelope.frame to normalizeTunnelFrame; preserve turn_id.
type=turn_done     Complete that business turn after durable history is query-visible.
type=done          End only this request stream; it has no turn_id.
type=error         Surface the message and end the streaming state.
```

`approval_required` and `interrupted` preserve the active business `turn_id`.
A `permission_required` interruption pauses that turn; the following request-
scoped `done` must not complete it. Permission resume reuses the same turn ID,
while a queued follow-up receives a different ID. Durable history stores all
turn projections with `turn_id` and ends the turn with a
`message_type=turn_done`, `status=complete` marker. Timeline reconciliation
keeps history, the owned conversation stream, and observer replay as separate
ordered sources; it must not timestamp-sort them because replayed ACP frames
receive client arrival timestamps. A locally owned conversation replaces only
that turn's agent projection while retaining the durable user prompt. The
identified current active turn (including its prompt and tools) is pinned after
all other events, preserving its internal order even when pagination exposes an
earlier history anchor. Use local active ownership before reported runtime
ownership, including pending IDs. Retained previous streams keep their history
positions; calibrated/snapshot-owned turns are never moved by stale runtime
metadata. Unknown active IDs keep the existing conservative ordering.
A committed observer snapshot replaces the full target turn; message identity,
not repeated-text filtering, determines the resulting projection. Once all pages of the completed turn have been calibrated, durable history owns the turn.
Durable storage may aggregate every `agent_message_chunk` in that turn into a
single row anchored at the first chunk. History normalization therefore places
that aggregate after the turn's work events and immediately before the durable
turn boundary. Consecutive `text_layout=segment` rows with adjacent
`session_seq` values are one visible text block and must be concatenated
without inserting whitespace. Loaded, consecutive `session/set_config_option`
requests and `config_option_update` notifications that produce no display event
do not interrupt that text block. They must belong to the same session and
cannot carry a conflicting turn ID. Sequence gaps, other records, visible work
events and a selected search target preserve the segment boundary. Live streams
continue to use receipt order. This display normalization also repairs existing
history without rewriting stored messages.

Background subagent completion notices also leave an uninterrupted answer in
one text block. Identify them from adapter lifecycle metadata, or the matching
adapter-generated completion ID and title in compact history. Keep the notice
inspectable after the assembled answer and label completion-only activity as
`Subagent completed`, without a synthetic work duration. History must still
have consecutive sequence values in the same session/turn; real tools, missing
records and selected search targets retain their boundaries.

The Codex header separately shows `N sub agent active` for direct children.
Normalize `rawInput`/`raw_input` lifecycle notices into `codexSubagent`; compact
history preserves them as `tool.codex_subagent`. `started` adds a child and
`completed`/`interrupted` removes it, keyed by session and child thread ID.
Interactions and tool-operation completion do not change the count. Deduplicate
lifecycle call IDs across history/live replay, including tasks on a reused child.
Count the underlying history, conversation and observer events rather than the
visual timeline, which can hide late notices after main-turn completion. While
plain-session children remain active, refresh history every three seconds on a
visible, online page so completion is received after the main observer closes.
Stop refreshing when the count reaches zero, access is denied or the session is
left. This counter never updates the main agent's status or keeps its turn open;
the existing Claude counter is unchanged.

Session names are updated through the existing node/agent-scoped endpoint:

```txt
PATCH /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/sessions/{session_id}
{ "name": "Release planning" }
{ "use_reported_name": true }
```

Manager responses expose the effective `name`, the latest agent-provided
`reported_name`, and `name_is_custom`. A custom name takes precedence over
periodic paxd session reports until the user explicitly restores the reported
name. After a successful update, refresh both session metadata and the
user-scoped `session-list` query namespace.

Each daemon agent connection exposes `report_local_sessions`. It defaults to
`false` and can be changed from the connection edit form. When disabled, paxd
must omit sessions discovered only from local agent logs, while continuing to
report native sessions present in its manager-created ACP route table. This
exception keeps Console-created session discovery and reported-name updates
working without uploading unrelated local sessions.

Paxd also forces this route-only behavior whenever more than one configured
remote identity shares the same normalized Cloud API URL. Local paxl results
have no account ownership metadata and must never be fanned out across those
accounts, even if a connection has explicitly set `report_local_sessions=true`.

`AgentTunnelRuntime` is retained for direct ACP tunnel experiments and legacy
coverage, but React session components should use `useConversationRun` for
normal composer sends. Components must not build or parse raw ACP frames.
The manager now owns this ACP startup/send flow:

```txt
connect wss://api.paxworkspace.net/api/v1/user/self/agents/{agent_id}/tunnel
initialize
authenticate, only when initialize returns a usable auth method
session/new, lazily before the first prompt
session/prompt, using the ACP/native session id
session/update notifications -> normalized SessionEvent[]
agent_message_chunk / agent_thought_chunk -> turn-scoped streaming events
```

Actual ACP streaming frames observed from the backend look like:

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "acp-session-id",
    "update": {
      "sessionUpdate": "agent_message_chunk",
      "content": { "type": "text", "text": "hello" }
    }
  }
}
```

`normalizeTunnelFrame` extracts `params.sessionId`, `params.update.sessionUpdate`, and `params.update.content.text`. `AgentTunnelRuntime` assigns a turn-scoped stream id when `sendUserMessage` starts. `merge-session-events.ts` appends chunks with the same stream id so the UI renders one growing message instead of one card per token.
Unknown or control-only `session/update` values, such as generic `update` frames and unsupported `*_update` frames, are ignored by `normalizeTunnelFrame` so raw ACP protocol payloads do not render in the user-facing timeline.

Codex-style `usage_update` notifications carry current context occupancy as
`used` and `size`; normalize them to hidden `context_usage` events. The
terminal prompt response may carry per-turn token details in `result.usage`;
normalize those separately to `token_usage`. Turn grouping retains the latest
context snapshot and final token usage and shows a dashboard icon beside the
existing Done/copy/feedback controls. Its hover/focus tooltip contains context,
compaction, cache, and exact token-count details. A tool update with
`_meta.contextCompaction=true` marks compaction;
the latest context snapshot before it and the first snapshot after it provide
best-effort before/after values. Missing usage or compaction-adjacent snapshots
must not prevent the turn footer from rendering.

PAX invocation display messages use `message_type = "pax:invocation"`.
Intermediate invocation cards use `message_type = "pax:invocation_pending"`;
they render immediately and are replaced when the final `pax:invocation`
lists the pending message id in `raw_json.replaces_message_ids`.
History normalization first projects the message list through the invocation
display contract: render each invocation at `parent_message_id`, hide
`raw_json.replaces_message_ids`, and hide the parent when that list is absent.
Live `session/update` frames with `message_type = "pax:invocation"` or
`message_type = "pax:invocation_pending"` normalize to the same invocation
timeline event, and `merge-session-events.ts` applies the same replacement
rule if the real or pending event has already rendered.

Agent artifact cards use `message_type = "pax:artifact"`. History is the
reliable source: the frontend extracts `publication_id` from
`parts[*].payload_json.publication_id` or `artifact-publication://...` URIs,
renders one timeline card per publication id, polls
`GET /artifact-publications/{publication_id}`, and only calls
`/content/main` for preview/download handling. Available publications and
legacy session artifacts both mount the shared ArtifactViewerShell; the shell
owns Preview / Download / Open page / Open file / fullscreen and delegates only
its content region to the builtin document renderer registry. Embedded viewers
stay compact for quick inspection. Their Open page action routes to the
AuthGate-protected full-width preview at
`/artifacts/publications/[publicationId]?ref=...` or
`/artifacts/files/[artifactId]?ref=...`; those pages reuse the same renderer,
auto-load a short-lived URL, and do not expose public artifact links.

Embedded artifact viewers initially show only a compact file row. Collapse hides
the mounted content and preserves scroll/zoom; Close invalidates pending work,
revokes its object URL, and leaves a Preview action on the file row. A shared
Zustand `artifact-preview-store` holds only the active viewer instance per
`[user_id, session_id]` scope, so timeline and side-panel viewers expand one at
a time. Content and URLs remain local to the viewer. Fullscreen uses a Radix
dialog; Escape exits fullscreen, while Escape inside an inline viewer closes
that preview. Standalone pages keep their existing automatic loading and Back
navigation. Image previews support fit, original-size zoom, dimensions, and
retry on decode failure. Keep the existing MIME/filename fallback for generic
download metadata, blob preview limits, and sandboxed HTML isolation.

Contiguous thought/progress and tool calls use the same collapsed activity row
from the first event. An explicit streaming thought displays `Thinking…`;
recognized running tools use concise actions such as `Reading files…` or
`Running tests…`, and unknown tools use `Using tools…`. Multiple running tools
show `Using tools · N running`; queued or mixed activity is labeled accurately.
With no active tool or latest live thought, use `Working…` without inferring
thinking or retries. Raw tool names and payloads stay inside expanded details.
Thinking labels have a 20px whale-girl avatar only when the current session
model configuration explicitly identifies DeepSeek. Check the selected model
ID/name, with modern options taking precedence over the selected legacy model.
Unknown models hide it; ignore permission mode, unselected model candidates,
and stored session model metadata. Propagate the flag through the timeline and
its memo comparison so confirmed model changes update existing rows.
The avatar always stays upright. Only the current live thought shows a separate
24px loading ring around the 20px image; the ring rotates once per second.
Share `isLiveThoughtActivity` with the label; tools, approvals, stale thoughts,
and completed work remove the ring. Neither the image nor its wrapper rotates.
Honor reduced motion. Serve the transparent asset through Next Image at its
display size; see [asset provenance and prompt](whale-chan-thinking-asset.md).
Finished thoughts show `Thought for 1s` (`已深度思考1s` in Chinese), with up to
one decimal place from observed timestamps. A following tool or approval ends
the thought before execution or approval wait. Only pure thought groups may
use their completion boundary; mixed-group final thoughts, legacy aggregates,
and unavailable boundaries omit duration. Pure thought groups use the same
finished label and, for DeepSeek, a static avatar; mixed work groups retain their
work label. Other models keep the normal activity/disclosure icons and all
thought labels and durations.
Native tool summaries select the Tool evidence panel only when opening. Read
`details.open` before the default toggle: collapsing a tool, including an
auto-opened approval, must not reopen a closed evidence panel. Preserve native
mouse, touch, and Enter/Space disclosure behavior.
During streaming, retain the lightweight pending indicator after commentary
unless the last item is an active activity row with its own feedback. Do not
gate it on whether the turn has ever produced output. Idle, terminal, unknown,
and waiting-approval states hide the indicator; it does not infer tool progress
or alter runtime status. The CSS animation respects reduced-motion preferences.

A completed block shows a leading disclosure arrow and `Worked for 18s` (or
`Worked for 1m 18s`), without an operation count or a separate duration badge.
Use `Worked` when the actual closing boundary has no valid timestamp.
This is activity-block timing, not
session runtime status. A single tool uses the same collapsed row. Expanding
a block reveals individual thought/tool rows without an intermediate Tool calls
group. Tool errors stay in the expanded evidence; never turn them into a terminal
session error, an automatic frontend retry, or a user-facing Retry action. Only
a real subsequent invocation can establish that the agent is retrying.
Pending tool permissions stay actionable outside the disclosure, and are omitted
from its inner rows while pending to avoid duplicate decision controls. Existing
approval scopes, pending locks, decisions, history detail loading, patches, and
Tool evidence remain intact. Normal messages and standalone actionable events
close the block; the closing timestamp is view-projection metadata only.
Remember completed turn IDs during workstream projection. Late progress/tool
results append to that turn's last completed activity block without changing
the active-turn fallback or closing a newer live block. If the original block
is absent, retain the result in a completed `Worked` block without inventing a
duration. For legacy events without turn IDs, the next user prompt starts a
fresh activity block.
The timeline uses an 8px row gap; agent and user copy uses
14px type with a 20px line height, while Markdown H1/H2/H3 use 18px/16px/15px
type and blockquotes use 13px type. Session and Home composer input uses the
same 14px/20px typography as body copy on desktop. Below 640px, composer input, agent/user messages, and form controls use
16px type; message and composer line height is 24px. Larger layouts retain
their component sizes even with a touchscreen. Never disable user pinch zoom.
Command suggestions scroll vertically only and wrap long names, descriptions,
and hints within the composer width. Markdown blocks keep 6px paragraph
spacing. Agent-message and work-group items add no extra vertical padding, so
adjacent text-to-work spacing stays at that 8px gap.

The shared `MarkdownMessage` enables `remark-cjk-friendly/parseOnly` after
`remark-gfm`, so strong emphasis next to CJK text and punctuation (for example,
`这是**（加粗）**文本`) renders consistently in streaming and final messages.
Code blocks, code spans, and escaped asterisks remain literal; use the parser
extension rather than rewriting message text or inserting spacing characters.
History and live-stream regression tests cover settings changes and subagent
completion notices: joining `**说明：**` with following CJK text must preserve
strong emphasis that previously rendered at the end of a separate block.

ACP permission prompts are JSON-RPC requests, not `session/update` notifications:

```txt
method: session/request_permission
params.sessionId
params.toolCall
params.options[] with optionId, name, kind
```

The manager-side conversation stream emits `approval_required` followed by
`interrupted` with `reason=permission_required`. The workstream renders this as
a permission card. Clicking a decision first calls:

```txt
POST /api/v1/user/{user_id}/approvals/{approval_id}/decision
```

The fixed `decision_option` values are:

```txt
deny
allow_once
allow_for_this_agent
allow_for_this_node
allow_always_on_all_agents
```

Do not pass `resume_reason`, and do not resume by `native_id`; `native_id` is
the lower-level ACP permission request id and is manager-internal. If
`approval.options` from the conversation event contains older names such as
`allow_for_this_session` or `allow_always_on_this_node`, the workbench should
still submit only the decision API allowlist above.

After the decision succeeds, the workbench resumes the current conversation
stream with:

```json
{
  "session_id": "sess_*",
  "resume": { "approval_id": "appr_*" }
}
```

PAX Manager converts the decided approval back into the ACP JSON-RPC response
for the original permission request.

Manager persists manual permission requests before broadcasting them, even
without an initiating conversation stream. Observer/history frames must carry
the durable approval ID. Serialize decision submissions, but once the decision
is saved, a still-pending resumed conversation must not disable a different
permission request's buttons.
While a turn waits, the workbench recovers its Manager-issued approval from
history and keeps it actionable across partial transcript snapshots. The first
read covers the waiting turn. Later metadata refreshes follow the history tail
for additional requests and explicit decisions.

Only Deny and Allow once are currently exposed in timeline and Home approval
actions. Keep the other decision values compatible with existing history, but
do not offer persistent grants in these controls.

Reconcile permission decisions independently of timeline ownership and tool
card nesting. Durable decisions must survive live turn replacement; match ACP
request IDs within their session and turn so reused IDs cannot settle another
request. Locally saved manual decisions override inferred auto-approval labels.

Do not confuse the two session ids:

```txt
PAX Manager session id
  Created by POST /conversation on the first prompt and used in URLs, REST message history, and product context.

ACP/native session id
  Created by session/new by PAX Manager and kept private behind the conversation endpoint.
```

Known gaps include broader ACP event coverage beyond observed text chunks.

## UI Composition Rules

Current screen layers:

```txt
src/app/*
  route entrypoints

src/components/shell/*
  app chrome

src/components/home/*
  Home sessions/inbox workbench, embedded session workbench, and context composer

src/components/resources/*
  reusable resource pages for sidebar tabs

src/components/sessions/*
  session workbench

src/components/artifacts/*
  Shared permission-safe document viewer for both timeline publications and
  legacy session artifacts. Source adapters normalize both resources into one
  ArtifactDocument; the builtin renderer registry resolves image, PDF, HTML,
  Markdown, text, JSON, JSONL, CSV, or download fallback. Text renderers enforce
  preview byte/line/record/table budgets, and HTML stays inside a sandboxed
  iframe with `allow-scripts` only (never `allow-same-origin`). The Manager
  `download` hint describes direct URL handling; recognized types still use
  local renderers. Fetch URL previews within the blob budget and render blob
  URLs; normalize HTML blobs to `text/html`. Keep signed URL acquisition in the source-specific API adapter.
  Timeline cards and the Session Artifacts panel provide a compact viewer plus
  an Open page link; the dedicated full-width route reuses this shell with
  auto-load rather than defining a second rendering stack.

src/components/collaboration/*
  Collaboration workspace pages. Teams (/collaboration/teams) and Friends
  (/collaboration/friends) are separate canonical routes; the teams page is
  split into teams-page-client,
  team-list-panel, team-detail, and per-tab section files. Mutation cache
  invalidation goes through src/features/api/invalidation.ts.

src/components/ui/*
  local UI primitives such as Button, Badge, SearchBox, Tooltip, TruncatedText,
  PaxLogo, EmptyState, InlineError, ErrorNotice, SuccessNotice, SectionTitle,
  ConfirmDialog, DiscreteSlider

src/features/*
  API, auth, runtime, stateful business boundaries
```

Components should not know Cloudflare internals. Components may show errors, but auth/proxy behavior belongs in `features/api` or `app/api/pax`.

Use `src/components/ui/button.tsx` for command buttons, `badge.tsx` for compact actionable status labels, `search-box.tsx` for search inputs, `dropdown-menu.tsx` for click-to-open menus (e.g. the topbar user/sign-out menu), and `text.tsx` for long IDs/names. Agent ids, node ids, session ids, API key prefixes, endpoint paths, and file paths should be truncated with tooltip access to the full value. Prefer `compactId` from `src/lib/format.ts` when an id should be recognizable but not visually dominant. Button uses Radix Slottable for `asChild`; link buttons must keep one slottable anchor while icons remain valid siblings.

`Button asChild` may render an icon beside its delegated child because the
primitive marks that child with Radix `Slottable`. Callers must still provide
one React element, such as an anchor, as the delegated child.

`DiscreteSlider` owns neutral fixed stops and one thumb, with separate preview
and commit callbacks; its non-persisted `discrete-slider-store` owns only the
active gesture and preview. Callers supply labels and accessible value text; the
administrator configuration wrapper supplies feature-stage meanings. Preserve
keyboard operation, visible focus, pointer cancellation, and readable labels
at phone widths. It must not imply completed steps or use a progress fill.

The UI direction is Codex-like dark workbench, not a generic dashboard. Prefer split panes, compact rows, timelines, and evidence panels over large hero sections, KPI-card grids, and floating card sections. Cards are reserved for selectable entities, modals, and isolated tools. Ordinary metadata should be muted text or monospace text; use `Badge` for states that need scanning or action, such as connected, running, failed, approval required, revoked, or offline.

The signature accent (`--color-accent` #b8b8b8, with `--color-accent-bright` #d2d2d2 for small text/icons) is reserved for small interactive signals: selected-state tinted backgrounds (bg-accent/10, hover bg-accent/15; bg-accent/15 with accent-bright text for segmented tabs), left indicator bars, focus rings and glows, and hover emphasis. Do not use accent fills or gradients as large-area brand decoration. The body uses a solid neutral matte charcoal canvas (#262626), with soft off-white text and neutral gray selection highlights; avoid glossy gradients. Entrance micro-animations use the `motion` package (`motion/react`); keep them short (~200ms) and subtle.

Sidebar collapsed state is client-only UI state and belongs in `useConsoleStore().sidebarCollapsed`.

Sidebar layout rules:

```txt
ConsoleLayout uses flex, not CSS grid columns.
The console shell is fixed to the dynamic viewport and owns page-level
overflow. Shell children must fill the available flex height instead of using
100vh or min-h-screen; scrolling belongs to the relevant inner pane.
Sidebar controls its own width with inline width 248/76px and overflow-hidden.
Mobile widths hide the Sidebar, keep a compact Topbar, and expose a fixed
Home / Collaboration / Settings bottom navigation.
Sidebar uses a quiet surface and compact nav rows without a persistent current-node block.
Do not reintroduce dynamic Tailwind class strings like grid-cols-[76px_1fr] for shell width.
Collapsed tabs show icons only; labels must remain available via Tooltip.
```

## Current Sidebar Routes

The ordinary workspace sidebar keeps Home and Collaboration at the top and a
Settings entry at the bottom. Collaboration retains its secondary disclosure.
Entering Settings replaces the ordinary sidebar with the grouped settings
catalog on desktop; it does not add another navigation rail. Mobile retains the
original Settings and Advanced settings directories with per-page back links.
The viewport subscription uses the shell's 1024px `lg` breakpoint; mobile landing
pages do not mount desktop notification controls.

```txt
Home             /
Collaboration    /collaboration/teams
                 children: Teams, Friends, Envelopes, Knowledge
Settings         bottom-pinned entry; /settings opens the settings overview
                 dedicated grouped navigation replaces the workspace sidebar
```

These deep links should remain directly reachable:

```txt
/                              Home
/sessions/new                  New session
/sessions/[sessionId]          Session workbench
/artifacts/publications/[id]       Full-width publication preview; ?ref=main
/artifacts/files/[id]              Full-width session artifact preview; ?ref=main
/inquiries                     Home action deep-link
/conversations/[conversationId] Conversation deep-link
/collaboration/teams           Teams
/collaboration/friends         Friends
/collaboration/envelopes       Envelopes
/collaboration/knowledge       Knowledge
/admin/config                  Runtime configuration (administrators)
/settings                      Settings overview, the same directory on every size
/settings/devices              My devices: each device with its agents
/settings/devices/add          Quick connect / Browser sign-in
/settings/devices/agents/add   Agent setup; optional nodeId selects a computer
/settings/projects             Project hierarchy and launch Targets
/settings/service-status       PAX health, devices and agents independently
/settings/advanced             Desktop Allowed actions; mobile Advanced directory
/settings/advanced/permissions Active approval grants
/settings/advanced/encryption  Browser keys and encrypted-device pairing
/settings/advanced/api-keys    API key management
/settings/advanced/node-registration Manual registration tokens
/nodes/[nodeId]                Node detail
/agents/[agentId]?nodeId=...   Agent detail
```

When adding a Settings section, add a real `src/app/**/page.tsx` route and its
label, description, and active-route mapping in `settings/settings-catalog.ts`.
Other workspace navigation remains in `shell/sidebar.tsx`. Settings is for
configuration and observability; inquiries and conversations remain Home deep
links. My devices shows devices and their agents on one page. Home owns
the user-facing Sessions tab; do not add Sessions as a separate sidebar item.

PAX Manager exposes Home sessions through
`GET /api/v1/user/{user_id}/sessions?page_size=20&page_num=...`, with optional
comma-separated `node_id` and `agent_id` filters plus `include_archived=true`.
Archived sessions are excluded by default. Home uses this flat paginated list
instead of scanning every node/agent session collection. The initial page loads
20 sessions and the left rail fetches the next page as the user scrolls.
Session ordering uses `last_user_message_at`, the latest accepted user prompt.
Assistant streaming, thoughts, and tool activity must not reorder rows; legacy
records fall back to `last_message_at`, then `updated_at`.
The unified Home rail exposes one filter control containing multi-select Agent
and Node option lists plus Include archived. Selected rows use a subtle
background and trailing checkmark instead of leading checkboxes. Long option
labels stay within the filter panel and truncate visually while preserving
their full tooltip.
All sessions appear once in the Home recent list, grouped Today / Yesterday /
Previous 7 days / Earlier. Project filter is secondary and does not alter the
creation Project. Archive/restore remains on each row. Session navigation stays
at `/?session_id=...`; legacy `sessionId` links remain normalized. New-session
links preserve modified-click navigation to `/sessions/new`. Retired local tab
IDs are not durable sessions and removing their presentation never deletes or
stops a session. The rail scrolls independently beneath fixed controls.

Existing workspace paths are shown once in the header, selectable, with no copy
button or editing control. Message copying remains available. Composer has one
Session settings trigger summarizing model and permissions. Its panel renders
all dynamic ACP configuration options as compact selects or boolean switches,
plus permissions (including confirmation and loading/error states). Creation
also places the encryption toggle here; models become available after the
agent reports configuration. E2EE does not expose Manager configuration APIs.
The + menu contains upload and existing-session secure secret delivery. Queue
and Stop remain accessible; Steer retains its mobile overflow behavior.
Home / Collaboration / Settings navigation and admin gating remain intact.
SessionDraftInput keeps its per-keystroke subscription isolation.

Android preview packages use a Bubblewrap-generated Trusted Web Activity with
package id `net.paxtech.console`. Keep `public/manifest.webmanifest` linked from
the root layout, and keep the signing certificate fingerprint in
`public/.well-known/assetlinks.json` aligned with the APK keystore. Without the
Digital Asset Links file on the existing `https://paxworkspace.net` deployment,
Android falls back to a Custom Tab with browser chrome rather than the verified
full-screen TWA. This does not require a second console deployment. Cloudflare
Access must allow anonymous reads of `/.well-known/assetlinks.json` so Android
can verify the origin.

Currently implemented API-backed actions:

```txt
Home New session composer
  Opens canonical /sessions/new without creating a server session

Home session rail
  Refetches on window focus and every 15 seconds while mounted. Session
  assignment and runtime completion also invalidate the user-scoped session
  list so status, preview, timestamps, and ordering do not remain stale. Its
  TanStack Query namespace is `session-list`; do not use the `sessions` prefix,
  which belongs to session-scoped metadata, history, artifacts, and observer
  cursor dependencies.

Session workbench composer
  POST /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/conversation
  with fetch streaming; type=acp frames still go through normalizeTunnelFrame

Node and agent details
  GET /api/v1/user/{user_id}/nodes/{node_id}
  GET /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}

Node daemon control
  GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/status
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/restart
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/upgrade
  GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/harnesses
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/harnesses/discover
  GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections
  PATCH  /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}/stop
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}/restart
  DELETE /api/v1/user/{user_id}/nodes/{node_id}/daemon/agent-connections/{connection_id}
  GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/commands/{command_id}
  GET    /api/v1/user/{user_id}/nodes/{node_id}/daemon/secret-channel/open
  POST   /api/v1/user/{user_id}/nodes/{node_id}/daemon/secret-channel/push

Secret channel push (`src/features/secret-push`, `NodeSecretChannelPush`) is
a one-shot, single-use envelope for handing paxd a credential without
pax-manager ever holding a decryption key. It is not part of the E2EE
pairing stack (`src/features/e2ee`): no session, no device registry, no key
epoch. Do not merge the two — `secret-push` seals exactly once per send
against a fresh public key paxd hands out per `secret-channel/open` call,
matching `paxd/internal/secretchannel/crypto.go` byte-for-byte (ECDH P-256 +
HKDF-SHA256 zero-salt + AES-256-GCM); changing the AAD/HKDF label encoding
on either side without the other breaks decryption silently.

Each click opens and pushes once. Never automatically reopen/resend on expired:
paxd may also return it for an unknown channel after losing in-memory state.
Ask the user to check the node before manually retrying. Clear the input when
sending starts and use a direct async handler, not a TanStack mutation that
could retain plaintext through variables or a captured closure.

Monitor route
  GET /api/v1/health

API Keys route
  GET    /api/v1/user/{user_id}/api-keys
  POST   /api/v1/user/{user_id}/api-keys
  DELETE /api/v1/user/{user_id}/api-keys/{key_id}

Node registration route
  POST /api/v1/user/{user_id}/node-registration-tokens

Approvals route
  GET  /api/v1/user/{user_id}/approvals
  POST /api/v1/user/{user_id}/approvals/{approval_id}/decision
  GET  /api/v1/user/{user_id}/approval-grants
  POST /api/v1/user/{user_id}/approval-grants/{grant_id}/revoke

Inquiries route
  GET  /api/v1/user/{user_id}/agent-owner-info?agent_id=...
  GET  /api/v1/user/{user_id}/representative-agents?runtime_agent_id=...
  POST /api/v1/user/{user_id}/representative-agents
  POST /api/v1/user/{user_id}/nodes/{node_id}/agents/{agent_id}/inquiries
  GET  /api/v1/user/{user_id}/conversations/{conversation_id}/messages
```

Do not regress these routes into placeholders.

Settings / Devices / Nodes rows (`NodeListRow`) show presence, platform, the
paxd version and the `metadata.paxl` observation; offline rows add the age of
the last heartbeat. Maintenance lives in the row's actions menu: paxd upgrade,
paxd restart, paxl upgrade and delete. When the paxd upgrade dialog opens, it
resolves the newest stable artifact for the node's reported OS and architecture
through `GET /api/v1/public/paxd/download`, shows that exact version, and
disables redundant upgrades when the node already runs it.

All three maintenance dialogs share `DaemonCommandDialog`: confirm, submit,
then stay open and poll `GET .../daemon/commands/{command_id}` until the command
settles. paxl steps follow paxd's `downloading`, `activating`, `verifying`
phases; paxd restart and upgrade steps follow Manager's heartbeat-based
`maintenance_confirmation`, because paxd keeps those records at `received`.
Unreachable paxd (Manager returns `stale: true`, or older Managers return 503)
is shown as reconnecting, not as a failure. Closing the dialog never cancels
the command. Retry after a failure issues a new command id; reusing an id would
only return paxd's stored failure.

Manager records these commands and returns the newest one per type as
`latest_daemon_commands` on every node. The row shows a running command, or the
newest failure not already superseded by the installed version, and opens its
dialog from that note. `useNodes` polls every 3 s while any node reports a
running command. State folding lives in `src/features/devices/daemon-commands.ts`
and mirrors Manager's `NodeDaemonCommandState`; the Manager `state` field wins
when present. The browser keeps no command ids of its own.

## Documentation Maintenance Requirement

When an agent changes any of these, it must update both docs:

```txt
docs/architecture.zh.md
docs/agent-operating-guide.md
```

Changes that require documentation updates:

- API base URL behavior
- Cloudflare Access behavior
- local tunnel or dev hostname behavior
- REST proxy behavior
- WebSocket or ACP protocol behavior
- shell layout, sidebar collapse, or UI primitive behavior
- directory structure
- state ownership boundaries
- package/stack decisions
- local setup commands

If no doc update is needed, mention that explicitly in the final response.

## Verification

Prefer at least:

```bash
pnpm typecheck
```

For UI or integration changes, also run the relevant browser check against:

```txt
https://paxworkspace.net
```

Use the Browser plugin for visible app verification when available.

`.github/workflows/console-checks.yml` runs typecheck, all Console source lint,
the configuration browser-smoke script lint, all `src` Vitest tests (four workers),
the public-pages Worker tests, and a production build. It enforces at least 80%
per-file lines, statements, functions, and branches for the flags hooks/route
guard and runtime-config transport/query hooks. Match its commands for local
verification. The lint target is `src scripts/config-admin-smoke.mjs` because
the existing `scripts/vnc-page-browser-check.cjs` has unrelated
`no-require-imports` errors. Vitest is scoped to `src` because the Worker's
`.mjs` tests use `node:test` and must run separately with
`node --test workers/public-pages/index.test.mjs`; all Console source remains
covered by the workflow.

## Session command completion

For Manager-transport sessions, the existing session `/configuration` response
also includes an optional `commands` snapshot with `available_commands` and
`observed_at`. Manager persists newly received `available_commands_update`
notifications in session metadata. No legacy journal/history backfill is
performed. An absent snapshot means no advertisement has been observed; an
empty list clears previous suggestions. ACP command objects retain `input`,
`_meta`, and other extension fields.

`SessionWorkbench` passes this server data from the existing TanStack Query
configuration hook to `SessionComposer`. The existing 10-second configuration
poll refreshes command suggestions, including during a running turn. Browser
refreshes read the durable snapshot without querying the agent or loading old
conversation pages. Configuration force-refresh does not request commands.

`session-command-input.tsx` offers completion only for a leading slash token.
Arrow keys navigate, Enter/Tab or a click inserts the command, and Escape
closes the list. Selection never submits or executes `_meta.commandAction`;
sending still uses the existing prompt/queue path. Parameter hints come from
the advertised `input.hint`. Unknown commands remain sendable as plain text.
E2EE sessions do not use Manager command snapshots.

The main prompt and queued-message editor share this completion component.
Existing sessions on Home and the standalone Session page both mount the same
workbench. Home's new-session draft also uses the shared input, but has no
session catalog until initialization; do not borrow another session's commands.
Inquiry/envelope forms and the E2EE diagnostic lab are separate surfaces.

After an automatic cold resume, paxd sends a `_pax/session_resumed`
notification with the native session ID and complete agent resume result.
Manager maps the ID and persists model/config options from that result; the
configuration query then refreshes the selectors. The notification is internal
state and must not render a chat message or complete a turn. Explicit resume
requests retain the original response result. Commands still arrive through
independent `available_commands_update` notifications.

## Android emulator control

Node detail exposes an explicitly opened Android panel. The session resource
panel also opens a separate, nonmodal phone window. `src/features/mobile-control`
uses the existing same-origin proxy and owner-checked Manager endpoint
`POST /api/v1/user/{user_id}/nodes/{node_id}/daemon/mobile`. Its fixed operation
names map to `mobile.control` node queries. Local service addresses, credentials,
SDK paths, installation and gRPC stay on the node; no browser-supplied target,
path, token or raw WebRTC SDP is supported.

Phone preparation belongs to the current Agent. The session surface's explicit
preparation action adds editable instructions to the current chat composer,
linking the
[runtime preparation playbook](https://github.com/CCGV2/agent-mobile-runtime/blob/main/docs/agent-preparation.md).
The user reviews, edits and sends the draft through the existing normal/E2EE
conversation flow. Neither opening the panel nor clicking preparation sends a
message or invokes the Agent. Preserve existing composer text and attachments.
After the user sends the request, the Agent reads the instructions, checks or
installs authorized dependencies, starts the assigned phone and reports progress
in chat. Adding the draft or accepting the eventual message does not mean
Android is ready.

Console has no SDK installer or create/start/stop/destroy phone controls. It
does not wait for boot or extend the shared API deadline for preparation. Node
detail has no current Agent context, so it directs the user to a session and
the playbook. Device choice stays explicit and never follows another phone.
The displayed state and real frames come from the node bridge, not from adding
a draft or sending a preparation message.

Take control is required for frame-bound tap/swipe/text/navigation; each input
consumes a fresh screenshot reference and is never retried. Blur/hide pauses
reads, clears preview and local input ownership, and cancels file loading and
operations still queued for dispatch. An operation already sent may have
completed; never retry it automatically. Focus does not retake control. The
runtime's human hold persists until explicit Release control, including after
closing the window; the UI does not silently resume the agent.

TanStack Query owns device/template and recording metadata only. Screenshots,
typed text and assembled recordings stay in transient component memory, never
query/mutation caches, chat, URLs, local storage or ACP history. File reads use
bounded 256 KiB chunks tied to the selected device and recording; changed IDs,
offsets, size, MIME or EOF fail. Only completed audio can be loaded for playback;
MKV screen recordings are downloaded. Object URLs are revoked on replacement or
close. The remote preview uses screenshots and has no live audio. The runtime's
separately configured local WebRTC remains same-host only and is not proxied.

`scripts/test-mobile-preview.mjs` is opt-in browser acceptance for the actual
Node detail page. It requires `PAX_MOBILE_HARNESS_SOCKET` (the private paxd test
harness), `PAX_MOBILE_SESSION_ID` (an explicitly selected, running SDK test phone),
and a local Console origin (`PAX_MOBILE_CONSOLE_ORIGIN`, default port 3344).
It intercepts Manager identity/node metadata only inside the isolated test browser;
mobile operations pass through the real node Client and runtime. It verifies
PNG decoding, takeover, one Back input and release, then saves a screenshot.
It does not prove a deployed Manager connection or change production auth.
Set `PAX_MOBILE_SCREENSHOT_ONLY=1` for final read-only capture: it checks real
state and PNG pixels without takeover, input or release.
`PAX_MOBILE_TEST_RECORDING=1` is a separate opt-in write acceptance for the
dedicated SDK tone phone. It skips input/takeover, records five seconds of
internal audio through the real panel, waits for completion, downloads through
the bounded chunk API, and uses ffprobe/ffmpeg to verify non-silent decoded PCM.
The private completed test recording is retained; an unfinished recording is
stopped once during cleanup. Do not run this while another acceptance owns media.

## Node browser control

Node detail includes an explicitly opened Browser panel. Its API adapter lives
in `src/features/browser-control` and uses same-origin `/api/pax` POST requests
to `/api/v1/user/{user_id}/nodes/{node_id}/daemon/browser`. Manager checks node
ownership and forwards transient node-control queries; no extension/admin/VNC
credential belongs in frontend state. This inherits the node tunnel's current
single-Manager-instance routing constraint.

TanStack Query owns permission state; secret plaintext stays solely in the
existing secret sender until encryption. One-use references bind native worker,
origin and password target. The registered file expires after sixty seconds.
Do not put the plaintext, screenshots or RFB chunks in query/mutation caches,
chat drafts, local storage or ACP history. Operator image state is ephemeral.

Native viewing uses automatically refreshed JPEG plus one-use screenshot references
for input. Takeover pauses agent tools until release or leaving the viewer. Password
filling imposes a separate persistent observation hold. The operator explicitly
confirms that the page is safe before releasing that hold. Closing a panel releases its temporary takeover but never releases the
separate sensitive observation hold.

Docker viewing uses pinned noVNC with `VNCChannel`, a bounded, sequential raw
channel over transient node queries. It closes on an ambiguous exchange rather
than replaying bytes. It is a shared Docker display, and adds round trips versus
direct noVNC WebSocket. No clipboard bridge or credential input is exposed by
the wrapper UI. Native password grants do not apply to the unrestricted Docker
MCP broker. Keep deployment/limitations aligned with agent-browser-runtime's
`docs/pax-browser-mvp.md`.

The Docker desktop viewer uses a 16:9 container matching the node desktop,
including on mobile. Its helper text distinguishes Docker from personal Chrome
and explains that an empty Docker desktop can be black. No browser is launched
just by connecting the viewer.

Native Chrome Watch browser is a read-only preview available without takeover.
Selecting a worker starts sequential refreshes with a two-second delay between
requests. Hidden pages suspend capture; closing the panel stops polling.
Preview failures retry after five seconds and preserve the last valid frame,
with the last-capture time shown beside the viewer. Known busy, capture-timeout,
page-change and disconnected-worker states use neutral waiting text; unknown
failures and failed operator inputs retain errors. Browser inventory
refreshes automatically. Captures are serialized; input is never replayed.
Runtime heartbeats continue while capture waits for an agent operation, and
expired queued operations are discarded before execution. Worker heartbeats
include optional `pageOpen`; a connected worker can have no open window. The
viewer suspends captures while this worker has a pending site approval or
`pageOpen` is false, hides the previous frame, and shows neutral approval/closed
status. State polling continues so capture resumes when authorization completes
or a new page opens. Preview reads only inspect existing tabs and never create
a browser window. Deploy the native runtime and Console together for closed-window
status; older workers without `pageOpen` retain the existing polling behavior.
A single connected worker is selected automatically; multiple workers require
selection unless a current operator already identifies the worker. It retains page approval checks and the global pause switch;
it neither changes operator ownership nor releases sensitive observation holds.
Preview pixels remain transient. Clicking or typing still requires explicit
takeover and a fresh interaction frame captured during takeover.

Session browser preview

The session header exposes Watch browser in both collapsed mobile and desktop
layouts. It opens a nonmodal floating viewer, leaving the composer usable.
The viewer supports dragging, resizing, expansion and close; closing unmounts
the viewer and stops capture polling. It uses the session's node, not a claimed
PAX-session-to-worker mapping. Select a worker when the node has multiple.

The operator-only tabs query returns stable per-worker tab IDs and hides titles
for unapproved tabs. A selected preview tab does not switch the agent's active
tab; the default follows the agent. Inputs still require takeover and a fresh
frame for that exact page. Both the Console and runtime must be updated.

Transient pointer metadata marks the center of a recent agent interaction
target. It is not the system cursor or a recording of mouse movement. It expires
after eight seconds, is omitted on another page, and contains no input text.
The frontend draws it above the screenshot without modifying the remote page.

Browser site approval requests also appear below the Session header while the
floating preview is closed. The tray and viewer share the node browser-state
query (five-second foreground polling); closing the viewer stops image capture,
not approval discovery. Requests explicitly show their originating browser and
are node-scoped until a PAX-session-to-worker mapping exists. Allow grants only
the requesting browser session; deny remains available while globally paused.
Decision buttons immediately show Allowing / Denying and a sending status.
Acknowledged decisions disappear immediately; shared-state refresh runs in the
background and does not keep the next approval disabled. While an agent action
(including site approval) is active, the native runtime returns a transient busy
result for preview reads instead of blocking the node control tunnel behind it.

The Session floating browser window defaults to preview for both Native Chrome
and Docker. Both use BrowserPreviewImage with ephemeral complete JPEG frames.
Docker requests `view` with `{source:"docker",action:{type:"screenshot"}}`;
paxd captures one input-free full frame locally and closes the sampling TCP
connection. No frontend noVNC connection exists in preview. It refreshes two
seconds after successful capture, five after failure, and stops while hidden.
Take control mounts noVNC; Release control, window blur, hidden visibility,
pagehide, switching source, or closing the viewer ends temporary control.
Refocusing never reconnects noVNC automatically. Native takeover acquired by
this panel is also released on leave; sensitive/password observation holds
are not released. Docker input still uses the existing transient VNC exchange
transport, not the proposed independent WebSocket tunnel. Docker takeover does
not add a broker-level agent pause; native takeover retains its existing gate.
Deploy paxd before Console; Manager and Docker runtime need no change for this
preview route. Actual browser windows remain running throughout mode changes.

Session viewer baseline: keep the existing location, Native/Docker switch and
operator controls. Hide worker and preview-tab selectors in the Session only.
Follow the newest connected native tool.started/tool.finished audit entry;
ignore viewer requests and heartbeat ordering. Takeover pins the operator;
retain the last followed worker when the bounded audit rotates out. If no
worker can be identified, wait for activity instead of guessing. Native
captures follow the worker's active page. Node management keeps manual choices.
Docker remains in the Session. Its runtime has one Openbox workspace and
maximizes Chromium windows; each MCP operation brings its current page to the
front before and after the operation. Multiple agents share the desktop and
follow the latest operation; this is not a PAX-session ownership guarantee.
The original window-follow behavior needs no session-key setup; the newer Docker
preview mode requires the paxd screenshot implementation described above.
Further frontend information-architecture changes are deferred for discussion.

## Compact history and lazy tool details

Manager history reads request `view=summary` with 100 messages per page and seq
cursors. Tool rows carry `tool` metadata and `has_detail`, not full ACP frames or
parts. `normalize-history-message.ts` normalizes these directly and preserves
all message references when terminal output shares a tool ID. Ordinary text,
thoughts, user attachments, permission decisions, and artifact/invocation display
records stay inline. The legacy before_id helper explicitly requests full view.
E2EE history and live ACP handling keep their existing contracts.

Opening an individual tool or selecting its evidence panel mounts
`tool-message-details.tsx`. Resource hooks fetch
`GET /sessions/{session_id}/messages/{message_id}?section=input|output` through
the same-origin proxy. TanStack Query owns cached pages, keyed by user, session,
message, section, history update timestamp, and completion state. While running,
only an open single-page detail refreshes every two seconds; multi-page reads
stay pinned. Completion starts a fresh cache entry. Merely expanding Working or
the tool group fetches nothing. Load more is explicit. Each continuation sends
the server revision; 409 requires Reload details from offset zero. Offsets count
Unicode code points. JSON fragments are decoded only when complete. The evidence
panel resolves its selection against the current timeline so completion/history
updates select the new cache revision. Detail sections display text/JSON; live
rich patch rendering is unchanged, while compact history does not fetch patches
for turn-footer aggregation.

Deploy Manager before Console. Summary mode avoids the old history GET repair
scan; publication reconciliation still happens on write paths. Full history stays
available for older clients. These changes do not split ordinary reply/thought
part 0, cap total inline text bytes, or change paxd persistence.

## Artifact publication turn placement

New Manager artifact cards include `raw_json.source_session_seq`, referencing
their originating tool message. Use that positive source sequence as the card's
display position when it precedes the card's own sequence. Stored sequences and
pagination cursors remain unchanged. Cards without a valid source position keep
ordinary ordering. Deploy Manager before Console. No historical-data repair is
added; old records may retain their previous placement.

Page flattening and history synchronization share `historyDisplaySequence`.
When diagnosing a late card, verify its position after `mergeSyncedHistory`,
including calibrated turn snapshots. Do not change stored sequences or cursors.

## Summary history preserves conversation text

Summary pages use a base transport-row cursor and include non-tool context for
the turns present on that page. A long turn must still show its user prompt and
assistant aggregate even when their first-touch sequences precede the latest
100 tool rows. The original base-page cursor remains the next-page cursor.
Canonical prompt text parts stay inline; raw session/prompt text is a fallback
when parts are missing. Flatten pages by message_id and order by session_seq so
repeated turn context does not render twice. Tools remain available in work
groups and load their full details only when opened.

## Durable text segment boundaries

New Manager text rows carry `raw_json.text_layout = "segment"`. They represent
individual text blocks within a turn, not a whole-turn aggregate. Preserve their
message IDs and stored order: A, tool, B must remain A, tool, B after refresh or
observer replay. Do not concatenate distinct segmented rows when an intervening
tool is outside the currently loaded page. Legacy end-of-turn aggregate
reordering applies only to turns without segmented records. Historical merged
text is not heuristically split. Deploy this Console support before Manager.

Standalone artifact readers use one non-scrolling toolbar: a fixed "Back to
session" link, the artifact title (filename fallback), Copy link, Download, and
an options menu for refresh, open file, and file details. Do not fetch session
names for this link; source adapters retain the session/agent IDs. Artifacts
with a source session link to `/?session_id={encodedSessionId}`, selecting that
session in the Home workbench rather than opening `/sessions/{id}`. Artifacts
without a session association retain a generic Back action. Copy link copies
the current protected reader URL, including the content reference, never a
signed content URL. On mobile, navigation/download use labeled icons and Copy
link lives in the options menu, preserving room for the title. Filename (when
different from title), size, and creation date live in file details. Only
loading, processing, and failure states appear beside the title; full errors
remain in the viewer body. Do not show normal-status badges or renderer IDs.

Both embedded and standalone artifact Download links use the native `download`
attribute and `target="_self"` on the same-origin authenticated content endpoint.
Do not open this endpoint in a new tab: on Android, a new browsing context can
hand the URL to the installed TWA and change the request's navigation origin.
Keep `rel="noreferrer"` and the existing attachment disposition and signed-storage
redirect. The regional Worker's origin checks and Manager ownership checks still
apply. Validate downloads in both Android Chrome and the installed TWA.

## Snapshot-driven queued turns

Manager persists one queued draft per session (64 KiB maximum), dispatched by
paxd runtime snapshots without a browser conversation stream. Queue GET adds
optional state: queued, sending, uncertain. Poll nonempty queue entries so a
completed handoff cannot leave a stale card. Sending slots cannot be edited or
deleted. Uncertain means receipt was not confirmed; do not automatically resend
or overwrite it. Explicit deletion removes tracking, not an already received
prompt. The observer remains read-only and waits across one periodic snapshot
interval; it does not own queue dispatch. Deploy Manager before Console.

Queue and steer accept attachments too. Build the body with `turnPromptBody`:
text alone stays in `input`, and files use the conversation `content` blocks.
Files-only prompts are allowed, up to 20 files. The manager localizes files on
the node before responding and stores their metadata; the queued card lists
`attachments`. PATCH edits only the text and keeps the files. Older managers
ignore `content` files and omit `attachments` from the response.
`assertQueuedAttachments` turns that into an error and keeps the files in the
composer instead of dropping them, so deploy the manager first here as well.

## Discovering subsequent turns

The open workbench polls session metadata every five seconds (other consumers
retain the 30-second default). Runtime refresh also invalidates session metadata,
not just session lists. Observer suppression belongs to a session/turn pair;
changing runtime_turn_instance_id reopens a pinned observer even if runtime status
stays running. Changes in message timestamps or runtime status invalidate history,
so turns that finish between metadata polls still appear. No-running suppression
must never hide all future turns for a session.

### Session history synchronization

Session detail uses the node/agent/session route. Flat session lists are only
used to discover routing when it is unknown. Poll detail every five seconds
while visible; detail includes latest_message_id, latest_message_seq, and
latest_turn_id from durable Manager history, not paxd reporting.

Keep a healthy locally owned conversation stream. Otherwise observe a running
turn through events. On page resume refresh metadata and the history tail;
the workbench also immediately invalidates runtime/metadata queries on window
blur-to-focus, even when visibility never changed, bypassing the polling wait
and cache freshness. Coalesce focus and visibility events for the same return.
Window-focus handling is opt-in on runtime and history-tail refresh hooks; it
must not reopen healthy streams or refetch older history pages on each focus.
Runtime refresh also invalidates nodes. History sync queues a follow-up when
metadata or focus changes during a read, so fresh idle/latest-message/latest-turn
metadata is checked after the in-flight read commits instead of being dropped.
Unknown latest IDs while idle trigger after_seq catch-up starting at the second
newest known message. Follow has_newer rather than treating one page as complete.

On local/observed completion or discovery of an idle latest turn, read
history?view=summary&turn_id=... and follow before_seq until has_older is false.
Only a fully fetched turn containing turn_done is calibrated. Publish all pages
atomically into the session-scoped TanStack history-sync cache; retry failures
on metadata polls while retaining the old view. Calibration suppresses late live
fragments but does not make durable messages immutable. Manager appends/updates
message_parts under the same message_id and session_seq; latest head IDs are
ordering markers, not content revisions (even messages.updated_at need not change).
Every idle metadata poll re-reads the latest turn's complete paginated snapshot,
including already calibrated turns. Resume and explicit calibration also revalidate
calibrated turns encountered in the tail. Replace the entire turn only after all
pages succeed; turn_done confirms completion, while an idle snapshot can be
displayed without that marker. Removed rows disappear and failures retain
the previous snapshot. Without latest_turn_id, idle polls re-read the tail.
A turn_done in an ordinary page alone does not
transfer ownership. E2EE uses the whole-turn encrypted replay flow described below.

Older history pages do not refetch on focus. Prepending captures the visible
row ID and pixel offset and restores it in a layout effect before paint; bottom
updates must not affect that offset. Avoid content-visibility estimated heights
on timeline rows. Foreground recovery never resubmits prompts or cancels turns.
Durable ACP-derived event IDs are namespaced by their stored message_id. ACP
request and stream IDs can repeat across turns or resumed requests; using them
alone lets a prepended page move the latest live turn to an older event's anchor.
Keep requestId/toolCallId intact for permission decisions and tool updates.

### Idle history display without a completion row

Keep fully paginated history snapshots separate from turn completion. An idle
turn snapshot can update the display even without a synthetic turn_done row.
Only turn_done adds a calibrated/completed turn; snapshotTurnIds record full
history reads independently. Snapshot ownership is per turn: starting a new
prompt must not replace previous durable replies with retained partial streams.
Only the active turn's snapshot yields to live events. Prefer the local active
turn ID (including a pending ID) over lagging metadata; otherwise use the reported
active turn ID. When an active turn cannot be identified, retain conservative
live reconciliation. Do not stop a running
conversation merely because a history snapshot was fetched. Failed or empty
incomplete reads retain the prior snapshot.

## Runtime release configuration

The root layout waits for `connection()` and embeds an allowlisted public config
before client hydration. `PAX_RUNTIME_WS_BASE_URL` is a runtime-only WebSocket
origin and overrides the legacy build-time NEXT_PUBLIC_PAX_WS_BASE_URL. The same
Console image can therefore run in staging and production without rebuilding.
Unset runtime configuration preserves the existing hosted/legacy defaults.
Only wsBaseUrl, PAX_RELEASE_ID and PAX_COMMIT_SHA are exposed; never serialize
process.env or PAX_MANAGER_URL/Cloudflare credentials into the browser. Inline
JSON escapes `<` to prevent closing-script injection. REST remains /api/pax.

### Settings organization and device setup

Device lists, onboarding computer choices, and device health/counts exclude
nodes with `kind: "paxl"` using `isDeviceNode`. These are CLI login identities,
not runtime devices. Preserve the complete node query cache for identity and
agent associations. Nodes without a kind remain visible for compatibility;
never infer node kind from its display name or connection state.

`src/components/settings/` owns the English-first directory, health summary and
Add device flow. Keep pending approvals in Home, device maintenance and secret
transfer in device details, and technical profile fields in expandable advanced
sections. Preserve existing resource and Project/Target CRUD components.
Legacy Security, Developer, Diagnostics, API key and registration URLs redirect
to their new destinations. Mobile pages provide a parent link.

`components/connect/connection-onboarding.tsx` is the shared two-step flow for
Home/resource empty states and Settings Add device/Add agent. Node detail links
to Add agent with `nodeId`; multiple computers require a selection. Keep an
in-progress empty-state flow mounted when the new node/agent enters the query
cache, so users can finish setup and reach Start a conversation.

Quick connect and Browser sign-in are action buttons: clicking either prepares
its command immediately, including Quick connect on first render. Do not render
them as pressed-state selectors or require a separate initial Generate command
action. Show generation progress, prevent duplicate in-flight requests, and reuse
a valid displayed command when the same action is clicked again.

Quick connect uses the same-origin token API without an owner override. The
copied command uses the configured public runtime origin and invokes only the
paxd public installer, with `PAX_SETUP_AFTER_INSTALL=1`; that installer installs
both paxl and paxd before setup. Known production, staging, and legacy Console
origins map to download API origins; machine registration uses wsapi, never the
browser API. Use the authenticated bootstrap account region for production US/HK
install and setup commands even when a browser tunnel override is configured.
Custom origins and local ports are preserved. The "PAX is already installed"
option reuses the same token in a short paxd setup command without reinstalling.
Both commands include `--name default`, with guidance to replace `default` with
the desired device name before running; quote names containing spaces. The full
command passes the option through `bash -s -- --name default` to the installer,
which forwards it to `paxd setup`. Release paxd with name support and installer
argument forwarding before deploying this Console change.
The full command uses a quoted heredoc rather than nested shell quoting.
Fully download and check the shell shebang before executing: HTML, empty bodies,
and partial downloads must stop without execution. Propagate download/install
failures. Browser sign-in uses the same complete installer command, explicitly
clears any inherited `PAX_REGISTRATION_TOKEN`, and retains paxd's terminal login
link and `/connect` pairing flow. It needs no preinstalled CLI.

Onboarding shows the conversation link when the matching ACP connection is
running and reports its Agent ID. The authenticated regional Manager supplies
quota eligibility through same-origin `GET /api/v1/starter`. The optional
`sandbox_model_access` identifies the hosted Node, approved harnesses and lease
state. Its `agents` list reports each activation independently while quota
limits apply to the account. A response with the older single `agent_id` and
state remains supported, as do Pi-only `enrolled_node` and `starter` responses.

Click **Use Pax free quota** to send the selected `node_id` and `agent_id` to
`POST /api/v1/starter/wake`. The Console confirms readiness through GET for that
Agent and keeps the existing shared and per-user budget checks. The conversation
link remains available during setup. Model credentials stay with the hosted
runtime.

The one-use token stays only in mounted component state, expires at the server's
expiry (one-hour fallback), and can be regenerated. Never log it, put it in a
URL, or store it in Query/mutation caches. Both methods snapshot online devices
before exposing a command and poll for newly online computers. The API does not
correlate token and node, so users choose their online computer explicitly;
do not assert a detected computer consumed this token.

Agent setup checks the daemon inventory, offers Codex/Claude Code plus the
other reported types, and shows adapter-specific installation help. An
`available` npx command means the adapter can be downloaded on connection, not
that it is installed. The current API cannot independently verify agent CLI
installation or sign-in; keep this limitation visible, and never render those
checks as passed or missing based on adapter discovery alone. Runtime `running`
means connected, not proof of authentication or a successful ACP prompt.

Sequence discovery and connection polling: paxd permits one outstanding query
per node. Creation ACKs only start polling; require the matching connection ID,
observed generation/restart nonce, and running phase before offering the new
conversation link. Offline nodes block actions. Runtime failures retry the same
connection, and ambiguous create errors direct users to its device settings
rather than blindly creating duplicates. Automatic polling stops after 90
seconds with a manual check action. Ship the combined paxd installer with
`--registration-token-env` support before shipping this Console flow. See
`settings-migration.md` for preservation checks.

## Output-gap feedback and artifact reader width

The pending-agent dots acknowledge an initial send immediately. After visible
output, they appear only after a 1.5-second quiet gap; each new reply content
resets the timer. Identical history snapshots do not reset it. Active work groups
and non-streaming statuses suppress the dots, and session/turn changes reset the
local timer. This is display-only and never delays events or sends.

Markdown artifacts omit Reader controls in embedded previews. Standalone readers
show the controls/contents column only when the reader container is at least
56rem (896px), not when the browser viewport crosses a desktop breakpoint.
Narrow readers use a single content column and retain stored font preferences.
Recent-session row timestamps occupy the trailing edge of the metadata line;
agent/project/node context truncates in the flexible leading space. Archive
status precedes the timestamp so every row keeps the same time alignment.

Mobile composer attachment menus use continuous anchor positioning while open so
keyboard dismissal and visual-viewport shell reflow cannot leave the menu behind.
The mobile navigation reserves 4rem of content height plus the bottom safe area;
its top padding and bottom content padding are independent of that safe area.
ConsoleLayout reserves the same --console-mobile-nav-height to prevent overlap.

## Encrypted attachment uploads

Encrypted composers stage File objects in browser memory. Creation waits for
session/new before encrypting and uploading. `features/e2ee/attachments.ts`
derives an attachment-specific AES-GCM key from the existing root key, agent,
session, key epoch, and a fresh random attachment ID. Files use 4 MiB authenticated
chunks; the first version caps each file at 512 MiB and each prompt at 16 files.
Only binary ciphertext and opaque filenames reach the attachment REST API/storage.
The owner-only content endpoint with `?ticket=1` returns a signed download URL.
Send private descriptors through encrypted ACP `params.paxEncryptedAttachments`;
never send them through ordinary conversation or node control APIs. paxd consumes
these descriptors, authenticates/decrypts locally, and substitutes resource_link
blocks before dispatch/history projection. Upload progress and cancellation are
browser-local; failed uploads can be retried and completed uploads reuse their
object with a refreshed download ticket. Session-local plaintext files remain on
paxd for agent access; encrypted attachments currently render as file references,
without browser preview. Ciphertext is assembled as a Blob for single PUT;
resumable upload and disk-backed browser staging are not implemented.
Deploy Manager and paxd before enabling the Console upload UI.

## Encrypted whole-turn replay

`features/e2ee/replay.ts` restores the latest whole turn from the existing
`encrypted-events?view=replay` endpoint. HTTP pages contain at most 100 encrypted
batches by default; the loader freezes the first response's head_cursor and
continues with turn_ref/through_cursor/after_cursor until that turn is complete.
It validates route, key epoch, authenticated inner turn ID, and monotonic cursors,
merges normalized events per page, and yields between pages. Earlier whole turns
load on scroll using before_turn, the newer turn's exclusive start cursor.
The shared history pager also offers Load earlier messages. If the latest turn
does not fill the viewport, it automatically loads older pages until scrolling
is possible or history is exhausted, including after viewport resizing. Failed
loads stop automatic pagination and offer an explicit retry; prepend anchoring
preserves the current reading position. Older-page reads do not reset the live
SSE cursor or discard already loaded turns.

Paxd journals the original user prompt as an encrypted event before ACP dispatch.
Its opaque outer turn_ref matches the encrypted turn_id. Manager indexes and
returns ciphertext without parsing ACP or waiting for canonical message/part
projection. The reference exposes grouping only, not prompt content. Prompt
normalization uses the optimistic request identity so the live echo does not
create a second user bubble. Original attachment references survive replay.

`use-e2ee-session-runtime.ts` waits for initial replay, then subscribes to SSE
at the frozen session head. Arrivals during replay are recovered through SSE;
reconnects retain the latest authenticated event cursor. Replay and live events
use the same normalizer and text stream identity. The primary timeline merges
the complete replay prefix with its live suffix. There is no 1.5-second history
poll, focus refetch, or completion refetch. Decrypted replay is held in TanStack
Query only while observed (gcTime 0); root keys remain outside the query cache.
A mounted session still retains loaded turns and live events, with no blind cap.
Outbound commands wait for the initial replay boundary, joining its in-flight
query once. This prevents a fast session/new response from entering the snapshot
and bypassing the live RPC resolver. Bootstrap callbacks reuse the completed
query even when captured before replay finished.

Legacy events without an outer turn reference form one unindexed replay bucket.
For that bucket only, the loader reads a 100-row canonical history page and the
existing browser-side prompt-context completion once, filters it to replayed
turns, and uses `reconcile-history.ts`. It does not guarantee all old prompts are
recovered or turn-bounded loading for old ciphertext. New indexed turns do not
use canonical history. Old segmented/aggregate canonical history contracts remain
supported by the compatibility adapter. Ordinary session behavior is unchanged.

Deploy Manager's schema/API, then paxd's prompt echo/turn metadata, then Console.
A pre-replay Manager returns SSE to the JSON query; Console cancels that body and
reports the unsupported API instead of waiting indefinitely. No plaintext fallback
is allowed. See replay.test.ts and use-e2ee-session-runtime.test.tsx for BDD cases.

E2EE device authorization uses `short-code-v2` for the eight-digit browser flow.
A new browser keeps a random code seed, the original high-entropy pairing secret,
and a recipient capability in IndexedDB v3. The code rotates every 60 seconds;
the previous generation has a 30-second grace period. A request lasts 10 minutes.
An authorized browser matches the code automatically, then explicitly approves
within 30 seconds. Neither matching nor displaying the code transfers the root
key. Device names are descriptive labels, not independently verified identities.

`short-code-crypto.ts` runs both OPAQUE roles using pinned
`@serenity-kit/opaque@1.1.0`; `short-code.worker.ts` keeps WASM work off the UI
thread. Registration/setup remain local. The relay receives login messages and
an authenticated encrypted copy of the original pairing secret, never an
8-digit-code commitment/verifier. OPAQUE identities and AES-GCM AAD bind account,
agent, request, recipient public key, device, epoch, attempt, and generation.
The existing root-key wrapping protocol is reused after explicit approval.
The library has a published security review; this application protocol has not
had an independent cryptographic audit.

Manager must be deployed first with its additive schema and short-code routes.
All requests still use the same-origin proxy. `X-Pax-Pairing-Capability` contains
a random 32-byte capability (not the short code); Manager persists only its hash.
The authorized browser tries at most three pending v2 requests and two valid code
generations per request. Every handshake, including successful ones, consumes
one of 30 attempts per account and account/agent in a fixed 10-minute window.
Manager stores counters transactionally across instances; the receiving browser
also persists a local budget against a dishonest relay. Rotation, regeneration,
and reload do not reset that budget. Multiple successful matches fail closed.

Where available, a browser Web Lock serializes recipient work across tabs.
The recipient saves each handshake answer before posting it so lost responses
and reloads can resume it. Expired/failed handshakes cannot deliver keys. Request
terminal states include approved, expired, superseded, cancelled, and rejected.
The existing approved-package recovery remains available after request expiry.
The paxd command option creates a fresh legacy request; it never passes a short
code to the legacy verifier. No paxd upgrade is needed for that option.

Validation: `pnpm test run src/features/e2ee src/components/e2ee` covers lifecycle,
crypto, timing and UI. `node scripts/e2ee-short-code-browser-check.mjs` against a
local production build (default port 3028, override `E2EE_CHECK_URL`) uses two
isolated Chrome contexts and mocked API traffic to verify both device directions,
wrong codes, refresh recovery, explicit consent, actual key decryption, and mobile
overflow. It requires locally installed Chrome and does not access real accounts.

## Direct regional access and fixed account routing

The opt-in Node gateway in pax-manager `workers/region-directory/src/regional`
serves `/auth/*`, `/api/region-config`, bootstrap, `/api/pax` and WebSockets before
Next.js. Its local PostgreSQL directory contains all US/HK account routes and
WorkOS subject bindings; business data remains in the home Manager. One authority
writes registrations and replicates committed records. Local hits need neither
Cloudflare D1 nor cross-region discovery. Unknown accounts fail closed when the
authority is unavailable. Deployment and D1 migration instructions live in
pax-manager `workers/region-directory/regional/README.md`.

`/api/region-config` returns `mode: "direct"`, the current `region`, both configured
HTTPS `origins`, and an optional `entry` hint. RegionGate validates these origins
before DirectRegionGate boots the account once. No probes, focus refresh or
periodic bootstrap run in direct mode. Existing accounts keep their original ID
and region; new accounts explicitly choose once. A verified foreign assignment
navigates to that origin before any account queries mount, preserving the current
path, query and hash. All subsequent REST/SSE calls stay on `/api/pax` and tunnels
use the home origin even if an old public WebSocket override exists.

Only `us` or `hk` is saved under localStorage `pax:account-region`. The hint may
skip bootstrap on the designated entry origin; it is not authentication or an
assignment. A new browser/device still recovers its account from the directory.
An authoritative return adds the navigation-only `pax_region_return=1` flag; the
destination consumes/removes it and ignores stale entry hints to avoid a redirect
loop when changing accounts. Destination login and bootstrap remain mandatory.
Host-only WorkOS cookies may require a sign-in round trip on a new regional host.
No token, cookie, email or account ID is carried in the navigation URL.

The direct gateway must intercept API paths before Next.js. Keep
`PAX_BROWSER_REGIONS_ENABLED=true` as a fail-closed fallback and configure the
regional canonical origin; an unavailable gateway must not cause a fallback to
the old central proxy. Deploy the paired gateway and Console changes together,
import and verify the old directory before admitting traffic, and keep only one
registration authority. Native applications must persist the returned `api_url`;
this Console change does not modify the Android client or production DNS/TLS.

## Legacy Worker region bootstrap and edge routing

Production regional mode is runtime-configured with
`PAX_BROWSER_REGIONS_ENABLED=true` and
`PAX_REGION_PUBLIC_ORIGIN=https://paxworkspace.net`. `/api/region-config` is
no-store and publishes only the mode and canonical origin. RegionGate runs
inside QueryProvider before any AuthGate/account requests. Alternate Console
hostnames navigate to the canonical host while preserving path/query/hash.

The gate calls POST `/api/v1/region/bootstrap` with an empty JSON body to restore
existing users. Only new users see the region choice. Real no-store origin probes
run concurrently through `/api/v1/region/probe/us|hk`, with echoed random nonces;
unavailable regions are disabled. The fastest reachable region is recommended,
then the user confirms. No client region preference can override an existing
D1 assignment. Only a ready result mounts account components and `/me`.

REST and SSE continue through same-origin `/api/pax`; WebSockets use the same
origin after bootstrap. The Cloudflare Worker verifies Access plus its HttpOnly
route cookie and forwards to the fixed regional Manager. Browser code never reads
the cookies or chooses an API host from user input. The bootstrap result is
TanStack Query state, refreshed every 20 minutes and on stale focus; the signed
route cookie expires after one hour and the Worker can recover an existing
assignment from D1. Failures remain visible without switching regions.

When regional mode is enabled, the Next `/api/pax` fallback returns 503. The
active edge routes must be installed before enabling the Console flag. In legacy
mode the existing Next proxy and configured direct WebSocket behavior remain.
HTML/static assets use the common Console origin; business traffic is regional.
The production rollout also requires regional Manager read-only identity mode,
matching provisioning secrets, and a final legacy inventory reconciliation.
Machine tickets, paxd routing and automatic installer changes remain separate.

Validation: `NODE_OPTIONS=--no-experimental-webstorage pnpm exec vitest run`
avoids the Node 24.19 global webstorage/jsdom collision in existing tests.
`pnpm exec vitest run src/app/api/region-config --coverage
--coverage.include=src/app/api/region-config/route.ts` verifies the new backend
handler, which has 100% coverage. Region gate, recovery, probe failure and tunnel
selection have focused tests; lint, typecheck and production build are required.

## Image publication

The main branch image workflow builds the existing Dockerfile, verifies its
immutable GHCR digest and registers it in PAX Release. It does not deploy
production or inject runtime environment files into the image. See
[image-release.md](image-release.md) for credentials, failure recovery and
manual runs.

Release image registration can additionally authenticate to Cloudflare with the
per-repository `PAX_RELEASE_CF_CLIENT_ID` / `PAX_RELEASE_CF_CLIENT_SECRET` Actions
Secrets. They stay in publication steps and never enter the Console runtime or
browser bundle. See [image-release.md](image-release.md) for migration and checks.

## Regional paxl login approval

`/paxl-login.html` accepts a single `code` with optional explicit `region`, or
regional `us_code`/`hk_code` values. Duplicate or mixed parameters fail before
approval. With regional mode enabled, Console submits through the same-origin
`POST /api/v1/region/paxl-login/approve`; the Worker reads the existing assignment
and forwards only the home code with signed identity proof. An unavailable home
request is an error and never falls back to another region. The login route does
not provision accounts or add D1 state. Existing AuthGate/RegionGate handles
normal account bootstrap before approval.

Browser approval confirms identity only for the versioned CLI protocol. The CLI
pins one identity and region durably, commits there, saves the credential, then
acknowledges receipt. The page may close after confirmation; CLI completion is
separate. Explicit `admin=1&region=hk` displays the administrator destination and
requires administrator permission from the existing target Manager account.
Ordinary login cannot override the directory assignment. Regional parameters
fail closed on legacy Console; simple single-code legacy mode remains supported.

Roll out Worker and Console before regional Managers start requiring signed
proof, then release the new CLI after both Managers support `client_commit_v1`.
Cached old Console code must be refreshed. Validate with `vitest run
src/features/auth/paxl-login.test.ts
src/components/connect/paxl-login-page-client.test.tsx`, typecheck, lint and build.

## Paxl remote upgrades

Node rows and advanced node settings show `metadata.paxl` as the last daemon
observation (installed/missing/probe_failed, version, real path and probe time).
Offline observations are explicitly labeled. `PaxlUpgradeDialog` resolves the
stable paxl artifact, submits an explicit version through the same-origin
`POST /api/v1/user/{user_id}/nodes/{node_id}/paxl/upgrade`, then follows the
daemon command endpoint (see the maintenance dialogs above). Received is
pending; only applied means the daemon verified the actual installed
executable. This action does not restart paxd.

Recovery after reloads, other browsers and node disconnects comes from
Manager's recorded `latest_daemon_commands`; the node detail page shows the
latest paxl upgrade and resumes a running one in the dialog. Nothing is kept in
localStorage. Install the compatible Manager and paxd before enabling the
action. The opt-in cross-repository browser fixture is
`scripts/paxl-upgrade-e2e.mjs`; its runner lives in Manager's
`TestPaxlBrowserUpgrade` and uses the production paxd control runner and installer.

## Paxl upgrade release lookup recovery

The upgrade dialog reads stable metadata through the same-origin regional proxy
`/api/pax/api/v1/public/artifacts/download`. The Worker must allow this exact
read route and retain identity and account-region checks. Worker error envelopes
use `error`; apiFetch maps known routing errors to actionable messages with HTTP
status and keeps Manager `message` errors. Unknown Worker details remain hidden.
A failed lookup displays a release-check failure and a read-only retry action.
Install stays disabled during lookup or after failure, including cached versions.

## Scheduled session provenance

paxd owns cron definitions, trigger execution, prompt/workspace snapshots, and
native session bindings. paxl provides local CRUD. The node-authenticated Manager
`POST /api/v1/node/agents/:agent_id/sessions/register` endpoint returns the normal
Pax session ID, deduplicating the native ID and durable registration ID.

Console reads `metadata.origin` from ordinary session queries. The parser lives
in `src/features/sessions/session-origin.ts`; the shared `CronOriginBadge` shows
the task name with cronjob and creation-run IDs in its tooltip. It appears in
recent sessions and the workbench. Reused sessions retain the original creation
run. Missing or unknown metadata leaves existing sessions unchanged.

Messages and permission requests use the existing E2EE runtime/history paths.
Deploy Manager support before enabling tasks in updated paxd, then update Console
for provenance display. Offline execution can appear after registration and
history synchronization recover. No browser scheduler or cron management page
is introduced; use `paxl cron` for task management.

Projects settings can include archived projects through Include archived. The
settings page and breadcrumb load the inclusive project list so archived project
links remain readable. Archived projects show a badge and disable project and
workspace-target mutations. Home continues to request active projects only;
project archive does not cascade to children, targets, or sessions. Project
archive and session archive are independent. The API currently has no project
restore operation.

Home workspace selection also offers enabled targets from other agents in the
same project on the selected agent's device. Deduplicate these paths against
current-agent targets and each other. Reuse is explicit, preserves the selected
agent, and passes only the directory, never the source agent's target ID. Reuse
does not implicitly save a new target or change the default workspace.

## Automatic Secretary settings

`/settings/secretary` is available to every authenticated user through the
desktop settings workspace and the mobile Settings directory. It selects
exactly one existing owned agent using `useAgents(userId, "owned")`. Keep
explicitly foreign agents out of that selector even if a response includes one.
An offline owned agent may be saved; work waits for its connection. Do not create
an agent or enable Secretary implicitly.

`src/features/api/secretary.ts` owns same-origin GET/PATCH `/secretary` and POST
`/secretary/run` under the authenticated user path. Settings and runtime status
belong in user-scoped TanStack Query caches. Form choices are local drafts until
Save settings sends `agent_id`, `enabled`, and `expected_revision`. A disabled
configuration may clear the agent with an empty ID. The backend owns current
agent availability, work scheduling, source permissions, model calls, and
immutable summary publication; this page does not run a browser processing loop.

Do not optimistically mark a save or run successful. Cancel stale settings reads
before mutations. Settings saves use returned server state; bulk retry uses the
separate acceptance receipt described below. A 409 refetches settings and
requires the user to review the new revision. Runtime-only updates must not
change the settings CAS revision or reset an unsaved form. Poll status every
five seconds while enabled and fifteen seconds while disabled. Disable remains
available when the saved agent disappears or the inventory cannot load. Show
bounded safe errors, queue size, last completion, and an explicit manual run;
while processing continues, explain that a previous task failed and other
conversations are still processing. Keep historical errors distinct from the
current run; request acceptance does not mean a summary has completed. Search
remains a separate, read-only view of persisted summaries and their exact source refs.
An inventory authentication failure hides cached agent names. The progress jump
scrolls only the inner settings panel; it must not scroll the fixed Console shell
or move mobile navigation away from the bottom of the viewport.

Bulk retry sends POST `/secretary/run` with `{request_id}` through the existing
same-origin user scope. The namespace for local state is the real authenticated
`User.user_id`, never the route selector `self`. `secretary-retry-requests.ts`
keeps unacknowledged IDs in a Zustand store persisted to sessionStorage per tab
and owner. A lost response retains that ID for an explicit retry and reload;
only a matching validated acknowledgement clears it. Storage failure preserves
the in-memory ID but cannot guarantee recovery after a reload. Writes have
`retry: false`; no browser loop retries a command automatically.

The new Manager returns an immutable HTTP 202 receipt with `request_id`,
`state: accepted`, and `accepted_at`. Validate that the ID matches the request;
never store a receipt as Secretary settings. Show acceptance independently of
settings and task refreshes, which run without delaying the mutation result.
The acknowledgement and unconfirmed-request controls remain visible if settings
refresh fails. Request acceptance does not indicate task or model completion.
Bulk scheduling preserves paused, running, and unknown executions; individual
controls retain responsibility for explicit execution restarts.

Deploy Console first, then Manager. Console explicitly accepts both the legacy
Secretary settings response and the new receipt. Old Console can mistake a
receipt for settings and must be upgraded before receipt-only Manager is
deployed. Owner/request-ID deduplication and preserved unknown executions are
guaranteed only after both deployments; an older Manager ignores the new body
and an explicit retry during the transition retains its old behavior.

### Individual Secretary tasks

`features/api/secretary-tasks.ts` owns same-origin user-scoped GET `/secretary/tasks`,
GET `/secretary/tasks/:task_id`, and POST `/secretary/tasks/:task_id/actions`.
The settings page lists pending sources in compact responsive cards. Task IDs are
source IDs; batch and attempt IDs remain separate in the expanded details.
Task and history pages request 20 records and use only server cursors. Refresh
tasks / Reload details resets pagination. Poll the list and open details every
five seconds. Authentication failures or a detail 404 replace that card with
an unavailable notice and Refresh tasks, hiding cached metadata, history,
execution links, actions, and restart confirmation. A transient 5xx keeps the
previous readable data with its retry notice.

Check existing result only inspects the same execution. Explain recovered,
still unknown, and invalid saved results without implying a new model call.
View execution is available only when Manager supplies an accessible execution
session ID. Map safe error codes to fixed text, including model_connection_failed;
never render raw error_message, prompts, model output, receipts, or tokens.

Control requests echo the observed control revision, batch ID, attempt ID, retry
epoch, and settings revision. Retry affects only that source's current input.
Unknown/expired-running retry requires the duplicate-work confirmation and
confirm_restart=true. Active leases disable retry and recheck; pause/resume
affect future scheduling and allow a current execution to finish. Bulk retry
confirms its wider scope and requests background scheduling while preserving
per-source pauses, active leases, and unknown executions.

Every control mutation has retry=false and its own pending state. Refetch tasks,
details, settings, progress, and summaries after success or failure, including a
409 or a lost response. Do not silently retry a POST or route a per-task action
through `/secretary/run`. Keep action notices outside an individual row so a
success remains visible when the completed source disappears from the list.
Use wrapping actions with 44px mobile targets and shared UI/confirmation/ID
primitives. `secretary-tasks.test.tsx` and its API counterpart cover these boundaries.

`scripts/secretary-smoke/run.mjs` verifies real settings HTTP behavior with an
explicit isolated test agent. It enables/disables and restores that fixture's
configuration, checks reload and mobile navigation, and captures screenshots.
It does not mock requests or treat accepted settings as proof that generation
and immutable provenance have completed; those belong in Manager acceptance.

### Published summary progress

`src/features/api/secretary-progress.ts` reads GET `/secretary/progress` with
bounded opaque-cursor pagination. It has an independent user-scoped TanStack
infinite query, polling every thirty seconds even while Secretary is disabled.
Refresh replaces loaded pages; explicit refresh discards old cursors. Session
rows are keyed by `source_id` and deduplicated using the newest returned row.
Do not derive universe counts from the loaded page. Use the authoritative
`counts` and show `as_of`; totals and remaining work may rise as content changes.
Updating progress must not remount an unsaved Secretary configuration form.
The Current status Queued count is queued work, not remaining summary coverage;
the Summary progress section separately counts the entire eligible universe.
HTTP 503 with the exact message `Secretary progress is updating. Please try
again shortly.` indicates that current progress is being prepared. Show an
updating status in both progress sections, hiding cached counts and rows until
the next complete response. Keep automatic polling and manual refresh enabled;
ordinary 503 responses and other errors retain their existing error treatment.
Home, resource/monitor lists, and agent-detail lists also filter internal work
from cached list pages using the shared
`isInternalSecretarySession` predicate: exact `source: secretary_internal` or the
reserved `sess_secretary_` ID prefix. Do not match display names. Authorized
explicit session links remain readable for diagnostics. The per-agent query
projection applies to existing cache entries and live cache updates without
mutating stored metadata; ordinary chats on the configured Secretary agent
remain visible.

The progress universe is currently owned, visible, nonempty canonical plaintext
user/assistant content. Empty, encrypted, archived/deleted/inaccessible, reasoning,
tool and internal Secretary execution sources are excluded by Manager. Completion
comes from committed per-message processing, including explicit no-summary
outcomes. A message contributing to multiple summaries counts once; coverage rows
are not the processing ledger. An active model read never increases completed
counts. The UI uses Partly processed and shows no model percentage.
Show exact turn counts only when `ungrouped_messages` is zero and known turn
groups exist; otherwise use message counts without guessing turn boundaries.
Overview metrics and a jump link sit above configuration; the per-session list
follows the controls, with source agent/session identity and canonical session
links. A progress failure has its own retry and does not disable configuration.

### Reading published summaries

View summaries on `/settings/secretary` opens the ordinary owner-facing
`/settings/secretary/summaries` page, including when automatic summaries are off.
`features/api/secretary-summaries.ts` requests GET `/secretary/summaries` with
twenty items and an opaque cursor through the same-origin user proxy. Manager
reads all currently readable, owned published summary subjects from PostgreSQL,
newest current revision first; this requires neither administrator access nor ES.
Each row is an independent summary Node, keyed by `summary_id`; one origin
session can have multiple summaries. Explicit `node_status: empty` marks a revision
with no retained content; do not infer it from an empty body. Optional Manager-supplied `node_type` is
`summary` in this release. `origin_source_id`, `origin_agent_id`,
`origin_session_id`, and `origin_session_title` describe the organizing origin,
not all factual dependencies or authorization. Legacy responses may omit them.
Display the supplied origin title and link only an explicit origin session ID;
never infer it from subject IDs or evidence. Additional evidence sessions do not
create duplicate result cards in Console; Manager supplies the search group.
An empty permission-filtered page may still offer Load more. Expired cursors
require Refresh, which clears selection and restarts the first page.

Selection lives in the URL as `summary_id` plus a pinned `revision`; newly
published list versions never silently replace an open version. Version history
loads GET `/secretary/summaries/:summary_id/revisions?limit=20&cursor=...` only
after disclosure, through the same-origin user proxy. It returns the summary
list page shape, ordered by revision. Do not assume revisions are contiguous.
History uses separate user/summary-scoped TanStack cache keys and rechecks access
on opening; an empty filtered page can retain a next cursor. A failed first-page
refresh hides cached history, continuation failures can retain already loaded rows,
and any 401/403 hides the entire reader. Reload versions discards expired cursors.
Selecting a history row still reads the pinned version through Manager.
Details use
the owner-authorized `/search/read` protocol and safely render the complete
Markdown body, claims, evidence, frozen coverage, and exact child-summary refs.
Summary evidence may carry `view: "head_tail"` metadata when the Secretary's
initial prompt exposed only the beginning and end of a long user message.
This is not a public read view: read/expand requests still use only `first`,
`last`, or `full`. Evidence navigation retains the exact message version and
does not forward this metadata as the requested view.
Evidence opens in the shared source reader while retaining the summary pane and
its reading position underneath. Closing the source returns to the same summary.
Only successful source reads supply real session/message IDs for workbench links;
the internal summary subject ID is not a session ID. Missing historical versions
stay unavailable instead of falling back to current text.

TanStack Query owns the user- and version-scoped list, detail, and source caches.
On entry, wait for cached data's permission revalidation before rendering it.
401/403 from any read hides all cached list/detail/source content. Other detail
errors also hide old body text and offer Retry. Desktop uses a split list/reader;
mobile switches panes with Back to summaries, retaining the list's pagination.
An empty result means no published summary is available, with a settings link
for checking processing progress.

### User guidance and manual summaries

`features/api/secretary-control.ts` uses `apiFetch` / `userPath` exclusively:

- GET/PUT `/secretary/guidance?scope=user`, or `scope=session&source_id=...`.
  Writes send `instruction` and `expected_revision`; blank clears that scope.
- POST `/secretary/operations/prepare` freezes `source_id`, `kind`, `scope`
  (`pending`, `all`, or `selected`) and optional message/summary IDs.
- GET `/secretary/operations/:operation_id` reads status without dispatching.
- POST `/secretary/operations/:operation_id/submit` sends an idempotent
  `request_id`, `expected_revision` and the reviewed action payload.

`secretary-user-control.tsx` contains the default/session guidance editors and
the task/summary control dialog. Session progress rows also expose this dialog,
so manual completion works for an unstarted session without a task, summary or
configured agent. Unsaved session requirements block preparing a new operation;
save or discard that draft explicitly. Existing-operation reads stay available.
Saving defaults or session guidance never
implicitly reruns history or mutates already frozen input. Guidance is limited
to 4,096 Unicode characters and 8,192 UTF-8 bytes, with NUL rejected. A conflict
or background refetch preserves the unsaved draft; reload is explicit.

Prepare has no model side effect. Guided operations accept one-time requirements
and selected complete messages. Manual completion submits title/body, processed
message IDs and separately selected representative sources. Manual edits inherit
frozen source references and process no messages. Use `task.task_id` or explicit
`summary.origin_source_id`, never infer a source from display text. Manager
remains authoritative for permission, source versions, progress and fencing
late model output. Replacement of active/unknown work is an explicit checkbox.
The range picker prepares at most 4,096 messages. Its advanced selection accepts
explicit message IDs for a smaller range in larger sessions. It deduplicates IDs
and never silently truncates a larger source; Manager validates membership and
complete-message eligibility. Title/content limits are 4,096 UTF-8 bytes / 64 KiB.

Mutations have no automatic retry. An unchanged payload retries with the same
request ID while its editor is open; changing payload creates a new ID. Poll
queued/running operations every three seconds, and invalidate summary, progress,
task and settings caches after submit. Do not store operation payloads in
localStorage, forward one-time instructions to unrelated automatic tasks, or
make optional cross-session relationships a publication requirement.
Task responses can include `operation_id` for unfinished work. View current
operation reloads that operation after closing or refreshing; it never prepares
another range or dispatches. Revalidate access before displaying cached content.
Attention outcomes stop polling and show safe source/summary/invalid-output/
input-limit/unknown-execution explanations. Summary details label explicit user
authorship; legacy or missing authorship stays neutral.
Manual completion does not delete or correct older immutable stale summaries;
their Source changed badge does not promise automatic repair.

## Summary developer inspection

`/admin/summaries` lists the current administrator's readable current summaries
without a keyword query. The desktop sidebar exposes Summary developer only in
the effective admin view. Mobile reuses the Customers bottom item and the shared
administration tabs. `SummaryBrowserAccess` checks `canSeeAdminFeatures` before
mounting queries; ordinary users and Preview as user cannot mount the list or
detail browser. Changing identity remounts its local state.

`features/api/developer-summaries.ts` uses same-origin `/api/pax` GET requests to
`/api/v1/user/self/developer/summaries?limit=20&cursor=...` and
`/api/v1/user/self/developer/summaries/:summary_id?revision=N`. Manager checks
administrator status independently and retains normal ownership/source access.
There is no owner selector or cross-user read authority. These endpoints read
PG directly and do not require an Elasticsearch projection. Deploy the companion
Manager endpoints before publishing this Console; an older Manager produces an
explicit load error rather than an empty successful list.

The list uses server opaque cursors, including empty pages with continuations.
Refresh clears the selected detail and restarts the cursor chain. TanStack Query
keys include administrator identity and, for detail, the selected ID and exact
revision. List, detail, and nested source 401/403 responses hide all cached
developer content until refresh. The optional `SearchSourcePanel.onAccessDenied`
callback propagates evidence-read denials to this page; ordinary search retains
its existing source-error and dismissal behavior. Other errors hide the cached
body. Direct ID lookup accepts an
optional positive revision; blank requests current. Detail reuses the search
summary/source renderers, preserving frozen message hashes and child summary
versions. Raw JSON is a text-only disclosure of the returned summary object.
No body, source receipt, selected record, or cursor is persisted in browser
storage. This page does not generate, publish, edit, or delete summaries.

Focused tests: `pnpm exec vitest run
src/features/api/developer-summaries.test.tsx
src/components/admin/summary-browser.test.tsx
src/components/shell/summary-navigation.test.tsx`. The repository browser smoke
workflow lives in `scripts/admin-summary-smoke/`; it uses the real isolated
Manager/PG API and same-origin Console proxy rather than intercepted responses.

### 多摘要成果浏览器检查

`scripts/summary-nodes-browser.mjs` 在本机 Next.js 页面使用明确的合成 API 数据，验证
同 session 两份独立摘要、按需版本历史、固定旧版读取、证据返回路径，以及 1440px/390px
布局无横向溢出。它不连接真实 Manager，不证明后台生成或权限持久化已通过端到端验收。
可用 `PAX_SUMMARY_CONSOLE_URL` 指定 loopback origin，默认 `http://127.0.0.1:3124`；
`PAX_BROWSER_TEST_EXECUTABLE` 可指定已安装 Chrome。截图写入临时目录，测试输出明确标注 fixtures。

### Summary 与执行状态兼容

Task result checks accept `result_failed` when Manager has durable proof that
the original execution failed or was canceled. This notice does not claim that
a summary was published. The check itself sends no new model request; future
scheduling follows Manager's task retry budget and pause state. Unknown results
retain their separate check-or-confirm-restart flow. Raw execution errors are
never displayed.

成果的可选 `node_status: stale` 显示 Source changed，仍可查看被授权的旧正文与确切证据，
不能当成 empty。历史 revision 的状态由 Manager 对该版确定，不套用 current 状态。
撤权后的正文由后端拒绝，不能只加一个过时标记。

Secretary 设置响应的可选 `execution_state` 支持 queued、waiting、running、output_received、
needs_recovery、unknown、blocked。Current status 卡只使用固定解释，区分已保存输出、
等待恢复和自动重试暂停；running 是已记录 attempt，不等于确认原生进程仍在执行。
`blocked_reason` 的安全枚举按白名单解释，不展示未知字段或原始执行错误。
兼容 execution_unknown、lease_expired、invalid_output、execution_failed、canceled、retry_required，
并接受 retry_exhausted/execution_canceled 的安全别名。`waiting` 配合
`connection_backoff` 显示连接暂不可用、后台将自动重试；此时不显示旧错误或声称正在运行。
`blocked` 配合 `connection_retries_exhausted` 显示连接重试已耗尽，并保留批量重试入口，
agent 不可用时该操作仍禁用。原始连接错误不回显，页面不推断重试次数或倒计时。
关闭优先；普通 agent 不可用及旧响应维持原有展示，不新增诊断页面或浏览器调度循环。

## Docker desktop keyboard and local input methods

Docker takeover keeps the noVNC canvas for direct keys, shortcuts and pointer
input. A local text field supports browser/OS composition: candidate updates stay
local; Send text transmits the exact UTF-8 string through a transient Docker view
text command. It does not convert Unicode to X11 keycodes or simulated IME keys.
Newlines and tabs are pasted as text, not Enter/Tab key actions. The 2000-character
draft lives only in component state, is consumed before sending and removed on
disconnect/unmount. A pending send disables edits and duplicate submission.

VNCChannel drains earlier pointer/focus input before the paste. The text command
shares the active VNC connection's owner and sequence fence; an ambiguous failure
closes the stream without replay. Text never enters ACP history or persistent
client state. The fixed Docker helper owns a temporary UTF-8 clipboard, checks
remote window focus, dispatches one paste and releases clipboard ownership.
A transport ACK does not prove the target webpage accepted the value.

Deploy Console, paxd and the Docker runtime together. The runtime uses client-side
lock-key state (-skip_lockkeys), startup/exit key clearing, UTF-8 and CJK fonts.
Interactive connection clears stale modifiers; ordinary previews do not. Old
nodes surface an update/reconnect error rather than falling back to Unicode
keystrokes. Docker changes require image rebuild/recreation; reconnecting Native
Chrome MCP does not update the Docker image.

The Docker viewer offers Open in new page at `/nodes/{nodeId}/browser`, reusing
AuthGate and node-scoped APIs without credentials in the URL. Navigation starts
in preview; opening from an embedded viewer releases that viewer. The standalone
page owns useConsoleViewport without the app sidebar or bottom navigation. Its
remote desktop fits a bounded flex region; local text/toolbar scrolling stays
separate. A bubble-phase, non-passive wheel guard on the interactive frame stops
letterbox events from scrolling chat, while noVNC handles canvas wheel first.
Only the interactive frame has touch-action:none; previews and text fields retain
normal browser gestures. Text entry starts collapsed on the standalone page.

The connection-time modifier reset emits only remote key-up events; it does not
unify Mac/Windows layouts or toggle CapsLock. noVNC's platform handling remains
responsible for direct keys and shortcuts. Phone users can watch preview without
keyboard capture, use two-finger remote scrolling when controlling, and compose
with their local soft keyboard through Type text. Mobile viewport/touch tests do
not establish physical iOS/Android/Windows keyboard compatibility.

### Artifact audio/video preview

The shared artifact renderer uses MIT-licensed Media Chrome React controls for
audio/video in embedded and standalone previews, styled with the Console theme.
Media MIME types and common file extensions select native stream renderers,
including generic download hints from older Managers. Existing MIME precedence
is preserved for misleading filenames.

Media sources use the permission-checked signed URL directly. The browser
handles HTTP Range requests to object storage, without a JavaScript fetch or a
whole-file Blob allocation. The 25 MiB Blob limit continues to apply to image,
PDF, and HTML previews; audio/video have no whole-file preview size limit.
The media element uses preload="metadata" and no crossorigin attribute; it
needs no Manager cookies or Authorization header at the storage origin.

All preview loaders retain the existing content API's expires_at. Active media
previews renew expiring links through the same authenticated Manager endpoint
and preserve position, volume, mute, speed, and paused state across URL changes.
Renewal is bounded, deduplicated, and suspended for collapsed previews. A failed
renewal offers retry and download guidance. No new endpoint or auth mechanism
is introduced; object storage remains private.

Collapse (including switching to a sibling preview) pauses playback. Artifact
fullscreen preserves playback state, while closing and reopening starts a fresh
preview without autoplay. This uses Range playback of original media files;
it does not add HLS packaging, transcoding, or adaptive quality selection.

## Voice input

The Mic in the session composer and in the Home new-session composer streams
dictation into the draft through the manager. Text appears while the user
speaks, is revised in place, and is never sent automatically. Both composers
use `useComposerDictation`, so a new prompt input should use it too rather
than re-implementing send-while-dictating.

- Endpoints: `GET /api/v1/user/{user_id}/voice/config` is a normal REST call
  through `/api/pax`. `GET /api/v1/user/{user_id}/voice/stream` is a WebSocket
  on the regional WebSocket origin from `browserWebSocketUrl`, the same
  resolution as the agent tunnel. Next route handlers cannot proxy it.
- Availability is server-driven. Each manager instance picks a provider with
  `VOICE_PROVIDER` (US: OpenAI, HK: Qwen). `VOICE_ADMIN_ONLY` defaults to true.
  If the config call fails, as on a manager without the endpoint, the Mic is
  hidden. Encrypted sessions disable it.
- Keep microphone capture, resampling, and protocol frames inside
  `src/features/voice/`. Components use `useComposerDictation` and
  `ComposerVoiceControl`. Dictation writes the composer draft through the
  console store, and the draft is read-only while it runs. Esc and the stop
  button only stop. Send, queue, or Enter during dictation stops it and sends
  once the final transcript is in the draft. A failed dictation is kept
  rather than sent. Steer is disabled while dictating. Dictation never moves
  focus to the textarea, because that opens the keyboard on phones. Level
  updates go through the `VoiceLevel` external store, so the composer does
  not re-render for them.
- Microphone choice lives on the Settings "Voice input" page, stored per
  device in localStorage (`microphone-preference.ts`) and read when
  dictation starts. The default "Keep music playing" turns off echo
  cancellation, noise suppression, and auto gain so Android keeps Bluetooth
  earbuds in their music profile and uses the built-in microphone.
  "Headset microphone" enables them and uses the headset microphone at the
  cost of interrupting music.
- Recognition hints come from `buildVoiceHints(timeline)`: file names,
  identifiers, code spans, and the last eight messages. The workbench passes a
  stable getter so streaming timeline updates do not re-render the composer.
- Local development needs a WebSocket origin that reaches the manager directly
  (regional origin or `NEXT_PUBLIC_PAX_WS_BASE_URL`). The microphone needs a
  secure context (https or localhost).
- Tests: `src/features/voice/test-fakes.ts` provides a fake socket and
  microphone. Composer tests stub the global `WebSocket` and mock
  `@/features/voice/microphone`.

## Interface languages

The authenticated Console supports English and Simplified Chinese. On desktop
and mobile, open the top-right user menu to find the compact Language section.
Its English and 简体中文 radio items show the current choice with a checkmark;
selecting one switches immediately and closes the menu. The topbar has no
separate language control. `LocaleProvider` restores `pax-console-locale` from
browser localStorage, otherwise chooses the first supported browser language
(all `zh-*` variants use Simplified Chinese).
English is the server and initial hydration snapshot. Storage failures must not
prevent an in-memory switch. Storage events synchronize other tabs.

Language is client-only state owned by `features/i18n/locale-store.ts` (Zustand),
not server data or an account preference. Components call `useI18n().t` with
English source copy and named interpolation values. Dictionaries live under
`features/i18n/messages`; missing entries fall back to English. Subscribe inside
components and include `t` in memo/callback dependencies where used. Translate
interface labels at render time, keeping API enum values, identifiers, paths,
user/agent messages, artifact contents, and raw remote errors unchanged. Never
translate by mutating the DOM or remount the workbench on a language switch.
The public `/overview` and `/zh/overview` routes retain their explicit language.

Run `pnpm typecheck`, `pnpm lint`, and the i18n/component tests. On Node versions
with native Web Storage, run tests with
`NODE_OPTIONS=--no-experimental-webstorage` so jsdom owns browser storage.

## Connection onboarding destination

The connected-agent “Start a conversation” link opens `/?agentId=...`.
Home initializes its composer agent selection from this parameter and retains
the normal session rail. If the agent is unavailable in the inventory, Home
uses its existing default-agent fallback.

Desktop Home session-list collapse uses `useConsoleStore().sessionRailCollapsed`,
independent of global navigation `sidebarCollapsed`. The rail uses an explicit
width in a flex layout; collapsing it frees the chat width and leaves an expand
button in the chat pane. Mobile continues to use its existing drawer controls.
