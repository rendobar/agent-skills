---
name: rendobar-mcp
description: "Use this skill when the Rendobar MCP tools (list_job_types, submit_job, get_job) are connected and the user wants media work done in the conversation: trim, convert, compress, resize or crop video and audio, probe a file's metadata, burn or animate captions, render a video from a JSON timeline (compose), run an FFmpeg command, or generate, edit and upscale images. It covers which tool to call in what order, how to get the user's files in, how to show results, what costs money, and how to debug a failed job. For writing code that calls the Rendobar API from an app, use the rendobar skill instead."
license: MIT
metadata:
  author: rendobar
  version: "1.5.0"
  source: https://github.com/rendobar/agent-skills
  homepage: https://rendobar.com
---

# Rendobar through MCP

Rendobar runs media jobs on its own servers and returns hosted output links.
You drive it with the connected tools. The user signs in once with OAuth, so
there is no API key to ask for.

Tools register per account and grant, so check your tool list. Tools and
fields marked **(new)** are rolling out and may be missing from your tool list
or reply. Skip them when they are.

## The loop

1. `list_job_types` to see the live job types. Pick the type that fits. Never
   name a type or parameter from memory: if the list does not have it, it does
   not exist.
2. `list_job_types { type: "<type>" }` for that type's full parameters. Copy
   the shape of the type's example payload, from this reply or the list.
3. `submit_job { type, inputs, params, idempotencyKey }`. `inputs` is
   required: pass `{}` when the media URL sits inside `params.command`, as it
   does for `ffmpeg`.
4. `get_job { jobId, wait: true }`. It blocks up to 45 seconds. If the job is
   still running, call it again with the same id.
5. Show the result (see below).

Shortcuts: `probe_media { command: "<url>" }` reads codec, resolution,
duration, fps and audio layout. It starts a probe job, so finish it with
`get_job { jobId, wait: true }` and read `output.data`. `list_jobs` finds
earlier jobs. `cancel_job` stops one the user no longer wants.

**Never resubmit a job to check on it.** Each submit is a new paid job. A job
that is still `waiting`, `dispatched` or `running` after a wait is normal. Call
`get_job` again.

Pass an `idempotencyKey` on every `submit_job`: a new random key per
operation, such as `trim-<uuid>`. A fixed key would hand back an old job on the
next run. If you retry a submit after a timeout or a dropped connection, send
the same payload with the same key and Rendobar returns the first job instead
of billing a second. A changed payload needs a new key.

## Getting files in

Every media input is a URL. Pick the first route that works:

| The file is | Pass |
|---|---|
| At a public URL | The URL as the input value |
| An output of an earlier `ffmpeg` job | `{ "job": "job_..." }` (works for `ffmpeg` inputs only) |
| An output of any other earlier job | The `output.file.url` from a fresh `get_job` call |
| An uploaded Rendobar asset | Its content URL, or `asset://<asset_id>`. A bare asset id fails |
| In the user's connected bucket | `storage://<id>/<path>`, ids from `list_storage` |
| Small text (subtitles, a concat list) | `{ "content": "..." }` |
| On a disk you can reach with a shell | Upload it, below |
| Attached in chat, no shell | Upload page, below |

**Upload with a shell.** Call `upload_media { files: [{ filename, size }] }`.
Each entry in the result's `files` carries a presigned URL. Run
`curl -sS -X PUT --upload-file <path> '<url>'`, then
`complete_upload { assetId }`. Large files come back as multipart: follow the
`howTo` block in the result and pass `parts` to `complete_upload`. Use the
asset's content URL as the job input.

**Upload without a shell.** Call `upload_media` with no files. Send the user
the `pageUrl` and ask them to upload there. Then call
`get_upload { sessionId, wait: true }`, with `sessionId` from `session.id` in
the `upload_media` result, until the asset is ready, and use its
content URL. A file attached in chat does not reach Rendobar by itself, so the
user picks it again on that page.

**(new)** `list_assets` lists the user's uploaded files (filter by `kind` or
`status`), and `get_asset` reads one. Reuse an existing asset rather than
uploading the same file twice. `delete_asset` removes one for good. Call it
only when the user asks.

## Showing the result

A complete job's `get_job` reply carries:

