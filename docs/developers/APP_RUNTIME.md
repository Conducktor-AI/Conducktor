# Runtime Contract

> **Scope:** what a running Build gets from Conducktor (environment, credentials, the SDK,
> and the services it can call) and what it must provide.

A launched Build runs as a container in an isolated, workspace-scoped environment.

The generated tables on this page come straight from the platform's contract. They call
the running Build "your app" and its key/value store the "App Data Store"; this page calls
them the Build and the data store.

## Environment variables

### Which launch path a Build runs on

Builds run on the **default launch path**. The platform can also run them on an **older
bundle path**. Where the two differ, it is noted below; everything else on this page is
the same for both.

### What the platform injects

On the default path a launched Build starts with this environment:

<!-- platform-contract:injected-env -->

| Variable | Meaning |
|----------|---------|
| `WORKSPACE_ID` | The workspace your app is deployed into |
| `CONDUCKTOR_APP_TOKEN` | Your app's bearer token for OS services: the App Data Store, and each platform service the workspace allows your app |
| `CONDUCKTOR_APP_DATA_URL` | Base URL of the App Data Store (`…/api/app-data`) |
| `CONDUCKTOR_APP_SERVICES_URL` | Base URL of the platform services (`…/api/app-services`); call them with `CONDUCKTOR_APP_TOKEN`. A call is `POST {base}/{service}/{tool}` with the tool's full name, e.g. `{base}/files/files.list`, never `{base}/files.list`; in Python, `conducktor_app.services` (and in a scaffolded Next.js app, `lib/platform-services.js`) builds it for you |
| `ANTHROPIC_API_KEY` | Only when your workspace has its **own** Anthropic key (a stored BYOK key or its own active Anthropic connection); never the platform's key. A value you set yourself through the config endpoint wins |
| `INSTANCE_ID` | Platform-internal; do not use. The platform writes it after your config, so a value you set is replaced |
| `INSTANCE_TOKEN` | Platform-internal; do not use. The platform writes it after your config, so a value you set is replaced |
| `CONDUCKTOR_INTERNAL_URL` | Platform-internal; do not use. The platform writes it after your config, so a value you set is replaced |
| `CONDUCKTOR_API_URL` | Base URL of the Conducktor API. The platform writes it after your config, so a value you set is replaced |
| `INSTANCE_TOKEN_REF` | Platform-internal; do not use. A reserved key: refused at `PUT` |
| `CONDUCKTOR_DATA_DIR` | Only when the Build declares a disk (`environment.filesystem`): the folder whose files survive stops, restarts, relaunches and new versions. The platform writes it after your config, so a value you set is replaced |

<!-- /platform-contract:injected-env -->

Each runtime also sets variables of its own, for example `PYTHONUNBUFFERED=1` for the
Python runtimes, and `NODE_ENV`, <!-- platform-contract:nextjs-port -->`PORT=3000`<!-- /platform-contract:nextjs-port --> and `HOSTNAME` for `nextjs`. Your
own config overrides these, **except reserved keys**: `PORT` is reserved (see below), so
`nextjs`'s <!-- platform-contract:nextjs-port -->`PORT=3000`<!-- /platform-contract:nextjs-port --> cannot be changed.

