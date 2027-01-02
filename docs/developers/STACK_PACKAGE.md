# Stack Package

You add a Stack to your workspace by uploading one ZIP file. A ZIP can be one of two things:

| The ZIP holds | Conducktor creates |
|---------------|--------------------|
| Source code, with no `stack.yaml` at its root | A **Build** in its own private Stack (see [Package specification](APP_PACKAGE_SPEC.md)) |
| A `stack.yaml` at its root | A **Stack**, with everything the package describes |

This page specifies the second kind: a **Stack package**. One package carries a whole
Stack: working Assistants with their instructions, expertise, Skills and Flows, the
knowledge they use, the Builds that do the work, and the connectors they need.

## Upload it

In Conducktor, open **Stacks**, choose **New Stack**, then **Import**, pick **ZIP file**,
and choose your package. Conducktor checks `stack.yaml` and the package straight away and
refuses a package that breaks a rule, naming the field, file or folder at fault.

A package with no Builds creates the Stack at once. A package with Builds shows
**Building** while Conducktor builds and launches each one in the background; the Stack
appears once every Build has launched. Either way it is **private to your workspace** and
in **Draft**: you can install it, use it, and later send it for review (see
[Publishing a Stack](PUBLISHING.md)).

The upload is all or nothing. If any Build fails to build or launch, or has not launched
within 60 minutes, no Stack is created, the Builds made for that upload are deleted, and
the upload names the Build at fault.

A package is uploaded from **New Stack** only. A ZIP with `stack.yaml` at its root
uploaded through **Add a Build** on an existing Stack is refused.

An AI assistant connected to Conducktor can send the same ZIP with `send_to_conducktor`
and purpose `build`. It goes through the same checks and import, and the assistant asks
again until the Stack is filed. Sent this way, a package only creates a Stack: a package
whose `slug` your workspace already has is refused, so revise it from **New Stack**.

## Layout

```
freelance-designer.zip
├── stack.yaml                           required: the manifest
├── icon.png                             optional: the Stack's logo (or icon.jpg, icon.webp)
├── demo.mp4                             optional: a short demo the Stack library plays (or demo.webm)
├── specialists/
│   └── brand-strategist/                one folder per Assistant, named by its slug
│       ├── instructions.md              who it is and how it works
│       ├── expertise.md                 optional: deeper method, always in context
│       └── skills/                      optional: procedures it loads when needed
│           └── brand-audit/
│               └── SKILL.md
├── flows/
│   └── weekly-brand-report/             optional: one folder per Flow, named by its key
│       └── instructions.md              or step-1.md, step-2.md ... for a Flow with steps
├── knowledge/
│   └── brand/voice.md                   one file per knowledge document
└── builds/
    └── invoice-api/                     one folder per Build, each a package of its own
        ├── main.py
        └── requirements.txt
```

A ZIP that wraps everything in one top-level folder is accepted, as for a Build, so
`git archive` output and a GitHub "Download ZIP" work as they are. Only `stack.yaml` is
required. Other files at the top level, such as a README or a LICENSE, are allowed and are
not part of the Stack. Every folder is optional: a Stack that only hires existing Conducktor Assistants
needs nothing but the manifest.

### Logo

A Stack shows its `icon` emoji on its card. To show your own logo instead, put one image at
the top level of the package, named `icon.png`, `icon.jpg` (or `icon.jpeg`) or `icon.webp`.

| Rule | Limit |
|------|-------|
| Format | PNG, JPEG or WebP, one still image. SVG, GIF and animated images are refused. |
| Size | Up to 1 MB |
| Dimensions | At least 64 pixels a side, at most 4096. Square works best: a wide logo is shrunk to fit. |

Conducktor checks the file, scans it, and redraws it as a PNG of at most 256 pixels a side,
keeping transparency. Every place that shows the Stack's icon (its card in the Stack
library, the Stacks menu, its details) shows that copy. Keep `icon` set to an emoji as well: it is what text such as a chat title
shows, since a picture can't sit in a line of text. `icon` itself never takes a file path;
a path there is refused with `422`.

A package that ships no logo shows the `icon` emoji. Uploading the package again without the
file takes the logo away. On a Stack already approved for the library, a new logo is part of
the revision and goes live when the revision is approved.

### Demo video

When someone clicks your Stack in the Stack library, the window that opens can play a short
demo above the description. Put one video at the top level of the package, named `demo.mp4`
or `demo.webm`.

