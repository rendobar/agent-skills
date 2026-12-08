# FFmpeg jobs through MCP

`submit_job` with `type: "ffmpeg"` runs your command in an empty job folder
that holds only the inputs. Read `list_job_types { type: "ffmpeg" }` for the
current parameters (`timeout`, `compute`, `gpu`). Replace `<uuid>` in each
`idempotencyKey` below with a new random value per operation.

## Rules the server checks at submit

- At least one `-i`.
- The last token is the output file name, such as `output.mp4`. Its extension
  picks the format.
- Every file name is relative to the job folder. Absolute paths and `..` are
  rejected.
- No shell syntax: pipes, `;`, `&&` and redirects are rejected.
- No network protocols inside filters, and no `movie`, `sendcmd` or `zmq`
  filters. Pass remote files as inputs instead.
- The leading `ffmpeg` is optional.

## Patterns

URL straight in the command, no `inputs` needed:

```json
{
  "type": "ffmpeg",
  "inputs": {},
  "params": { "command": "-i https://cdn.rendobar.com/assets/examples/sample.mp4 -t 3 -c copy output.mp4" },
  "idempotencyKey": "trim-<uuid>"
}
```

Named inputs, referenced as file names. Use this for several sources or when a
name reads better in the command:

```json
{
  "type": "ffmpeg",
  "inputs": {
    "clip.mp4": "https://cdn.rendobar.com/assets/examples/sample.mp4",
    "logo.png": "asset://<asset_id>"
  },
  "params": { "command": "-i clip.mp4 -i logo.png -filter_complex overlay=10:10 output.mp4" },
  "idempotencyKey": "overlay-<uuid>"
}
```

Chain from an earlier `ffmpeg` job without downloading its output:

```json
{
  "type": "ffmpeg",
  "inputs": { "prev.mp4": { "job": "job_abc123" } },
  "params": { "command": "-i prev.mp4 -vf scale=1280:-2 output.mp4" },
  "idempotencyKey": "scale-<uuid>"
}
```

`{ "job": ... }` works for `ffmpeg` inputs only. To feed another job type,
call `get_job` on the earlier job and pass its `output.file.url`.

Join clips with a concat list passed as inline text:

```json
{
  "type": "ffmpeg",
  "inputs": {
    "list.txt": { "content": "file 'a.mp4'\nfile 'b.mp4'\n" },
    "a.mp4": "https://cdn.rendobar.com/assets/examples/sample.mp4",
    "b.mp4": "https://cdn.rendobar.com/assets/examples/sample.mp4"
  },
  "params": { "command": "-f concat -safe 0 -i list.txt -c copy output.mp4" },
  "idempotencyKey": "concat-<uuid>"
}
```

`-c copy` only works when every clip shares codec, resolution and frame rate.
Probe them first with `probe_media`, or drop `-c copy` to re-encode.

## When it fails

`error.detail` on the failed job carries ffmpeg's stderr. The last lines name
the cause, such as an unknown encoder, a bad filter graph or a missing stream.
Fix the command and resubmit with a new `idempotencyKey`.
