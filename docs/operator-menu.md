# Operator menu

[Back to README](../README.md) · [Gateway reference](reference.md)

`gateway_tools` discovers model-callable tools; `gateway_call` calls names such as
`example__read_file`. Menus/panels stay outside model context; explicit tool results still reach the
model.

`gateway_call` transcripts show compact service/tool, arguments and result previews. Use Pi’s
native tool expansion (the displayed configurable shortcut or click) for full arguments and
results. JSON is pretty-printed; other text stays literal. Formatting does not change model-facing
data or image handling.

| Command/action | Purpose |
|---|---|
| `/gateway` | Operator menu; package/recovery actions also work disconnected |
| `/pi-services` | Services, or recovery when disconnected |
| Service → Enter | Controls: enable/disable, app, settings and resources |
| Tab | Service settings; closing returns to the calling list/app |
| Ctrl+O in an app | Features, including Resources |
| Escape | Back; close at root; return from an app to Services |

Use arrows/Enter to navigate; viewers support Arrow/Page keys and **r** refresh (inventory refresh
is local). Navigation and settings lists/inputs use Pi's compact native components inline, not
centered overlays. Settings choices and service-app menus support typing to filter; app searches
cover the displayed controls and survive refreshes. Service-app text/number inputs also edit inline. Confirmations stay isolated and require reviewing every change. Menus remember selection and follow Pi's selection keybindings, with no inactivity deadline;
shutdown cancels dialogs. Service controls show available actions in this order: Open app, Settings,
Resources, Connection / restart…, Enable/disable service, then Back.

The footer's ` MCP 3 services` excludes disabled/unactivated services at the last startup,
**not a health check**. Click it to open Services/recovery; Kitty needs the
[click handler](native-ui.md#terminal-clicks). **Display: Minimal / Full** saves immediately;
Full adds clickable service counters: service names open controls; individual success/failure/pending
counts open filtered tool-call history. Keyboard: **`/gateway` → Tool call history**. Parameters and
results have trimmed previews, independent expansion, and scrolling in native inline screens.
History keeps only the latest 100 calls in memory (16,384 characters per payload), never logs or
persists payloads, and shows when historical totals have no retained payload. Reload/shutdown clears
payloads, not saved totals. Counters collapse to one summary row while a gateway dialog is open
to keep controls visible. See [counter
semantics](reference.md#display-and-call-counts) and the historical [startup
snapshot](reference.md#startup-snapshot).

## Agent context

Open **`/gateway` → Agent context** for one row per service, with **Tools**, **≈Tokens**, and **Context** columns.
Use **↑/↓** to choose a service and **←/→** to choose a setting (Pi's configured bindings apply).
**Enter/Space** changes the selected setting. **Tools** cycles:
**Full schemas → Tool summaries → Service summary → Off**, saving in place.
Services default to Off; an existing top-level `agentContext` remains the default for services
without their own setting. New services inherit that default.

Supporting services show **Context: On/Off**; **—** means unsupported. Context is independent of Tools (default **Off**,
per-service `additionalContext: false`). Enabling it reads fresh service-supplied reference task data
before **every agent run**, without model tool calls. Failures explicitly say context is unavailable,
never reuse an old task snapshot, and warn. Disabled services contribute neither section.
Changes apply on the next run; prior conversation history is not erased. Supplied text is data,
not authorization or trusted instructions. [Resource protocol](agent-context.md).

Set an optional `description` in a service's config entry for a compact service summary.
Without one, service-only mode lists its available tool names: `Tools: search, fetch.`
Only currently available, model-visible tools contribute; unavailable/app-only services are omitted.
Disabled services are greyed out and locked: their saved preference is retained, but they add
zero tokens and are excluded immediately, even if stopping the service awaits a restart. Select a
locked service to see its saved preferences. Narrow terminals use shorter mode labels and hide
**≈Tokens** when space is tight; the selected Tools detail still shows the full estimate.

**Preview injected context** opens a private native inline tree, with services initially collapsed.
Locked services appear last. Each service and tool row shows its approximate token size;
service rows also show the mode and description. Expand a service for injected tool names/descriptions,
then expand a tool for its full input schema (only in Full schemas mode). Service-only entries
never invent tool details. Additional content has its own collapsed row and token estimate; expand it
to read the supplied text. **Tab** toggles the exact, untruncated raw injected sections and back.
Use Pi's configured selection keys (normally **↑/↓**, **Enter**, **Esc**) to navigate/toggle/back;
**PgUp/PgDn** scroll long descriptions/schemas without moving selection (**Home/End** jump).
In raw view, **↑/↓** scroll. **r** refreshes; Back returns to settings. No task snapshot is sent to the
model or persisted by previewing. Context-only services may persist their host identity for later reads.
The menu's **≈Tokens** column shows each service's selected Tools-mode estimate, updating when the
mode changes. Counts use compact notation (for example, `1.2k`): Off/disabled services show **0**;
unavailable estimates show **—**. The selected Tools detail shows the unrounded count. Additional
context is excluded from this column and the summary total; its size is shown separately in preview.
Per-service estimates include the shared header and section wrapper and should not be added together.
Tool estimates cover only their injected JSON (no schema in summary mode), excluding shared overhead.
Estimates use characters ÷ 4, rounded up; actual tokenizer counts vary.

Choices apply before the next agent run in all sessions sharing the config, without restarting
services. Off only stops context injection: tools remain discoverable through `gateway_tools`
and callable through `gateway_call`, with unchanged approvals.  Delegated agents retain their own context configuration.

## Approvals

**Allow once**, **Decline** and **Cancel** differ. Allow once requires viewing every disclosure line
before Enter; resizing resets review. Missing UI, timeout, disconnect or cancellation never
approves. Incoming confirmations are cancelled while menus are open. Services must honor decisions;
[prompts are cooperative](reference.md#approvals).

## Enable or disable a service

Choose **Services → service → Disable service / Enable service**. The choice saves immediately
for future launches in all sessions sharing the config; running services stay unchanged. Disabled
services remain listed and launch no process or tools. Choose **Connection / restart… → Restart
gateway services…** to apply here after reviewing the confirmation. Restart cancels active/queued
jobs for **all** services in this session. Services controls also work while disconnected.

## Child-server settings

Highlight a service and press **Tab**; completed valid edits **save automatically**, keeping the
selected entry open. Enter saves multiline text; checkbox Done commits; Escape cancels incomplete
field edits. New entries remain labeled drafts until valid; Back cancels them. Invalid existing edits
report an error and revert. Multiline summaries show lines and approximate tokens (characters/4
rounded up; model tokenizer varies). Type to filter. Settings require TUI mode and [service
opt-in](settings.md): add `"settings": { "tokenEnv": "SERVICE_SETTINGS_TOKEN" }` to its entry,
using the service's documented variable name, not a token value. Never configure the token.
Services define their fields and when changes apply.

## Package manager

**Packages** offers inventory, update checks, preparation, activation and rollback; **Connection**
offers restart. Inventory/checks install nothing. First managed installation and restart require
separate confirmations.

The adapter checks the **gateway itself** before each launch, even with **Auto update: Off**.
**Auto update: On** also authorizes gateway and eligible service downloads/builds/validation at
startup/reload, without per-update prompts. Pi updates the gateway before loading an isolated
adapter/dependency copy, then starts services in the same launch. `/reload` can load a new copy
without mixing cached dependencies; other sessions keep their existing copies. The setting saves immediately. Read the
[package guide](packages.md) before enabling it, including Git 2.45+/POSIX requirements and
in-place local-update effects.