| Rule | Limit |
|------|-------|
| Format | MP4 (H.264 video, AAC audio, recommended: it plays in every browser) or WebM. A QuickTime `.mov`, a GIF or any other type is refused, even renamed. |
| Size | Up to 20 MB |
| Length and shape | 15 to 60 seconds works best. Any shape plays: a wide video fills the window's width, and a phone-shaped one is shown at up to 340 pixels tall, never cropped. |

The demo starts on its own, muted and looping, with controls so a viewer can turn the sound
on. It does not start on its own for someone whose device asks for reduced motion. Make it
read without sound: captions or on-screen text carry the story when it plays muted.

Conducktor checks the file is the video type its name says, scans it, and stores it as
uploaded. You never write its address: there is no manifest field for it, and Conducktor sets
it from the file. A package that ships no demo shows no player. Uploading the package again
without the file takes the demo away. On a Stack already approved for the library, a new demo
in an uploaded package is part of the revision and goes live when the revision is approved.

To change only the video, use **Your Stacks** in the developer portal: **Add video**,
**Replace video** or **Remove** on the Stack. The same rules apply. This does not make a new
version and does not wait for review: the new video plays in the Stack library straight away,
and a version you are waiting on keeps it when it is approved. Keep it a fair demo of what the
Stack does; Conducktor can withdraw a library Stack whose video misleads.

`stack.yaml` declares every part of the Stack. The folders hold the long text and the
code. The manifest's sections are specified in [Stack authoring](STACK_AUTHORING.md); this
page specifies the files and how they fit together.

## A complete Assistant

An Assistant you define is called a **specialist**. On install it becomes an Assistant in
the user's workspace, hired and ready to chat, to run its Flows, and to call tools. A
complete specialist is made of these parts:

| Part | What it does | Where it goes |
|------|--------------|---------------|
| Identity | Name, role and description the user sees | `specialists[]` in `stack.yaml` |
| Instructions | Who the Assistant is and how it works. Required. | `specialists/<slug>/instructions.md`, or `instructions` inline |
| Expertise | Deeper method, judgement and every rule it must follow, in context on every turn | `specialists/<slug>/expertise.md`, or `expertise` inline |
| Skills | Step-by-step procedures it loads only when a request needs one | `specialists/<slug>/skills/<skill>/SKILL.md` |
| Flows | Repeatable work the user runs on demand or on a schedule | `custom_flows` in `stack.yaml`, each naming its `specialist`; long instructions in `flows/<key>/instructions.md` |
| Knowledge | Reference documents it looks up in Drive when a task needs them | `knowledge/<path>`, linked by the specialist's `knowledge` list |
| Tools | What it can act with: your Builds' operations and the user's connectors | `apps` and `connectors.required` in `stack.yaml` |

### Identity

```yaml
specialists:
  - slug: brand-strategist                # [a-z0-9-], 3–50, unique in the Stack
    name: Brand Strategist
    role: Brand strategy & positioning    # a short label
    description: |                        # optional, up to 1,000 characters; shown to the user
      Finds your positioning, writes your messaging, and audits your brand.
    level: manager                        # intern | manager | executive (default intern)
    knowledge: [brand/voice.md]           # optional; paths from `knowledge`
```

`level` sets how capable and how autonomous the Assistant is in the installing workspace,
and how it is billed.

### Instructions and expertise

`instructions.md` tells the Assistant who it is, what it is for, and how it should work:
its focus, its tone, what it should always and never do. Write it to the Assistant, in
the second person.

`expertise.md` holds the method behind the work: the frameworks it applies, how it
judges quality, the mistakes it avoids. Expertise is added to the instructions under an
`## Expertise` heading, so both are in context on every turn. Instructions and expertise
together are capped at 64 KB per specialist. Keep them to what the Assistant needs on every
turn, and put longer procedures in Skills.

### Expertise or knowledge

Both hold text the Assistant works from, but they reach it in different ways, so choose by
how the Assistant uses the text.

| | Expertise | Knowledge |
|---|---|---|
| How it reaches the Assistant | Part of its instructions, in context on every turn, with nothing to look up | A document in the workspace's Drive. The Assistant has to search for it and read it when a task calls for it |
| Who can change it | You, by uploading a new version of the Stack | The person who installed the Stack, by editing the document in Drive |
| Size | Instructions and expertise together up to 64 KB | Up to 256 KB per document, 100 documents per Stack |

Put it in **expertise** when the Assistant must follow it on every run: rules, legal limits,
what it may and may not claim, a protocol, a voice, a checklist it applies to everything it
does. If the Assistant does not read it, it gets the work wrong.