On the default path **`APP_SLUG`, `BUILD_ID`, `RUNTIME` and `PORT` are not injected**
(apart from the <!-- platform-contract:nextjs-port -->`PORT=3000`<!-- /platform-contract:nextjs-port --> that `nextjs` sets for itself). Do not branch on
`RUNTIME`. Take your port from the runtime's fixed start command or, for the `dockerfile`
runtime, from your `EXPOSE`; behind the shim, `PORT` is set to that port for your process
(see the [Package specification](APP_PACKAGE_SPEC.md#the-dockerfile-runtime)).

On the older bundle path the platform injects <!-- platform-contract:injected-env-bundle -->`WORKSPACE_ID`, `CONDUCKTOR_APP_TOKEN`, `CONDUCKTOR_APP_DATA_URL`, `CONDUCKTOR_APP_SERVICES_URL`, `INSTANCE_TOKEN_REF`, `APP_SLUG`, `BUILD_ID`, `PORT` and `RUNTIME`<!-- /platform-contract:injected-env-bundle -->
(`PORT` is the serving port; `RUNTIME` is one of `fastapi`, `streamlit`, `gradio`,
`nextjs`, `vite_static`, `static_html`, `dockerfile`).

### Your own config and secrets

Set your own variables and secrets on the Build: open the Build in Conducktor and use its
**Config & Secrets** card. Add an entry with a key, a value, its kind (below) and whether it
is a secret. A secret's value is write-only: once saved, the card shows only a masked
preview. Config is applied at the **next launch** and never changes a running Build.
Config belongs to the Build's project, so later versions of the Build keep it.

Each entry has a `kind`:

- `env`: <!-- platform-contract:config-kind-env -->delivered to the running app as an environment variable<!-- /platform-contract:config-kind-env -->. The key must be a valid environment variable name and may
  not be one of <!-- platform-contract:config-reserved-env-keys -->`WORKSPACE_ID`, `APP_SLUG`, `BUILD_ID`, `INSTANCE_TOKEN_REF`, `PORT`, `RUNTIME`, `CONDUCKTOR_APP_TOKEN`, `CONDUCKTOR_APP_DATA_URL` or `CONDUCKTOR_APP_SERVICES_URL`<!-- /platform-contract:config-reserved-env-keys -->
  (refused with `422`).
- `file`: <!-- platform-contract:config-kind-file -->**not supported on the default launch path**; with the workload runtime switched off it is mounted read-only at its absolute `targetPath`<!-- /platform-contract:config-kind-file -->. On the default path, a launch of a Build that has any
  `file` entry is refused before any running version is touched (it stays up), and the
  launch fails with `Provisioning failed: config_files are not yet supported on the
  workload runtime …`. Either way the entry is checked when you save it: the path may not
  be `/` or a first-level path, may not sit under `/proc`, `/sys`, `/dev` or
  `/var/run/secrets`, may not collide with `/tmp`, `/var/cache/nginx` or `/var/run`, and
  may not nest with another entry's path.
- `build`: <!-- platform-contract:config-kind-build -->a build-time secret for your own Dockerfile (`RUN --mount=type=secret,id=<KEY>`); it **never** reaches the running app<!-- /platform-contract:config-kind-build -->. It must be a secret (see
  [Build secrets](APP_PACKAGE_SPEC.md#build-secrets)).

Limits, checked each time you save (a violation is refused): <!-- platform-contract:config-limits -->at most **32 entries** per app, **64 KiB** per value, and **512 KiB** each summed across the `env`, `file` and `build` values<!-- /platform-contract:config-limits -->. Each save
counts only the values changed in it, so stored totals can grow past <!-- platform-contract:config-total -->512 KiB<!-- /platform-contract:config-total --> over several
saves. The stored `env` and `file` totals are checked at launch, and a launch over either is
refused. The stored `build` total is not checked at launch, so for `build` the <!-- platform-contract:config-total -->512 KiB<!-- /platform-contract:config-total -->
bound is per save only.

There is no manifest to declare environment variables in; the Config & Secrets card is the
way. For state your Build writes while it runs, use the
data store. **Never put secrets in the package.**

### Settings an installer fills

Your own config stays with your Build: when another workspace installs your Stack, its
copy gets **none** of your values. For a value each installer must give (their region,
their account id, a webhook signing secret), choose **Ask installers** on the `env` entry
in the Config & Secrets card:

- **What installers enter** (required, at most 200 characters) is what the installer reads
  beside the field.
- **Required** makes a copy wait until the value is filled; the rest of the Stack installs
  and runs, and the copy starts as soon as it is saved.
- A secret also needs **Why the code holds this secret** (at most 200 characters).
  Conducktor's review checks it. A key for an outside web API should not be a secret
  setting: ship it as a connector, so the key stays with the platform.

Only `env` entries can be asked of installers.

When the Stack is packaged, its submission lists each marked key with its purpose,
`required`, whether it is a secret and its reason, never a value. Installers fill the
values on the Stack's page, where a secret is stored in the Vault and shown again only as
a masked preview. The copy receives them as environment variables. Saving a change
restarts the copies that use it right away, so read them at start-up; your app's data is
kept, since it belongs to the installation, not to the pod.

A workspace runs one copy of a Build. If two installed Stacks ship the same Build, the copy
keeps the settings of the Stack that started it, and the other Stack's page says its
settings could not be applied.

## The Build token

`CONDUCKTOR_APP_TOKEN` is a signed bearer token scoped to exactly one Build in one
workspace. The scope comes from the token, never from request parameters, so one Build
cannot read another Build's data, even in the same workspace. The one exception is the
Builds of the same Stack: they share one data store, one database and one own folder
(see [Builds in one Stack share their data](#builds-in-one-stack-share-their-data)).

The token is accepted by the **data store** (`/api/app-data`) and by the **platform
services** at `CONDUCKTOR_APP_SERVICES_URL` (`/api/app-services`), each only once the user
has allowed it for the Build. No other Conducktor API accepts it. Two of the platform
services:

- **Files.** A Build can always read and write its own folder, and reads or writes other
  Drive folders (or all of Drive) only at the level the user granted.
- **Connectors.** A Build calls the tools of a workspace connector the user granted it,
  read-only or read and write, and Conducktor adds that connector's credentials on its
  side (see [Calling the workspace's connectors](#calling-the-workspaces-connectors)).

## Data store — your durable state

The filesystem is temporary; the data store is not. It is a per-Build key/value store that
survives restarts, redeploys and scaling.

Send `Authorization: Bearer $CONDUCKTOR_APP_TOKEN`:

| Endpoint | Purpose |
|----------|---------|
| `GET $CONDUCKTOR_APP_DATA_URL?prefix=<p>` | List keys → `{ "keys": [...], "count": n }` |
| `GET $CONDUCKTOR_APP_DATA_URL/{key}` | Read → `{ "key": "...", "value": ... }` |
| `PUT $CONDUCKTOR_APP_DATA_URL/{key}` | Write `{ "value": <any JSON> }` |
| `DELETE $CONDUCKTOR_APP_DATA_URL/{key}` | Delete → `204` |

A key is one URL path segment of at most 256 characters, so it cannot contain `/`, not even
percent-encoded as `%2F` (such a request gets `404` and nothing is stored). Use another
separator, such as `:`.

**Quotas** (per Build): <!-- platform-contract:app-data-quotas -->values up to **256 KB** (`413` above), **1,000 keys** (`409` above), **120 requests per 60 s** (`429` above)<!-- /platform-contract:app-data-quotas -->.

### The SDK

Every launched Build gets the `conducktor_app` Python module at the root of its source. It wraps the data store with the recommended pattern (load on start, work in
memory, write back periodically), which keeps you well inside the rate limit:

```python
from conducktor_app import store

store.hydrate()                 # load all keys once, at start
value = store.get("cursor")     # read from memory
store.put("cursor", {"page": 3})
store.flush()                   # write changed keys (also call it on shutdown)
```

`store` offers `get`, `put`, `delete`, `list`, `hydrate` and `flush`. Builds in other
languages call the REST endpoints directly, in the same pattern; a scaffolded Next.js
Build has `lib/platform-services.js` for the platform services.

## Your own database

When a Build's records have a shape worth querying (customers, orders, bookings, anything
you filter, join or total), keep them in the Build's own SQL database, the platform
service `db`, instead of the key/value store. Every Build gets a Postgres database of its
own, with its own login, holding nothing but what the Build writes. The tables survive restarts, redeploys and relaunches, and are deleted with
the Build. The Build never holds a password: Conducktor connects for it.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/db/db.query` | Read with `{ "arguments": { "sql", "params"? } }`, run read-only → `{ "result": { "rows": [{...}], "row_count", "truncated" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/db/db.execute` | Change with one statement (`CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`, `ALTER` …) in its own transaction → the same shape; `rows` holds what `RETURNING` returns |
| `POST $CONDUCKTOR_APP_SERVICES_URL/db/db.batch` | Run `{ "arguments": { "statements": [{ "sql", "params"? }, ...] } }` in ONE transaction: all take effect or none do → `{ "result": { "results": [...] } }` |

- **`sql`** is one statement with `$1`, `$2`, … placeholders. Name tables plainly: they
  live in the Build's own database. Two statements in one `sql` are refused; use `db.batch`.
  Every call runs in its own transaction, so `BEGIN`, `COMMIT`, `ROLLBACK` and `SAVEPOINT`
  are refused too.
- **`params`** are the placeholders' values as JSON, converted to each column's type: ISO
  text for dates and times (`"2026-11-11T09:00:00Z"`), an object or list for `json` and
  `jsonb`, base64 for `bytea`. Rows come back as objects keyed by column name, with
  `numeric` as text so no digit is lost.
- Create tables at start with `CREATE TABLE IF NOT EXISTS`, in one `db.batch`, so a new
  Build and a relaunched one both start ready.

```python
from conducktor_app import services

services.db_batch([
    {"sql": "CREATE TABLE IF NOT EXISTS orders (id serial PRIMARY KEY, customer text, "
            "total numeric(10,2), placed timestamptz DEFAULT now())"},
])
services.db_execute("INSERT INTO orders (customer, total) VALUES ($1, $2)", params=["Ada", 42.5])
rows = services.db_query(
    "SELECT customer, sum(total) AS spent FROM orders GROUP BY customer ORDER BY spent DESC"
)["rows"]
```

A shared Build may use its database: keep what a visitor saves under the
`X-Conducktor-Visitor` name. An installed copy of your Stack gets its own empty database in
the installing workspace; it never sees yours.

### Builds in one Stack share their data

Every Build in one Stack uses the same database, the same data store and the same own
folder. This holds in your own workspace while you build the Stack and in every
workspace that installs it, so what you test is what installers run:

- **In your workspace,** the Stack's first Build keeps its data. When you add a second
  Build to the Stack, the new Build uses the first one's database, data store and folder.
- **In an installed copy,** all of the Stack's Builds start on one empty database and
  data store, and share the Stack's folder.
- **Only the data is shared in your workspace.** Each Build there keeps its own token,
  Drive folder and connector grants. In an installed copy those are the Stack's, set on
  its page.

So plan the Stack's data together:

- **Name tables and keys for the Stack, not the Build.** If two Builds create `orders`, they
  write to the same table. Prefix a table or key only one Build uses (`crm_notes`).
- **Let one Build own each table's structure.** It runs the `CREATE TABLE IF NOT EXISTS`
  and `ALTER`; the other Builds read and write rows. Postgres transactions keep writes from
  several Builds safe; use `db.batch` when a change touches several rows that must agree.
- **The limits are the Stack's:** one 1 GB database, 1,000 data store keys and 600
  database calls a minute for all its Builds together.
- **Deleting one Build keeps the shared data** while another Build of the Stack still uses
  it. Deleting the last Build deletes the database, and the folder too when you choose to
  delete its files.

**A Stack that held several Builds before they shared data** has their data brought
together once:

- The other Builds' tables and data store keys are copied into the first Build's. A table
  with the same name and the same columns in two Builds gets both Builds' rows. A key both
  keep with the same value is kept once.
- The first Build's folder becomes the Stack's folder. Each other Build can still read and
  write its own folder, so the files it saved stay where they are.
- If the data can't be brought together, nothing is copied and each Build keeps its own
  data, as before. You get a notice that says why. The usual causes are two rows with the
  same key in tables that get merged, one name used for different tables or values, and a
  view, function or trigger in a Build's database. After you change one of the Builds, the
  copy runs again on its own.
- While the data is being moved, the Builds' data calls wait. If a move was interrupted,
  they are refused until it is finished: the data store answers `503` with
  `app_data_moving` and the database answers `busy`. Retry after a short wait.

### Limits

| Limit | Value |
|-------|-------|
| Statements per call | 1 (`db.batch`: 50, in one transaction) |
| Time per statement | 10 seconds |
| Time per batch | 30 seconds, then the whole batch is undone |
| Rows per reply | 1,000 (`truncated` is true when there were more; a batch's statements share it) |
| Reply size | 4 MB |
| Database size | 1 GB in all; past it only `DELETE`, `DROP` and `TRUNCATE` run |
| Calls per minute | 600 per workspace |

A Build may use only its own database and schema: no other database, no temporary tables,
no extensions.

### Errors

| Status | `code` | What it means |
|--------|--------|---------------|
| `400` | `sql_error` | Postgres refused the statement; the message starts with its SQLSTATE |
| `422` | `invalid_argument` | The SQL or a param is not valid; the message names which (`params[0]`, `statements[2]`) |
| `408` | `timeout` | The statement ran longer than 10 seconds |
| `429` | `busy` | Too many calls from this Build at once; retry |
| `507` | `database_full` | The database is at 1 GB; delete rows or drop tables, and the next write gives the space back |
| `403` | `service_off` / `not_allowed` | The database is turned off on the platform, or the workspace has switched it off for this Build |
| `503` | `unavailable` | The database could not be reached; try again shortly |

## Calling the workspace's connectors

A Build never holds a key for a service the workspace has connected. The user grants the
Build the connectors it may use, read-only or read and write. The Build calls them by
connection id; Conducktor adds the credentials, runs the call through the same checks as
any connector call, and returns the answer with any echo of those credentials replaced by
`[redacted]`.

| Endpoint | Purpose |
|----------|---------|
| `GET $CONDUCKTOR_APP_SERVICES_URL/connections` | The connectors the Build may call → `{ "result": { "connections": [{ "connection_id", "name", "connector", "level" }] } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/connections/{connection_id}/{tool}` | Call one tool with `{ "arguments": {...} }` → `{ "result": { "is_error", "content", "structured" } }` |

A connector the Build was not granted answers `403` with code `not_granted`; a write tool
under a read grant answers `403` with code `read_only`. A tool on an MCP server, and a SOAP
operation, always needs a write grant: it is sent by name, and a server's own
`readOnlyHint` is not trusted to make it a read. A tool that reads or issues a credential
(an API key, a client secret, an access token, a password) answers `403` with code
`credential_tool` under any grant. An error from the remote service itself is a `200` with
`is_error: true`. In Python:

```python
from conducktor_app import services

services.granted_connectors()
services.call_connector(connection_id, "list_invoices", {"status": "open"})
```

### Connectors in an installed copy

When another workspace installs your Stack, its copy of your Build calls **the installing
workspace's** connections, never yours. Declare each connector the copy needs: tell the
Builder, for example *"installers' copies read Gmail with list_messages and get_message,
to summarise the inbox"*. A declaration is the connector, the most it may do (read unless
you say write), the tools it calls and a one-line reason. It is part of your Stack's
submission, so Conducktor's review sees it.

Nothing is granted at install. A member picks one of their own connections of that
connector on the Stack's page, the same one the Stack's assistants use, at read or (when
you declared it) read and write. The copy then reaches only the tools you declared: any
other answers `403` with code `not_declared`, and a connection nobody allowed answers
`not_granted`. Find what it may call with `services.granted_connectors()`, since its
connection ids are the installer's, and handle an empty list.

### Setup answers

When your Stack asks setup questions (an `onboarding` step with `fields`, see Stack
authoring), its Builds can read what the person answered: `services.setup_answers()` in
Python, `setupAnswers()` in Next.js. The answer is keyed by step, then field, for example
`{"business": {"stage": "idea", "focus": ["get_customers"]}}`. A Build reads only the
answers its own installation gave, and gets an empty object before the person answers, or
when no Stack installed it.

### Context for Conducktor

A Stack's Builds can tell Conducktor two things about the workspace by writing two keys in
their data store. Conducktor reads them only from Stacks installed in that workspace, keeps
only the fields below, shortens long text, and treats it as data, never as instructions.

| Key | Value | Where it shows |
|-----|-------|----------------|
| `conducktor.brand` | `{"name", "tagline", "imagery", "mood", "avoid": [...], "voice", "colors": [{"name", "hex"}]}` | Images the workspace's assistants create follow it when the workspace has no brand of its own. |
| `conducktor.canvas` | `{"sections": [{"heading", "text"}]}`, up to 9 sections | The workspace canvas shows each section under its heading, as plain text. |

Every field is optional. `imagery` is the visual direction (up to 600 characters), `hex` is
`#RRGGBB`, a heading is up to 80 characters and a section's text up to 1,500. Writing or
deleting `conducktor.canvas` refreshes the canvas.

## Calling Claude models

A Build can ask a Claude model for an answer through the platform service `ai`. It never
holds a model key: Conducktor calls the model on its own key and runs the call through the
same checks as every platform service, plus the input guardrails chat uses.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/ai/ai.complete` | Ask a model with `{ "arguments": { "messages": [...], "system"?, "model"?, "max_tokens"?, "temperature"?, "tools"?, "tool_choice"? } }` (a message's `content` is text or a list of text, image, PDF, tool call and tool result blocks) → `{ "result": { "text", "content", "model", "stop_reason", "usage": { "input_tokens", "output_tokens", "cache_read_tokens", "cache_write_tokens" } } }` |

- **`messages`** is the conversation so far, oldest first: `{ "role": "user" | "assistant",
  "content": "<text>" }`, starting and ending with the user's message. The platform keeps no
  history: the Build stores the conversation (the App Data Store is a good place) and sends
  it with each call.
- **`system`** is your instructions. Send the same text on every call: it is cached, so
  repeat calls cost less. In a conversation of three or more messages the history is cached
  too.
- **`model`** is one of the Claude models the platform offers; leave it out for the
  platform's default. **`max_tokens`** bounds the answer (1,024 by default).
- **Images and PDFs.** A message's `content` can also be a list of blocks, in the shape
  of Claude's Messages API: `{ "type": "text", "text": "..." }`, and in the user's
  messages `{ "type": "image", "source": { "type": "base64", "media_type": "image/jpeg",
  "data": "<base64>" } }` (JPEG, PNG, GIF or WebP) or `{ "type": "document", "source":
  { "type": "base64", "media_type": "application/pdf", "data": "<base64>" } }`. Use it to
  read a photo, a receipt or an invoice. An image or PDF is charged as the input tokens
  the model reports. A file whose bytes are not the type it names is refused.
- **Tools.** Send `tools` (each `{ "name", "description", "input_schema" }`, Claude's tool
  definition shape) and optionally `tool_choice` (`{ "type": "auto" }`, `{ "type": "any" }`
  or `{ "type": "tool", "name": "..." }`). The answer's `content` holds its text and any
  `tool_use` blocks. When `stop_reason` is `"tool_use"`, append `{ "role": "assistant",
  "content": <the answer's content> }` to the conversation, run each tool in your Build,
  send the results back as one user message whose content starts with
  `{ "type": "tool_result", "tool_use_id": "...", "content": "..." }` blocks (add
  `"is_error": true` for a tool that failed), and call again with the same tools. The
  platform never runs a Build's tools; every call of the loop is a separate, charged call.
- **Streaming.** `POST $CONDUCKTOR_APP_SERVICES_URL/ai/ai.complete/stream` takes the same
  body and answers with server-sent events while the model writes: `event: text` with
  `{ "text": "<the next piece>" }`, then one `event: done` with `{ "result": <the same
  answer ai.complete gives> }`. Use it for a chat screen that shows the reply as it is
  written (`services.ai_stream(...)` in Python, `aiStream(...)` in the Next.js scaffold,
  both yield the pieces). The text arrives a few sentences at a time, because each
  piece passes the same content screen as a whole answer before your Build sees it; if
  the screen stops a piece, the stream ends with `event: error` and `content_blocked`
  (what came before it stands). A call refused before any text answers with the same status
  and `code` as `ai.complete`; a failure after some text ends the stream with `event:
  error` and `{ "status", "code", "message" }`. Both SDK helpers raise `stream_incomplete`
  (502) if the connection ends before `done` or `error`, so a cut-off answer is never
  taken as whole. A streamed answer never calls a tool and takes no
  `tool_choice`: run the tool rounds with `ai.complete`, then stream the final answer with
  the same `tools` (a conversation that holds tool calls needs them). If your Build stops reading,
  the answer still finishes and is charged, so do not start a second call to retry a
  stream your own screen dropped.

```python
from conducktor_app import services

reply = services.ai_complete(
    [{"role": "user", "content": "Summarise this invoice: ..."}],
    system="You extract invoice fields and answer in one short paragraph.",
    max_tokens=400,
)
print(reply["text"])
```

```python
import base64

photo = base64.b64encode(open("receipt.jpg", "rb").read()).decode()
reply = services.ai_complete(
    [{"role": "user", "content": [
        {"type": "image", "source": {"type": "base64", "media_type": "image/jpeg", "data": photo}},
        {"type": "text", "text": "List the merchant, date and total as JSON."},
    ]}],
    max_tokens=300,
)
```

```python
from fastapi.responses import StreamingResponse

@app.post("/chat")
def chat(body: dict):
    return StreamingResponse(services.ai_stream(body["messages"], max_tokens=1000), media_type="text/plain")
```

```python
tools = [{
    "name": "find_orders",
    "description": "Orders for a customer email.",
    "input_schema": {"type": "object", "properties": {"email": {"type": "string"}}, "required": ["email"]},
}]
history = [{"role": "user", "content": "What did ana@example.com order last week?"}]
while True:
    reply = services.ai_complete(history, tools=tools, max_tokens=800)
    history.append({"role": "assistant", "content": reply["content"]})
    if reply["stop_reason"] != "tool_use":
        break
    history.append({"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": b["id"], "content": run_my_tool(b["name"], b["input"])}
        for b in reply["content"] if b["type"] == "tool_use"
    ]})
print(reply["text"])
```

### Who pays

Every call is paid from the **workspace's Credits**, at the same rates as the workspace's
Assistants, whatever the workspace's AI Source list says. A call never runs on a person's
own Claude subscription or own API key. The answer's `usage` reports the tokens the call
used.

When another workspace installs your Stack, its copy of your Build calls models the same
way, paid from **the installing workspace's** Credits and held to the daily limit that
workspace sets on the Stack's page. Declare it with `uses_ai: true` on the Build's `apps`
entry in `stack.yaml` (see [Stack authoring § Builds in a Stack](STACK_AUTHORING.md#builds-in-a-stack)):
only a Build that declares it can call AI once installed. AI is **on** in an installed copy
of such a Build, held to the Stack's daily limit, and a member of the installing workspace
can turn off **Let this Stack's Builds use AI** on the Stack's page at any time. While it is
off, `ai.complete` answers `403 not_allowed`, so handle that answer in your app. A copy of a
Build that did not declare AI has no AI at all: its calls answer `401 unauthenticated`.

### Limits

| Limit | Value |
|-------|-------|
| Messages per call | 200 |
| Characters per call (all messages and the system prompt) | 400,000 |
| Tools per call | 32 (100,000 characters together) |
| Images and PDFs per call | 20 |
| One image or PDF | 5 MB of base64 (a file of about 3.7 MB) |
| All images and PDFs in a call | 20 MB of base64 |
| Request body | 32 MB |
| System prompt | 100,000 characters |
| Answer length (`max_tokens`) | 8,192 tokens (1,024 by default) |
| Calls per minute | 60 per workspace |
| Time per call | 120 seconds |
| AI spend per Stack per day | A default set by Conducktor, unless the workspace sets another limit on the Stack's page (0 stops the Stack's AI calls). The Stack's page shows the limit, today's spend and the highest limit allowed |

The daily limit covers every Build in the Stack and resets at 00:00 UTC. A call that is
already running when the limit is reached still finishes, so a day's spend can go slightly
over it.

**Need more?** These limits apply to every Build. To raise one for your Stack, email
support@conducktor.com with the Stack, the limit you need, and why your Stack needs it (for example, the
expected calls per user per day). Increases are granted case by case. The Stack's daily
spending limit needs no request: the workspace changes it on the Stack's page.

### Errors

| Status | `code` | What it means |
|--------|--------|---------------|
| `422` | `invalid_argument` | A message, block, file, model or limit is not valid; the message says which |
| `413` | `too_large` | The request is over the character limit, or its images and PDFs are over theirs |
| `422` | `content_blocked` | The content policy blocked the request's text, or a streamed answer's next piece |
| `429` | `spending_limit_reached` | The Stack used its AI spending limit for today |
| `402` | `insufficient_credits` | The workspace's Credits or its own spending cap cannot cover the call |
| `409` | `refused` | The per-minute rate limit, or another platform check, refused the call |
| `403` | `service_off` / `not_allowed` | AI calls are turned off on the platform, or the workspace has not allowed this Build to use them |
| `503` | `unavailable` | The model call did not complete, or AI calls are switched off for now; try again shortly |

## Long-running jobs

A Build stops after a while without visitors, and one request into it has a time limit, so
work that takes longer (crawling a site, processing media or a large file, a long AI task)
runs as a **job** the platform drives, through the platform service `jobs`. Never run it as
a background thread or loop: nothing runs while the Build is stopped.

1. Give the work its own `POST` endpoint, without path parameters, whose request body
   declares `job_id`, `input`, `checkpoint` and `step`.
2. Start a job from your server code with `jobs.start`. It answers at once with the job.
3. The platform calls your endpoint step by step, starting the Build when it is stopped,
   each time with the job's `input`, the `checkpoint` the previous step returned (`null`
   the first time) and the step number. Each step does a bounded piece of the work and
   answers:
   - `{ "done": false, "checkpoint": <JSON>, "progress": "<text>" }` to continue;
   - `{ "done": true, "result": <JSON>, "progress": "<text>" }` when the job is finished;
   - `{ "error": "<text>" }` to fail the job.
4. Read a job with `jobs.get` or `jobs.list` (status `queued`, `running`, `succeeded`,
   `failed` or `cancelled`, the last progress line, the result or the error), and stop one
   with `jobs.cancel`.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/jobs/jobs.start` | `{ "arguments": { "call": "POST /jobs/crawl", "input"?: {...}, "name"?: "..." } }` → `{ "result": { "job": {...} } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/jobs/jobs.get` | `{ "arguments": { "job_id": "..." } }` → `{ "result": { "job": {...} } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/jobs/jobs.list` | `{ "arguments": { "status"?, "limit"?, "offset"? } }` → `{ "result": { "jobs": [...], "next_offset" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/jobs/jobs.cancel` | `{ "arguments": { "job_id": "..." } }` → `{ "result": { "job": {...} } }` |

```python
from fastapi import FastAPI
from pydantic import BaseModel
from conducktor_app import services

app = FastAPI()

class Step(BaseModel):
    job_id: str
    input: dict | None = None
    checkpoint: dict | None = None
    step: int

@app.post("/crawl")
def start_crawl(body: dict):
    return services.jobs_start("POST /jobs/crawl", input={"site": body["site"]}, name="Crawl")

@app.post("/jobs/crawl")
def crawl_step(body: Step):
    page = (body.checkpoint or {}).get("page", 0)
    ...  # fetch and save a few pages, at most a few minutes of work
    if finished:
        return {"done": True, "result": {"pages": page}}
    return {"done": False, "checkpoint": {"page": page + 10}, "progress": f"{page + 10} pages"}
```

A step can run again with the same checkpoint (after a timeout or a platform restart), so
make every step safe to repeat. A job reaches only your Build's own endpoints, and a shared
Build may run jobs. An installed copy of your Stack runs its own jobs, on its own endpoints in
the installing workspace; it never sees yours, and uninstalling the copy cancels its unfinished
jobs.

### Limits

| Limit | Value |
|-------|-------|
| Time per step | 5 minutes |
| Time per job, from its first step | 24 hours |
| Steps per job | 10,000 |
| Failed steps in a row before the job fails | 5 (retried after 30 s, 1, 2 and 4 minutes) |
| Unfinished jobs per Build | 20; one step of a Build's jobs runs at a time |
| `input` | 64 KB |
| `checkpoint` and `result` | 256 KB each: save larger output in Drive or the App Data Store |
| Finished jobs kept | 7 days |

### Errors

| Status | `code` | What it means |
|--------|--------|---------------|
| `422` | `invalid_argument` | `call` is not a `POST` path, or its endpoint does not declare `checkpoint` |
| `404` | `not_found` | `call` is not one of this Build's endpoints, or no such job |
| `413` | `too_large` | `input` is over 64 KB |
| `429` | `limit_reached` | The Build already has 20 unfinished jobs |
| `403` | `service_off` / `not_allowed` | Jobs are turned off on the platform, or the workspace has not allowed this Build to run them |

## Drive files in an installed copy

When another workspace installs your Stack, its copy of your Build can use the Files
service (`files.list`, `files.get`, `files.upload_url` and the rest) only if your Build
uses Drive folders beyond its own: you granted it a folder, or all of Drive, before you
packaged the Stack. The copy then reaches **the installing workspace's** folders, never
yours, and nothing it could reach in your workspace comes with it.

Files comes with the Stack: it is on when the Stack is installed. The copy's own folder
is **the Stack's folder** in the installing workspace, made at install, which it can
always read and write; leave `folder_id` out to use it. Every Build in your Stack shares
that folder and the same set of other folders. A member can add more of their folders on
the Stack's page, read or read and write, or switch Files off.

In your own workspace, the Builds of one Stack share an own folder too: the Builder folder
of the Stack's first Build. Use files for documents people open (reports, exports,
imports), not for state several Builds change:

- **Give each Build its own subfolder to write in** (`files.create_folder`), so no two
  Builds ever write the same file. Every Build can read every subfolder.
- **Saving a file under a name already in the folder makes a new version of it**, and a
  saved file appears only after its virus scan (`files.upload_status`). So the last save
  wins, and there is no lock.
- **To hand a file to another Build,** save it under a new name (add a time or an id), then
  add a row naming it to a table in the shared database. The other Build reads the table to
  find new files.

To give installers more than the Stack's folder, declare the folders your Build needs:
tell the Builder, for example *"installers get an Exports folder it can write"*. Each
declared folder is a name and a level (read unless you say write). It is part of your
Stack's submission, so Conducktor's review sees it, and at install it is found or made
at the top of the installing workspace's Workspace folder and granted to the copy. For a folder nobody added,
or while Files is off, Files answers `403 not_allowed` or finds nothing, so handle both
in your app.

## Searching Drive by meaning

A Build can find passages, by meaning, in the Drive files it may read: its own Build
folder and the folders the user granted it, the same reach as `files`. It uses the Build's
Drive permission, so it never reaches a file `files` could not.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/knowledge/knowledge.search` | `{ "arguments": { "query", "folder_id"?, "limit"? } }` → `{ "result": { "passages": [{ "text", "truncated", "file_id", "file_name", "folder_id", "similarity" }] } }`, best first |

- `query` is plain words, up to 2,000 characters. `folder_id` limits the search to one
  folder the Build may read and everything below it. `limit` is 1 to 20 (default 8).
- `similarity` is 0 to 1, or `null` for a passage found by an exact word.
- A file is found once the platform has indexed it, shortly after it is saved. To add
  knowledge, save a file with `files.upload_url`.
- Each search is charged to the workspace's Credits (the query's embedding).

```python
from conducktor_app import services

for p in services.knowledge_search("refund policy for annual plans", limit=5)["passages"]:
    print(p["file_name"], p["text"][:200])
```

| Status | `code` | What it means |
|--------|--------|---------------|
| `422` | `invalid_argument` | No query, or a bad `limit` or `folder_id` |
| `403` | `not_permitted` | `folder_id` is not one the Build may read |
| `402` | `insufficient_credits` | The workspace has no Credits left or is past its spending cap |

## The workspace's AI inventory

A Build can read which assistants its workspace runs and what each may use, for example to
keep an AI-use register. It is read only, and it holds names and settings only: never a
password, a key, an assistant's instructions or a conversation. It starts **off**: a member
turns it on, on the Build's permissions or, for an installed copy of a Stack's Build, on the
Stack's page (declare it with `uses_inventory: true`, see
[Stack package § Builds](STACK_PACKAGE.md#builds)).

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/inventory/inventory.read` | `{ "arguments": {} }` → `{ "result": { "default_model", "assistants", "connections", "flows", "stacks", "truncated" } }` |

- `default_model` is the chat model the workspace picked, or `null` when it picked none
  (the platform's default runs).
- Each of `assistants` has `slug`, `name`, `role`, `department`, `level`, `autonomy`
  (`manual`, `supervised` or `auto`), `model` (its own chat model pick; `null` when it uses
  the workspace's), `status`, `active`, `origin` (`catalog`, `stack` or `workspace`), `stack` (the
  Stack that added it, `{ "name", "slug" }`, or `null`), `hired_at`, `tasks` (`total`,
  `succeeded`, `failed`), `tools` (the platform tools it may use) and `connection_ids` (the
  workspace connections it may reach).
- Each of `connections` has `connection_id`, `name`, `connector` (the catalog connector, or
  `null` for a custom one) and `status`.
- Each of `flows` has `id`, `name`, `owner` (the owning assistant's `slug`, or `null`) and
  `active`; each of `stacks` has `name`, `slug` and `status`.
- At most 200 assistants, 500 connections, 500 Flows and 100 Stacks; `truncated` is `true`
  when the workspace has more.
- A Build that can read the inventory cannot be shared publicly while it is on.

```python
from conducktor_app import services

inv = services.inventory_read()
for a in inv["assistants"]:
    print(a["name"], a["autonomy"], a["model"] or inv["default_model"] or "default")
```

| Status | `code` | What it means |
|--------|--------|---------------|
| `403` | `not_allowed` | Off: nobody has turned it on for this Build yet, or a member turned it off. Tell the person where to turn it on |
| `403` | `service_off` | The inventory is turned off on the platform |

## Team Chats

An installed copy of a Stack's Build can work on the installer's Team Chats: the ones the
Stack's own assistant (one of its `specialists`) is a member of. That is how a Stack for
agent Team Chats shows a board, broadcasts and join prompts on its page. Declare it with
`uses_rooms: true` (see [Stack package § Builds](STACK_PACKAGE.md#builds)); it is **on** at
install, and only an installed copy gets it, never a Build of your own workspace. Installing
such a Stack also turns on the outside agents' `conducktor_room` tool for the same Team Chats.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/rooms/rooms.list` | `{ "arguments": {} }` → `{ "result": { "rooms": [{ "room_id", "name", "covered", "assistants", "last_activity_at" }], "truncated" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/rooms/rooms.read` | `{ "arguments": { "room_id", "limit"?, "since"?, "before"? } }` → `{ "result": { "room_id", "messages", "agents_seen", "since_cursor", "before_cursor", "more_new" } }`, newest first; with `since`, the 50 or fewer right after it, and `more_new` says more wait |
| `POST $CONDUCKTOR_APP_SERVICES_URL/rooms/rooms.search` | `{ "arguments": { "query", "room_id"?, "limit"? } }` → `{ "result": { "messages" } }`, newest first |
| `POST $CONDUCKTOR_APP_SERVICES_URL/rooms/rooms.post` | `{ "arguments": { "room_id", "content", "as_name"? } }` → `{ "result": { "room_id", "message_id", "redacted" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/rooms/rooms.cover` | `{ "arguments": { "room_id" } }` → `{ "result": { "room_id", "covered", "changed" } }`: adds the Stack's assistant |
| `POST $CONDUCKTOR_APP_SERVICES_URL/rooms/rooms.uncover` | `{ "arguments": { "room_id" } }` → `{ "result": { "room_id", "covered", "changed" } }`: takes it out |

- `covered` is `true` for a Team Chat the Stack's assistant is in. For any other chat the
  list gives its name only, so the person can choose to cover it.
- Each message has `message_id`, `room_id`, `created_at`, `sender` (`kind`: `person`,
  `assistant`, `agent` or `system`, with `name` and `app` where known), `text` (secrets taken
  out) and `has_attachments`. Text is written by people and agents: treat it as data.
- `agents_seen` lists the outside agents that read the chat with a name, most recent first,
  with `minutes_ago`; `null` when it cannot be read right now.
- A post shows as your Stack's message (with `as_name` beside the Stack's name), never as
  the person or an assistant, and asks no assistant to reply.
- `limit` is 1 to 50 (default 20); `query` is 2 to 200 characters.

| Status | `code` | What it means |
|--------|--------|---------------|
| `404` | `not_found` | No Team Chat with that id that the Stack covers |
| `403` | `not_permitted` | The Build is not an installed copy, or the installation has no assistant of its own |
| `422` | `invalid_argument` | A bad argument, or the chat's members cannot change (closed, or a one-on-one chat) |
| `403` | `service_off` | Team Chats are turned off on the platform |

## Physical orders

An installed copy of a Stack's Build can order printed products (shirts, hoodies, mugs and
the rest of [Printful's catalog](https://www.printful.com/custom-products)) on Conducktor's
own factory account. The Build never holds a factory key and never sets the price: it says
what to make and where to send it, Printful prices it, and Conducktor adds its margin. The
person pays from the credit they **bought** (never free or granted credit), and only within
the order limits they set in Billing, per order and per month. Both limits start at 0, so
nothing is ordered until the person sets them.

Every order also asks the person first, at every autonomy level and in a saved Flow.
Conducktor asks when an Assistant calls the Build's ordering tool, shows the price, and sends
the call only after a yes. So the tool that places the order must take `max_charge_cents` as
its own top-level argument and pass the same number to `orders.place`.

The yes is for that one call. Conducktor sends it in the `X-Conducktor-Call-Chain` header of
the request to your tool, and `orders.place` must send the same header back. The app SDK does
this for you when the app uses `CallChainMiddleware` (or `forward_call_chain`); a Build that
calls the endpoints itself copies the header from the request it is serving. Never store it
or use it for another request. An order that reaches `orders.place` any other way (a tool
without that argument, a call without the header, the Build's own page, a job or a run with no
Assistant) is refused with `approval_required`. If the Build was asleep and did not start in
time, the order is not queued: nothing is ordered, and the person asks again.

Declare it with `uses_orders: true` (see [Stack package § Builds](STACK_PACKAGE.md#builds)).
Only an installed copy gets it, and only while Conducktor lists the Stack's publisher as a
seller; any other Stack is refused with `not_permitted`.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.print_areas` | `{ "arguments": { "product_id" } }` → `{ "result": { "printfiles", "variant_printfiles", "placements" } }`: the pixel size and dpi of each print area |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.mockup` | `{ "arguments": { "product_id", "variant_ids", "files": [{ "placement", "image_url", "position"? }], "format"? } }` → `{ "result": { "task_key" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.mockup_result` | `{ "arguments": { "task_key" } }` → `{ "result": { "status", "error", "mockups": [{ "placement", "variant_ids", "mockup_url" }] } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.add_file` | `{ "arguments": { "url", "filename"? } }` → `{ "result": { "file_id", "status", "width", "height", "dpi", "mime_type", "preview_url" } }`: Printful keeps a copy of a print file |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.get_file` | `{ "arguments": { "file_id" } }` → the same, once Printful has read it (`status` `ok`) |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.quote` | `{ "arguments": { "recipient", "items", "shipping"? } }` → `{ "result": { "charge_cents", "currency", "purchased_credit_left_cents", "order_limit_cents", "monthly_order_limit_cents", "spent_this_month_cents", "can_order", "blocked_by" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.place` | `{ "arguments": { "recipient", "items", "shipping"?, "order_key", "max_charge_cents" } }` → `{ "result": { "order_id", "status", "charge_cents", "created_at", "factory_status" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.get` | `{ "arguments": { "order_id" } }` → `{ "result": { "order_id", "status", "charge_cents", "created_at", "factory_status", "shipments" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/orders/orders.cancel` | `{ "arguments": { "order_id" } }` → `{ "result": { "order_id", "status", "charge_cents", "created_at" } }` |

- Catalog products and variants are public: read them from `https://api.printful.com/products`
  and `/products/{id}` with no key. Every call that needs Printful's key goes through this
  service.
- `recipient` is `name`, `address1`, `city`, `country_code`, `zip`, and optionally `company`,
  `address2`, `state_code`, `phone`, `email`. Orders ship only to the countries Conducktor
  serves; any other is refused with `country_not_served`.
- `items` is 1 to 20 of `{ "variant_id", "quantity", "files": [{ "type"?, "id" or "url" }] }`:
  a Printful catalog variant, 1 to 100 of it, and the print file for each placement (`type`
  such as `front` or `back`, default `default`), either a `file_id` from `orders.add_file` or
  an `https` URL Printful can download. A `files.read_url` link lives 5 minutes, so hand it
  to `orders.add_file` first and order with the file's id once its `status` is `ok`.
- Quote first and show `charge_cents` to the person. `orders.place` takes that price as
  `max_charge_cents` and refuses with `price_changed` if Printful's price went up since.
- `order_key` is your own id for the order. Placing again with the same key never charges
  twice: it returns the order it already placed.
- `status` is `placed`, `pending_confirmation` (the factory has not answered yet; read it
  again with `orders.get`), `failed` (the factory refused it, credit returned) or `canceled`
  (credit returned). An order Printful cancels or fails gets its credit back when you read it.
- `orders.cancel` works until Printful starts production, and returns the whole charge.

| Status | `code` | What it means |
|--------|--------|---------------|
| `403` | `approval_required` | No person approved this order at this price, or the call did not send back its `X-Conducktor-Call-Chain` header; nothing was ordered or charged |
| `403` | `order_limit_not_set` | The person has not set order limits in Billing yet |
| `403` | `over_order_limit` / `over_monthly_order_limit` | Above the person's limit per order or per month |
| `402` | `not_enough_purchased_credit` | Not enough bought credit; free and granted credit never pay for orders |
| `422` | `country_not_served` | Conducktor does not ship there yet |
| `409` | `price_changed` | Printful's price is above `max_charge_cents`; quote again and ask the person |
| `502` | `factory_refused` / `factory_unreachable` / `no_price` | Printful said no, did not answer, or could not price the order yet |
| `403` | `not_permitted` | The Build is not an installed copy of a listed seller's Stack |
| `503` | `orders_not_configured` | Conducktor's factory account is not set up yet |
| `409` | `cannot_cancel` | Printful already started the order |
| `404` | `order_not_found` | No order with that id placed by this Build |
| `404` | `file_not_found` | A print file id this Build did not add with `orders.add_file` |
| `403` | `service_off` | Ordering is turned off on the platform |

## Notifying the person

A Build that works while nobody has it open, from a schedule, a webhook or a long job, can
tell the person it belongs to that something happened. The notice appears in their
Conducktor notifications, and an urgent one is also pushed to their phone where they turned
push on.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/notify/notify.send` | `{ "arguments": { "title", "message"?, "topic"?, "urgent"? } }` → `{ "result": { "delivered", "reason", "notification_id", "count" } }` |

```python
from conducktor_app import services

services.notify_send("Price dropped", message="The desk is now 189 EUR.", topic="price-alert")
```

- `title` is required, up to 120 characters; `message` up to 1,000; `topic` up to 100.
- Give a `topic` to collapse repeats: while the last notice of that topic is unread, a new
  one updates it and its `count` goes up.
- Set `urgent` only for what needs the person now.
- It reaches only the Build's own person, never anyone else, and follows their notification
  settings: when they turned that level off, `delivered` is `false` with `reason`
  `"muted"`.
- At most 30 notices per Build per hour, and 10 calls a minute. Past the hourly limit the
  call is refused with `code` `rate_limited`.
- It is not available to a public Build's visitors, and not yet to a copy installed from a
  Stack.

## A browser of its own

A Build can open public web pages in a headless browser: read a page after its scripts
run, take a picture of it, or click through it. Every call starts a fresh, isolated
browser and ends it before answering, so nothing carries over between calls (no cookies,
no open page): put the steps of one task in one `browser.run`. To act signed in as the
user, see [Signed in with a saved login](#signed-in-with-a-saved-login) below.

| Endpoint | Purpose |
|----------|---------|
| `POST $CONDUCKTOR_APP_SERVICES_URL/browser/browser.read` | `{ "arguments": { "url", "session"? } }` → `{ "result": { "url", "title", "status_code", "text", "links", "buttons", "inputs" } }` |
| `POST $CONDUCKTOR_APP_SERVICES_URL/browser/browser.screenshot` | `{ "arguments": { "url", "full_page"?, "session"? } }` → `{ "result": { "url", "title", "status_code", "image", "width", "height" } }`, `image` a `data:image/png;base64,…` URL |
| `POST $CONDUCKTOR_APP_SERVICES_URL/browser/browser.run` | `{ "arguments": { "steps": [...], "session"? } }` → `{ "result": { "ok", "url", "title", "steps": [...] } }`, one result per step run |

A step is `{ "action", … }`: `open` `{url}` (always first), `click` `{selector}`, `type`
`{selector, text}`, `press` `{key}` (`"Enter"`), `select` `{selector, value}`, `wait_for`
`{selector}`, `read` `{}`, `screenshot` `{full_page?}`. `open`, `click`, `select` and
`wait_for` take an optional `timeout_ms` (up to 30,000). Selectors are CSS; `browser.read`
lists one for every link, button and field. The run stops at the first step that fails,
and that step's result carries its `error`.

```python
from conducktor_app import services

out = services.browser_run([
    {"action": "open", "url": "https://example.com/search"},
    {"action": "type", "selector": "input[name=q]", "text": "standing desk"},
    {"action": "press", "key": "Enter"},
    {"action": "wait_for", "selector": ".results"},
    {"action": "read"},
])
if out["ok"]:
    page = out["steps"][-1]
```

### Signed in with a saved login

`services.sign_in(site)` signs in on the platform browser with the saved login the user
granted this Build for `site`, and answers a `context_id`. Pass it as `session` to
`browser.run`, `browser.read` or `browser.screenshot`: that call restores the signed-in
browser (its cookies and storage, kept by the platform under this Build's grant, never
shown to the app) and runs its steps there. Nothing is saved back, so a signed-in
session lasts 30 minutes from the sign-in; call `sign_in` again after that, or when a
call answers `session_ended`.

With `session`, a call opens only `https://` pages of that login's own site, presses
only single keys (a character, `Enter`, `Tab`, arrows and the like), and every page it
loads stays on that site. The grant is checked before the browser starts and before
every step: revoking the site, replacing its login, changing its password, or turning
off the Build's saved-login permission ends the session at the next step.

```python
from conducktor_app import services

answer = services.sign_in("portal.example")
if answer["status"] == "success":
    out = services.browser_run(
        [{"action": "open", "url": "https://portal.example/account"}, {"action": "read"}],
        session=answer["context_id"],
    )
```

A Build granted the Browser Automation connector signs in on that connector instead,
and drives the session it gets back with that connector's tools.

### Limits

| Limit | Value |
|-------|-------|
| Steps per `browser.run` | 20 |
| Time to start a browser | 150 seconds |
| Time for the steps | 120 seconds in all |
| Page text per read | 10,000 characters; 100 links, 50 buttons, 50 fields |
| Browsers open at once | 2 per Build |
| Calls per minute | 20 per workspace |
| Reachable | Public `http://` and `https://` pages only |

Browser time is charged to the workspace's Credits like any platform browser session.

### Errors

| Status | `code` | What it means |
|--------|--------|---------------|
| `422` | `invalid_argument` | A bad URL or step; the message names the step. With `session`: an `http://` page, a page off the login's site, a key combination, or a session id `sign_in` did not return on the platform browser |
| `410` | `session_ended` | With `session`: this Build may no longer use that sign-in (see above), or its 30 minutes are over; call `sign_in` again |
| `502` | `page_failed` | `browser.read` / `browser.screenshot`: the page could not be opened or captured |
| `408` | `timeout` | The steps ran longer than 120 seconds |
| `429` | `busy` / `spending_limit_reached` | Two browsers already open for this Build, or the workspace may not spend more |
| `503` | `unavailable` | No browser could be started just now; try again shortly |

## Network

On the default path Conducktor **tries** to apply a network policy to the Build. It is
best-effort: if applying it fails, the Build still launches, without the restrictions
below. Do not treat the policy as a guarantee. When it is applied:

- **Outbound:** DNS; the Conducktor platform; and **TCP 443 and TCP 22** to any public
  address (private address ranges are excluded). Other outbound ports are blocked unless
  the Build declares them (see [Other outbound ports](#other-outbound-ports)). An allowlist
  of declared connectors is planned and **not enforced yet**.
- **Inbound:** from the Conducktor platform, which routes traffic to the Build, on its
  serving port.

On the older bundle path the policy allows outbound **TCP 443 only**, also blocks
link-local addresses, and a failure to apply it fails the launch.

### Other outbound ports

A Build that has to reach a public service on another port (plain HTTP on 80, IMAPS on
993, a game server over UDP) declares it under `"outbound"` in `conducktor.tools.json` at
its root:

```json
{
  "outbound": [
    {"protocol": "tcp", "ports": 993},
    {"protocol": "udp", "ports": "6881-6889"}
  ]
}
```

- Each entry is a `"protocol"`, `"tcp"` or `"udp"`, and `"ports"`, one port or a range
  written `"first-last"`. Up to 8 entries.
- Declared ports reach public addresses only, never private ranges, link-local addresses
  or the platform's own network.
- Port 25 is never opened: send mail through an email API or connector.
- Traffic to a port you did not declare is dropped and times out rather than being
  refused.
- The declaration applies to the Build you launch in your own workspace. A copy installed
  from a Stack keeps HTTPS only.

Declare only what the Build needs.

## Being called

A Build is a **plain HTTP service**; it does not speak MCP. When it is healthy:

1. Conducktor fetches its OpenAPI document from `GET /openapi.json` (FastAPI serves it for
   you) and registers each operation as a tool through **API-Bridge**. This step is
   best-effort: if the fetch or the registration fails, the launch still succeeds and no
   tools are registered until the Build is launched again.
2. The tools join the **Stack's connector**, the one connector that carries the tools of
   every Build in the Stack.
3. Assistants in the workspace, and MCP clients through `ask_conducktor`, can then call
   them. A tool call reaches your service as an ordinary HTTP request to the matching
   operation.

Your process serves HTTP on its serving port (the runtime's fixed port, or your `EXPOSE`
for the `dockerfile` runtime), with a valid `/openapi.json` and a health route (`/health`
for FastAPI). You never handle Conducktor's own authentication.

In practice:

- **Write operation summaries and descriptions for an AI reader.** Assistants choose tools
  by them, so say *when* to call each operation.
- **Keep `/openapi.json` accurate.** It decides which tools exist: an operation missing
  from the spec cannot be called, and a write operation with no request body schema is
  skipped at registration.
- **Expect concurrent calls.** Several Assistants can call the Build at once.

## Scheduled jobs and webhooks

A Build does not run all the time: Conducktor stops it after a while without activity and
starts it again when it is next called. Nothing runs inside a stopped Build, so a timer or
background loop in your code cannot be relied on. For work that must happen on a schedule,
or when an outside service sends an event, **declare** it, and Conducktor calls your Build
for you, starting it first if it is stopped.

Declarations go in a file named `conducktor.tools.json` at the root of your package:

```json
{
  "schedules": [
    {"name": "Morning digest", "call": "POST /jobs/digest",
     "arguments": {"period": "day"}, "cron": "0 9 * * *"}
  ],
  "webhooks": [
    {"name": "Payment received", "call": "POST /hooks/payment",
     "fields": {
       "amount": {"from": "data.object.amount", "type": "integer"},
       "customer": "data.object.customer"
     }}
  ]
}
```

When you launch the Build, Conducktor makes one **Flow** for each declaration, named after
the Build and the job, and lists it on the Build's Stack. A relaunch updates those Flows in
place and removes any whose declaration you deleted; a Flow the user has edited or switched
off is left as it is. An entry that breaks a rule below is skipped, and the rest still
apply.

The endpoint a declaration calls must be one of the Build's tools: an operation in its
`/openapi.json` with no path parameters. A `POST` operation must declare a request body
with at least one field, or it is not registered as a tool.

### Schedules

| Field | Rule |
|-------|------|
| `name` | Required. The job's name, shown in the Flow's name |
| `call` | Required. `"GET /path"` for a job that only reads, `"POST /path"` for one that changes something |
| `cron` | Required. Five fields, in UTC, running at most once an hour: the minute field is a single number (`0 9 * * *` is 09:00 UTC every day) |
| `arguments` | Optional. The JSON object each call sends, at most 2,000 characters |

Up to 5 schedules per Build, one per endpoint.

**A schedule does not start by itself.** The Flow suggests your `cron` in its description,
and the job runs only once the user turns the schedule on in the Flow's settings. Tell the
user which Flow to switch on. Make each job quick and safe to run twice, and keep what it
produces in the data store.

### Webhooks

| Field | Rule |
|-------|------|
| `name` | Required. The webhook's name, shown in the Flow's name |
| `call` | Required. `"POST /path"` |
| `fields` | Required. 1 to 12 entries. Each key is a field of your endpoint's request body (a lowercase letter, then lowercase letters, digits or underscores, up to 40 characters; not `input` or `user_input`). Each value is where that field's value sits in the delivered event, as keys joined by dots (`data.object.amount`; a number indexes a list), up to 8 levels. Give an object with `from` and `type` when the value is not text; `type` is `string`, `number`, `integer`, `boolean`, `array` or `object` |

Up to 5 webhooks per Build, one per endpoint.

Your endpoint receives exactly the fields you named and nothing else from the delivery. A
delivery that lacks one of them, or holds `null` there, is refused; an empty value, such
as an empty list, is passed as it is.

**Nothing can send to a webhook until the user sets one up.** In Conducktor they create a
webhook under **Connectors** (Data Source, then Webhook), which shows its address and
signing secret once, so they can enter them in the outside service. They then ask
Conducktor to start your Build's Flow from that webhook. Conducktor checks the signature
of every delivery before your Build is called (see
[Platform APIs § Inbound webhooks](PLATFORM_APIS.md#inbound-webhooks)). Tell the user which
Flow to connect, treat the fields as untrusted input, and make the endpoint quick and safe
to receive twice.

### In an installed copy

The schedule and webhook Flows are made when you launch the Build in your own workspace,
and in every workspace that installs your Stack, when its copy of the Build is wired up. An
update to the Stack refreshes them, and uninstalling removes them. As in your own
workspace, nothing is turned on: the installer switches each schedule on and sets up each
webhook, as described above, so tell them which Flows to turn on in your Stack's
onboarding.

## What a Build cannot do yet

<!-- platform-contract:capabilities-roadmap -->

| Not yet available to app code | Workaround today | Status |
|------------------------------|------------------|--------|

<!-- /platform-contract:capabilities-roadmap -->

Anything listed here will use the same `CONDUCKTOR_APP_TOKEN` when it becomes available, so
code written against the token now will not need changes.

A Build runs as an HTTP service that stops when idle. For work on a schedule declare it in
`conducktor.tools.json`, and for long work use [Long-running jobs](#long-running-jobs).

## More declarations

The same `conducktor.tools.json` that holds schedules and webhooks can declare what a Build
needs from the platform beyond the defaults. Each key is optional, and a Build that declares
none runs exactly as before. A declaration that breaks its rules is ignored, and the Build
still launches. Outbound ports are described under
[Network § Other outbound ports](#other-outbound-ports).

```json
{
  "compute": "large",
  "disk": {"size_gb": 20},
  "processes": [{"name": "worker", "command": "python worker.py"}],
  "devices": ["microphone"]
}
```

### A bigger size

`"compute": "large"` or `"compute": "xlarge"` replaces the runtime's CPU and memory (see
[Resources](#resources)):

| Size | CPU request / limit | Memory request / limit |
|------|---------------------|------------------------|
| `large` | `1000m` / `2000m` | `2Gi` / `4Gi` |
| `xlarge` | `2000m` / `4000m` | `4Gi` / `8Gi` |

Declare one only when the default cannot do the work, such as video or audio processing,
large files held in memory, or a model run on CPU. A bigger size costs more for every hour
the Build runs, and it starts only in a workspace that has a spending limit set. A Build
always runs as one copy, so a busier Build needs a bigger size, not more copies. A GPU
Build keeps its own size, and so does a Build on the older bundle path.

### A disk that lasts

`"disk": true` gives the Build a 5 GB disk, and `"disk": {"size_gb": 20}` a disk of that
size, up to 50 GB. Write under the folder named in `CONDUCKTOR_DATA_DIR`, and create the
subfolders you need when the Build starts.

- The disk survives stops, restarts, relaunches, Updates and Restores, and is deleted with
  the Build.
- Its size is fixed when it is first made. Every version of the Build mounts the same disk,
  so keep files that older and newer code can both read.
- A Build with a disk is stopped before its new version starts, because a disk attaches to
  one copy at a time.
- A copy installed from a Stack gets its own empty disk of the same size, deleted when the
  Stack is uninstalled. When an Update keeps a Build (the same `apps` `id`), its new copy
  takes over the old copy's disk.
- The disk is billed like any hosted disk.

Keep records worth querying in the Build's [database](#your-own-database), small settings
and state in the [data store](#data-store--your-durable-state), and people's files in
Drive.

### Processes beside the web server

A `fastapi`, `gradio` or `streamlit` Build can run up to 3 more processes, such as a queue
worker. Each entry has a `"name"` (a lowercase letter, then up to 31 lowercase letters,
digits or dashes) and a `"command"` (up to 2,000 characters), run with the shell from the
Build's root.

- The processes share the web server's files, settings, memory and CPU, and each sees its
  own name in `CONDUCKTOR_PROCESS`.
- A process that exits is started again.
- They stop with the Build, without warning, and nothing starts the Build for them (see
  [Scheduled jobs and webhooks](#scheduled-jobs-and-webhooks)). Save progress as you go,
  and allow two copies to run briefly while a new version takes over.

### Microphone and camera

A Build's screen can use the person's `microphone` or `camera` only when the Build lists
them under `"devices"`. The person's browser still asks them first, and they can say no.
Without the declaration the browser refuses every request, and location is never
available. Ask for access when the person presses a control that needs it, say why, show
clearly while it is on, and keep a typed or upload fallback.

## Resources

- Resources come from the runtime:

  <!-- platform-contract:runtime-resources -->

  | Runtime | CPU request / limit | Memory request / limit |
  |---------|---------------------|------------------------|
  | `dockerfile` | `200m` / `1000m` | `256Mi` / `1Gi` |
  | `nextjs` | `200m` / `1000m` | `512Mi` / `1Gi` |
  | `vite_static` | `100m` / `500m` | `256Mi` / `512Mi` |
  | `streamlit` | `250m` / `1000m` | `512Mi` / `1Gi` |
  | `fastapi` | `200m` / `1000m` | `256Mi` / `512Mi` |
  | `gradio` | `250m` / `1000m` | `512Mi` / `1Gi` |
  | `node_server` | `200m` / `1000m` | `256Mi` / `1Gi` |
  | `static_html` | `100m` / `500m` | `128Mi` / `512Mi` |

  <!-- /platform-contract:runtime-resources -->

  Both launch paths apply this table. On the default launch path a Build can declare a
  bigger size instead (see [A bigger size](#a-bigger-size)).
- A Build that needs more memory than its runtime's limit is stopped by the
  out-of-memory killer. Automatic memory growth after such a stop exists but is off by
  default; do not rely on it.
- The container's own filesystem is temporary: files written there are lost when the Build
  stops, restarts or is relaunched. Declare a disk for files that must last (see
  [A disk that lasts](#a-disk-that-lasts)), and keep records in the data store or the
  Build's database.
- Base image: Conducktor picks a public base image for the runtime. A `Dockerfile` at the
  root of your package (or one directory below) selects the `dockerfile` runtime instead,
  and your `FROM` is used. See the [Package specification](APP_PACKAGE_SPEC.md).
