# Publishing a Stack

Any Stack you add to your workspace is yours to use there, with no review. To make one
available to every Conducktor workspace, send it to Conducktor for review from the
developer portal. If it passes, Conducktor adds it to the Stack library as a **third-party
Stack**.

Anyone with a Conducktor account can send a Stack for review. There is no application
step.

## What you can send

You can send a Stack you uploaded as a [Stack package](STACK_PACKAGE.md): a ZIP with
`stack.yaml` at its root (see [Stack authoring](STACK_AUTHORING.md)). Its Builds travel
with it through the manifest's `apps` section.

A Stack that Builder made for a project stays in its workspace and cannot be sent. To
publish code you built with Builder, list its Build in a manifest of your own.

A Stack whose `stack.yaml` says `private: true` stays in your workspace and cannot be sent
either. Remove the line and upload again to make it sendable.

## Before you send it

- [ ] The Stack uploads and installs cleanly into a workspace, and does what its
      `description` says.
- [ ] `name`, `tagline` and `description` tell a stranger what the Stack is for.
- [ ] Each specialist's `instructions` describe one clear job.
- [ ] `connectors.required` lists every connector the Stack needs, and nothing more.
- [ ] Each Build declares the connectors and Drive folders its installed copies use, and
      the most each may do (see
      [Runtime contract § Connectors in an installed copy](APP_RUNTIME.md#connectors-in-an-installed-copy)
      and [Drive files in an installed copy](APP_RUNTIME.md#drive-files-in-an-installed-copy)).
- [ ] Each setting an installer must fill says what installers enter, and each secret
      setting why the code holds it (see [Settings an installer fills](APP_RUNTIME.md#settings-an-installer-fills)).
- [ ] A Build that calls models handles `403 not_allowed`: AI is off in an installed copy
      until the installing workspace turns it on (see [Who pays](APP_RUNTIME.md#who-pays)).
- [ ] Nothing in the manifest or the package holds a secret, a token or personal data.

## Send it for review

1. Sign in to the developer portal at <https://app.conducktor.com/developers/stacks>. It
   lists the Stacks you added to your workspace.
2. Choose **Send for review** on the Stack.

Each Stack shows where it stands:

| Status | What it means | What you can do |
|--------|---------------|-----------------|
| **Draft** | In your workspace only | Send it for review |
| **In review** | Waiting for Conducktor's review | Wait. Sending again changes nothing |
| **Changes requested** | The review found something to change; the portal shows the note | Fix it, upload the package again with the same `slug`, then **Send for review again** |
| **In the Stack library** | Every workspace can install it | Upload a new version (see [Change a published Stack](#change-a-published-stack)) |
| **New version ready** | A new version of a library Stack, not sent yet; the library version is unchanged | Send the new version for review |
| **New version in review** | Waiting for Conducktor's review; the library version is unchanged | Wait |
| **New version: changes requested** | The review sent the new version back with a note | Fix it, upload again, then send the new version again |

## What the review looks at

Conducktor reviews what the Stack does, what it asks permission for (its connectors,
folders and settings, and why), and how it uses models.

A Stack never adds a tool of its own to what AI clients such as Claude and ChatGPT see
when they connect to Conducktor. Its Builds' operations are tools inside the workspace,
and those clients reach them through `ask_conducktor`, like any other request. A Stack
whose description or setup promises those clients a tool of its own is sent back.

## In the Stack library

Once the Stack passes, Conducktor's team adds it to the Stack library. It stays a third-party
Stack: your workspace remains its owner, and it never receives the permissions of
Conducktor's own Stacks. Every workspace can then install it and use it on the web, in
Conducktor's mobile apps, and from AI clients such as Claude and ChatGPT through
Conducktor.

When you send a Stack for review, Conducktor keeps its own copy of what it reviews: each
Build's image stays in Conducktor's registry, and Conducktor stores the source files that
image was built from. Workspaces that installed your Stack keep running exactly what was
reviewed, even if you later change or delete those Builds in your own workspace.

Conducktor can withdraw a Stack from the Stack library, for example one whose listing
misleads. A withdrawn Stack goes back to **Draft** in your workspace.

## Change a published Stack

Upload the new package with the **same `slug`**. Conducktor holds it as a new version and
the version in the Stack library keeps running everywhere. Send the new version for
review from the developer portal. When Conducktor approves it, it replaces the library
version.

Installed copies then move to the new version by themselves, unless the move needs the
person who installed it. It waits for them, and their Stack page says why, when the new
version removes something their own Flows might use, needs a connector they have not
connected, lets a specialist sign in with their saved logins, gives a Build a new copy that
starts without its files, or is the first update of that install. What the person
changed on their copy (an Assistant's instructions, an edited Flow or knowledge document)
is kept. See [Stack authoring § Revise](STACK_AUTHORING.md#revise) for what a new version
can and cannot change on a copy already installed.

While a Stack, or a new version of it, is in review, uploading its package again is
refused. Upload again after the decision.

If you delete your Conducktor account, your published Stacks are transferred to
Conducktor and retired: they leave the Stack library, the workspaces that installed them are
given 30 days' notice, and the Stacks are then removed.

## Pricing and payouts

How published Stacks are priced and how developers are paid is described at
<https://www.conducktor.com/developers>.

## Help

- Building and publishing Stacks: **developers@conducktor.com**
- If the portal says developer access is off for your account, contact the same address.