Put it in **knowledge** when it is reference the Assistant looks up for some tasks, or a
document the person is meant to edit: a rubric they tune, a template they fill, a list of
sources, a long guide where the Assistant only needs one part at a time. Name each one in
the instructions with when to read it, for example: "Read 'Bid rubric' in Drive before you
score an opportunity; the person edits it, so use what it says now."

Never write "'X' in your knowledge" for a rule the Assistant must follow. It reads as if the
document is already in context, and it is not: if the Assistant skips the lookup, or the
lookup fails, it works without the rule. If people should also be able to read the rules,
keep the document in `knowledge/` as a copy and put the same text in `expertise.md`.

### Skills

A Skill is one procedure: the steps to follow for one kind of task, such as "audit a
brand" or "write a positioning statement". The Assistant does not carry its Skills in
every turn. When a request fits one, the Skill is offered to the Assistant, and it loads
the procedure and follows it. An Assistant can have many Skills without slowing down or
costing more on turns that need none.

Each Skill is a folder under `specialists/<slug>/skills/`, named by the Skill's key
(`[a-z0-9-]`, 3–64 characters), holding one `SKILL.md` that starts with `---` front
matter:

```markdown
---
name: Brand audit
description: Audit a brand's positioning, voice and visual identity against its goals,
  and return a scored report with the three changes that matter most.
---

1. Ask for the brand's website, its goals for the year, and its two closest competitors,
   unless the conversation already has them.
2. Read the brand voice guide in knowledge.
3. ...
```

- `name`: up to 200 characters.
- `description`: what the Skill does and when to use it, up to 1,000 characters. This is
  what the request is matched against, so say plainly which requests it fits.
- The body, after the front matter, is the procedure: Markdown, up to 64 KB.
- Any other front matter key is refused, so a misspelled one fails the upload instead of
  being ignored.

A new or changed Skill becomes available to match requests a few minutes after install,
once Conducktor has indexed it. An update to the Stack refreshes its Skills in place and
retires the ones the new version drops.

Up to 100 Skills per specialist. A Skill belongs to its specialist only; another
Assistant cannot load it.

### Flows

A Flow is repeatable work the user can see, run on demand, or put on a schedule, such as
"Weekly brand report". Declare your own Flows in `custom_flows`, and give each one the
`specialist` that owns it:

```yaml
custom_flows:
  weekly-brand-report:
    name: Weekly brand report
    description: Summarise this week's brand mentions and what to do about them
    specialist: brand-strategist
    # instructions: in flows/weekly-brand-report/instructions.md
    inputs:                              # optional; a JSON Schema object
      type: object
      properties:
        week: { type: string, description: "The week to report on, e.g. 2026-W46" }
    tools: [list_mentions]               # optional; tools the Flow needs
    outputs:
      description: A one-page report
      saves_document: true               # the result is saved to Drive
```

| Field | Required | Meaning |
|-------|----------|---------|
| `name` | ✅ | The Flow's name, up to 255 characters |
| `slug` | — | Up to 128 characters |
| `description` | — | What the Flow does |
| `specialist` | — | The `slug` of one of the package's specialists. The Flow installs on that Assistant. Without it, the Flow installs on Conducktor's own Flows tab. |
| `instructions` | — | What the Assistant does when the Flow runs, inline or in `flows/<key>/instructions.md` (the folder holds only that file). Defaults to the description. A Flow with `steps` has none. |
| `steps` | — | The Flow's steps, run in order, up to 10. See [Flows with steps](#flows-with-steps). A Flow with steps sets no `instructions` or `tools` of its own. |
| `inputs` | — | A JSON Schema object for what the user fills in when they run it |
| `tools` | — | Tool names the Flow needs, including your Builds' operations. A tool the workspace does not have makes the Flow unavailable on install, with the reason. A Flow that lists tools runs with those alone. Without a list, a run has to search for its tools and may search only twice, so list your Builds' operations. Work that needs an optional connector's tools belongs in a step of its own without a list. To keep web search or page reading, add `web_search` or `web_fetch` beside at least one other tool. A GPT model searches and reads with one tool, so for it name both. Without `tools`, the Flow has both. |
| `outputs.description` | — | What it produces |
| `outputs.saves_document` | — | `true` to save the result to Drive |
| `tags` | — | Labels |

#### Flows with steps

