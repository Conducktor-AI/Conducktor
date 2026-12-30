# Build and Deploy

A Build goes from source to running service in two steps: you bring the source in, and
Conducktor launches it. Both happen in Conducktor itself; there is no API key or token to
set up. [Getting started](GETTING_STARTED.md) walks through a worked example.

## Get the source in

| Source | Where |
|--------|-------|
| A ZIP file | **Stacks**, then **New Stack**, then **Import**, then **ZIP file** |
| A GitHub repository | **Stacks**, then **New Stack**, then **Import**, then **GitHub** |
| A Hugging Face Space | **Stacks**, then **New Stack**, then **Import**, then **Hugging Face**, and give the Space as `owner/name` |
| A folder in Drive | In Drive's **Builds** collection, open a top-level folder's menu and choose **Build**. Nothing is copied: the folder you edit becomes the Build's source |
| Builder | Describe what you want in Conducktor; Builder writes the code with you |

Every source is checked against the [Package specification](APP_PACKAGE_SPEC.md). Each new
Build gets its own private Stack. To add a Build to a Stack you already have instead, open
that Stack in **Stacks** and add the Build from there.

A ZIP with `stack.yaml` at its root is a [Stack package](STACK_PACKAGE.md), not a single
Build.

## Launch

A Build whose source passes the checks launches by itself: Conducktor builds the container
image, starts it, and registers the Build's OpenAPI operations as tools on its Stack's
connector. The Build's page shows **Launching…**, then its live link, or **Launch failed**
with the reason and **Retry**. Common reasons:

| Reason | What to do |
|--------|------------|
| No runtime can be detected | Match one of the [runtimes](APP_PACKAGE_SPEC.md#runtimes); Conducktor also tries to work out how to build it |
| The source is too large | The message names the file; remove it or keep it out of the package |
| The `Dockerfile`'s `EXPOSE` or build secrets are not valid | See [The `dockerfile` runtime](APP_PACKAGE_SPEC.md#the-dockerfile-runtime) |
| The workspace reached a spending limit | Raise the limit, or wait for it to reset |
| The image build or the start failed | The message says why |

After you upload a new version, launch it again from the Build's page.

## Configure

Open the Build's page from its Stack in **Stacks**.

- **Config & Secrets** (on the **Hosted** tab) holds the settings and secrets the running
  Build receives as environment variables, applied at its next launch. A secret cannot be
  read back once saved. See
  [Runtime contract § Your own config and secrets](APP_RUNTIME.md#your-own-config-and-secrets).
- **Always on** keeps the Build running while it is idle. It takes effect at the next
  launch, and the Build's compute is billed while it is idle.

## Operate the running Build

The **Hosted** tab of the Build's page shows the running Build's health and usage, with
**Stop** (scale to zero), **Start** (scale back up) and **Restart**. A Build that is not
always on is stopped when idle and started again when it is next called.