- `output.file.url`: the download link. **It expires about 1 hour after
  you fetch it.** Give it to the user and say so. Need it later? Call
  `get_job` again for a fresh link.
- `outputExpiresAt`: when Rendobar deletes the stored file (plan driven).
  This is the file's life, not the link's.
- `output.data`: structured results for jobs that return data, such as a probe.
- `webUrl` **(new)**: the job's dashboard page. It does not expire, and only a
  signed-in member of the user's workspace can open it. Give it alongside the
  download link.
- An inline image: a video poster frame, and **(new)** the output itself for
  small image results. Look at it and tell the user what you see.

You cannot watch a video. A `complete` status proves the job ran, not that the
output is right. When correctness matters, run `probe_media` on
`output.file.url` and check duration, stream count and dimensions against what
the user asked for.

## Cost

Jobs bill the user's Rendobar balance.

- Call `get_account` before a long render, a high resolution job, or several
  jobs in a row. It shows the balance and plan limits.
- Smoke test on something short. A 5 second clip proves the same thing as a
  2 hour one for a fraction of the price.
  `https://cdn.rendobar.com/assets/examples/sample.mp4` is a public 5 second
  sample.
- `validate_compose` is free. It quotes a compose render's price as
  `{ perMinuteUsd, minSeconds }` before you spend anything.
- `dryRun` on `compress.target` is not a free estimate. It predicts size,
  quality and cost without delivering a file, but it still runs every probe
  encode the search needs and bills for them. It saves only the final encode.
- Do not resubmit to retry a job that is still running. See the loop.

## Compose: rendering video from a timeline

1. `list_job_types { type: "compose" }`. **(new)** If the reply lists
   `sections`, call it again with `guide: true` for the editing guide, then with
   `section: "<name>"` for each part of the timeline you need. Fetch only what
   you use. On a server without sections, the first call returns the whole
   schema.
2. For one effect's parameters, ranges and defaults:
   `list_job_types { type: "compose", effect: "<effect>" }`.
3. Write the params, then call `validate_compose { params }`. Fix every
   problem it reports until `valid` is `true`. Read `warnings` too: they render,
   but not as written.
4. Tell the user the price from `price` if the render is long. Then
   `submit_job { type: "compose", inputs: {}, params, idempotencyKey }` with the
   params exactly as validated.

A video above the user's plan comes back with a problem at `["output"]` whose
`upgradeTo` names the plan that renders it (`null` means enterprise only).
Tell the user. Do not retry.

## FFmpeg jobs

Write the command as you would locally. Put the media URL right after `-i`, or
name an input key from `inputs` as a filename. Patterns, chaining and limits:
[references/ffmpeg.md](references/ffmpeg.md).

## When a job fails

`get_job` returns `status: "failed"` with an `error` object carrying `code`,
`message`, `detail` and `retryable`.

1. Read `error.detail` first. It holds the real stderr from the tool that
   failed.
2. **(new)** `get_job_logs` with the job's id returns the full run log. Use it
   when `detail` is cut short or names no cause.
3. Resubmit only when `retryable` is `true`, or after you changed the payload.
   The same payload fails the same way. A resubmit needs a new
   `idempotencyKey`, since the old key stays bound to the failed job.

## Tool errors

A call that fails returns `isError` with `{ error: { code, message, retryable } }`.
Branch on `code`, never on the message text.

| Code | Do |
|---|---|
| `INSUFFICIENT_CREDITS` | Stop. Give the user the `topUpUrl` from the error to add credit. Do not retry |
| `PLAN_LIMIT` | `details` is a list of `{ path, message, upgradeTo }`. Tell the user the plan the entry's `upgradeTo` names (`null` means enterprise). Do not retry |
| `VALIDATION_ERROR` | Fix the field the message or `details` names. Do not resend it unchanged |
| `RATE_LIMITED` | Wait a few seconds, then retry the same call |
| `CONFLICT` | The `idempotencyKey` belongs to another job (`details.jobId`). Read that job, or use a new key |
| `NOT_FOUND` | Wrong id, or the job belongs to another workspace |

## What Rendobar does not do

It processes existing media and generates images from a prompt. It does not
generate video from text, record a screen or ingest a live stream. Capabilities
change, so check `list_job_types` before telling a user something is not
supported.