A Flow can run as several steps, each done by its own Assistant. A step is done by the
Flow's `specialist` unless it names another `assistant`: one of the package's
specialists, or an Assistant in `roster_required` that the Stack hires on install. A hired
Assistant does its step itself, unattended, with its own grants and at its own autonomy
level, so its step lists no `tools`. A later step reads an earlier step's answer as
`{{step-N.result}}`.

```yaml
custom_flows:
  apply-for-a-grant:
    name: Apply for a grant
    specialist: grant-writer
    inputs: { type: object, properties: { url: { type: string } }, required: [url] }
    steps:
      - title: Write the brief              # instructions in flows/apply-for-a-grant/step-1.md
        tools: [get_profile]
      - title: Fill in the form
        assistant: forms-assistant          # in roster_required
        instructions: "Fill in and submit the form from this brief: {{step-1.result}}"
      - title: Record it
        instructions: "Record what this report says was sent: {{step-2.result}}"
        tools: [record_submission]
```

| Step field | Required | Meaning |
|------------|----------|---------|
| `instructions` | ✅ | What the step's Assistant does, inline or in `flows/<key>/step-N.md` (N from 1). The Flow's `inputs` are read as `{input.<name>}`; put them in the first step. |
| `title` | — | Up to 120 characters. Defaults to the Flow's name and the step's number. |
| `assistant` | — | A specialist's `slug`, or an Assistant in `roster_required`. One the install did not hire makes the Flow unavailable, with the reason. |
| `tools` | — | Tools the step needs, as a Flow's `tools`. Not on a hired Assistant's step. |

Up to 100 Flows per Stack, each at most 64 KB. (`skills` is the older name for
`custom_flows` and is still accepted; a manifest with both is refused.) A Build can also declare scheduled jobs and
webhooks that become Flows (see
[Runtime contract § Scheduled jobs and webhooks](APP_RUNTIME.md#scheduled-jobs-and-webhooks)).

### Tools

Each Build in the package serves HTTP operations, and when it launches in the installing
workspace, each operation becomes a tool on the Stack's connector, which the workspace's
Assistants can call. To give your Assistant something to act with, write a Build, and
describe each operation well in its OpenAPI document: that description is what the
Assistant reads when it decides which tool to call.

List the outside services your Assistants need in `connectors.required`; the installer
connects their own accounts.

These tools stay inside the workspace. An outside AI client (Claude, ChatGPT, your own agent)
reaches them by asking through `ask_conducktor`; a Stack never adds a tool of its own to what
an outside client sees. See [Platform APIs § MCP endpoint](PLATFORM_APIS.md#mcp-endpoint).

## Knowledge

List each document in `stack.yaml` with its `title` and `path`, and put its text in
`knowledge/<path>`:

```yaml
knowledge:
  - title: Brand Voice Guide
    path: brand/voice.md
```

Files are UTF-8 text (Markdown recommended): 256 KB per document and 100 documents per
Stack. A specialist's `knowledge` list links it to the documents it should use.

## Builds

Each folder under `builds/` is a complete Build package, laid out exactly as the
[Package specification](APP_PACKAGE_SPEC.md) describes for a package's root, and listed in
`apps`:

```yaml
apps:
  - path: builds/invoice-api
    name: Invoice API    # optional; the Build's name exactly as written
    id: invoice-api      # the Build's fixed id; keep it the same in every version
    uses_ai: true        # only if this Build calls Claude models
    uses_files: true     # only if this Build reads or saves files in the installer's Drive
    uses_inventory: true # only if this Build reads which assistants the installer runs
    uses_rooms: true     # only if this Build works on the installer's Team Chats
    uses_orders: true    # only if this Build orders printed products for the installer
```

Each folder needs a runtime Conducktor can detect from its files (see
[Package specification § Runtimes](APP_PACKAGE_SPEC.md#runtimes)); a folder with none is
refused, naming it. Conducktor builds and launches each one in your workspace before it
creates the Stack, and the Stack pins the image it built. A `path` entry works only inside
a package. An `apps` entry can instead name a Build you already have by `build_id` (see
[Builds in a Stack](STACK_AUTHORING.md#builds-in-a-stack)).

## Rules

- **Declared once.** Text set both inline in `stack.yaml` and in a file is refused, naming
  both.
- **Nothing orphaned.** A folder under `specialists/` that no specialist names, a folder
  under `flows/` that `custom_flows` does not declare, a `step-N.md` for a step the Flow
  does not have, a file
  under `knowledge/` that no entry names, and a folder under `builds/` that `apps` does
  not list are each refused.
- **Paths.** Relative only: no absolute paths, no `..`, no symbolic links.
- **Size.** The whole package follows the Build upload limits in the
  [Package specification](APP_PACKAGE_SPEC.md): at most 100 MB compressed and 5000 files.
  Up to 20 Builds and 50 specialists per Stack.
- **Rate limit.** The whole package counts as one upload against your workspace's build
  rate limit, however many Builds it holds.
- **No secrets.** Never put a secret, a token or personal data anywhere in the package.
  Settings an installer must provide are declared by your Builds (see
  [Runtime contract § Settings an installer fills](APP_RUNTIME.md#settings-an-installer-fills)).

## Revise

Upload the package again with the **same `slug`** in `stack.yaml`. The Stack is updated in
place and reset to Draft, and installed copies move to it (see
[Stack authoring § How installed copies update](STACK_AUTHORING.md#how-installed-copies-update)). The Builds in
the package are built afresh, and the previous upload's Builds are removed once the
revised Stack is saved. A Stack that is in review cannot be replaced this way.

On a Stack already in the Stack library, the upload is held as a new version for review and
the live version keeps running. Until the new version is decided, your workspace runs both
versions' Builds, so the Connections page shows a card for each. Every card names the Stack,
and the new version's card says where it stands: **New version not sent for review yet**,
**New version waiting for review**, or **New version sent back by review**. Approving the new version
removes the Builds only the old version ran. Installed copies keep running from their own
copy until they update.

A Build whose `apps` entry keeps the same `id` stays the same Build: an installed copy's
Update keeps its connection and points it at the new Build, so Flows and grants that use it
keep working. A Build without an `id`, or whose `id` changed, gets a new connection, and so
does one that another Stack in the same workspace also runs.

## What an installing workspace sees

Your Assistants' know-how is yours. The people who install your Stack use it; they do
not get to read it.

| Part | The installer |
|------|---------------|
| A specialist's name, role and description | Sees them |
| Whether a specialist is isolated (`isolated: true`) | Is told before installing |
| Whether a specialist can add and change files in the Stack's folder (`stack_folder: write`) | Is told before installing, and can change it on the Assistant's page |
| Whether a specialist signs in to websites with the person's saved logins (`uses_saved_logins: true`) | Is told before installing; an update that turns it on waits for their yes |
| The websites its Flows sign in to (`websites`) | Is told before installing, and picks the saved login on the Stack's page; an update that adds one waits for their yes |
| Its instructions and expertise | Never sees them, in the app or through the API |
| Its Skills | Sees which Skill was used; never sees the procedure |
| A Flow | Sees its name, description and inputs, and can run and schedule it |
| Knowledge | Can read it: documents are placed in their Drive |
| A Build | Uses its screen and its tools; it runs from the image built at upload |

Put nothing in knowledge that you do not want the installer to read.

## Before you upload

- [ ] `stack.yaml` is at the root (or inside one top-level folder) and every section is
      valid (see [Stack authoring](STACK_AUTHORING.md)).
- [ ] Each specialist has instructions, and its expertise holds only what it needs on
      every turn.
- [ ] Every rule a specialist must follow on every run is in its expertise, not only in
      knowledge (see [Expertise or knowledge](#expertise-or-knowledge)).
- [ ] Each Skill's `description` says plainly which requests it fits.
- [ ] Each Flow names its `specialist`, and every tool it lists is served by one of your
      Builds or by a connector in `connectors.required`.
- [ ] Each Build that calls Claude models has `uses_ai: true` on its `apps` entry.
- [ ] Each Build that reads or saves the installer's files has `uses_files: true` on its
      `apps` entry. Without it, an installed copy has no Drive access and no folder of its own.
- [ ] Each Build that reads which assistants the installer runs has `uses_inventory: true`
      on its `apps` entry. It starts off in each installing workspace: tell installers, in
      your onboarding, to turn it on on the Stack's page.
- [ ] Each Build that works on the installer's Team Chats has `uses_rooms: true` on its
      `apps` entry, and the Stack ships a specialist to join them: the Team Chats it is a
      member of are the ones the Build and outside agents reach.
- [ ] Each Build that orders printed products has `uses_orders: true` on its `apps` entry,
      and quotes the price to the person before placing an order.
- [ ] Each Build has an `id` on its `apps` entry, the same as in your last upload, so
      installed copies keep its connection when they update.
- [ ] Each Build folder launches on its own as a Build (see
      [Getting started](GETTING_STARTED.md)).
- [ ] Nothing in the package holds a secret, a token or personal data.
