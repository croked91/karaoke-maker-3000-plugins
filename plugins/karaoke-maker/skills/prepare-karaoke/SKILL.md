---
name: prepare-karaoke
description: Prepare a free karaoke draft from one public YouTube video or a selected MP3 and show the current quote.
---

Use the connected karaoke-maker-3000 MCP tools. Call `get_account` if the account
needs checking; use the host's OAuth flow when disconnected.

## YouTube link

If the user gives a YouTube link for audio they are authorized to use, use
`import_youtube_track` with one public video up to ten minutes long and a stable
`idempotency_key`. Do not pass a playlist, a link to another service or a link
requiring sign-in. A third-party provider imports the audio into a free Quick draft.
Use the import only for karaoke creation. Do not offer the source audio as a download.

Use `get_youtube_import` with the returned `import_id` to follow the same import
in the current turn until it finishes. Each active read waits up to 20 seconds.
Use the returned project ID with `get_karaoke` when ready. Present the actual
quote and visual choices in chat before asking the user to approve processing.
Reuse the same import key if the initial response is lost. If the import fails,
explain the returned reason and offer an MP3 attachment. Do not requeue it
automatically. If the user asks to stop an active import, use
`cancel_youtube_import` when `can_cancel` is true.

## Choose MP3 delivery for the current host

In ChatGPT, use `prepare_karaoke` with native file parameters first. Pass the
host-provided `audio_file` with its real `download_url` and `file_id` nested
inside `audio_file`, not as top-level arguments; preserve
optional `file_name` and `mime_type`. The Karaoke server downloads that file.
Being able to read an attachment in ChatGPT's code sandbox does not prove that
the sandbox can send an outbound HTTPS PUT. The availability of
`create_local_upload` is not evidence of that capability either. Do not use or
keep renewing raw upload tickets after an environment network denial. If native
file delivery is unavailable, offer the existing upload-page fallback below.

## Codex Desktop or CLI: selected local MP3

Use `create_local_upload` only when the current environment can both read the
selected file and send an outbound HTTPS PUT. Resolve this installed plugin's root
from the location of this skill, not a hardcoded cache version. Use the bundled
Python 3.10+ standard-library helper:

```sh
python <installed-plugin-root>/scripts/local_audio.py inspect <user-selected-MP3-path>
```

Safely quote the paths for the current shell. The result contains `filename`,
`byte_size` and lowercase `sha256`. Pass those to `create_local_upload` with a
stable `idempotency_key` and optional title, artist and language. Then run:

```sh
python <installed-plugin-root>/scripts/local_audio.py upload <same-MP3-path>
```

Pass the tool's structured result JSON through the process's **standard input**,
not argv or environment variables. The helper streams a raw PUT of the unchanged
file to `upload_url` using its `headers`, validates the file digest and size, and
requires HTTPS on https://karaokemaker3000.art with the exact path
`/api/agent/audio-upload`; do not follow redirects.

The Authorization header is a short-lived upload capability, not an OAuth token.
Do not log requests or bodies. Never read credential stores, print the capability, encode audio into
chat, place it in MCP JSON, or send the file to an unrelated public host.
Then call `get_karaoke` with the returned `project_id` to retrieve its quote.
After a timeout or lost upload response, always call `get_karaoke` with the
ticket's `project_id` before declaring upload failure, renewing the ticket or
creating another project. If an `awaiting_start` draft exists, the audio arrived: resume its
current quote. An immediate `not_found` may precede an in-flight upload commit;
briefly wait and recheck that same issued ID once. If it is still unavailable,
report receipt as unconfirmed. A timeout alone does not prove that the server
is down. Do not poll indefinitely or switch to a different project/key.

If the ticket expires and a retry remains necessary after this reconciliation,
request a renewed ticket for the same file and key. If
Python or local streaming is unavailable, use the supported upload-page fallback
below; do not install unrelated dependencies or weaken upload checks.

## Host-provided download URL

In any host that supplies a supported HTTPS file reference, use `prepare_karaoke`
with `audio_file` containing its real `download_url` and `file_id`, plus a stable
top-level `idempotency_key`. A local path, attachment label
or fabricated URL is not a download URL. If neither local streaming nor a supported
URL is available, offer https://karaokemaker3000.art/maker?mode=quick for upload.

## Quote and visual brief

Keep concrete background, color and exclusion wishes in a concise
`visual_preferences` brief. An empty brief lets the service choose. Only send the
project-relevant wishes, not the conversation history.

Show the returned current quote and the visual brief. Preparation imports audio
and creates a draft; it does not reserve funds or start processing. Keep the
project ID, `quote_id` and `project_revision` for an authorized start.
Discuss the price and brief in the conversation, without opening a card. Do not
call `show_karaoke` at upload, quote or confirmation stages. The final brief is
saved only when passed to `start_karaoke` after explicit user confirmation.

After a lost response, keep the same arguments and idempotency key. The upload
reconciliation above comes before retrying a raw transfer. Refresh an
expired unstarted quote with `refresh_karaoke_quote` and show its renewed terms.
Do not call `start_karaoke` without authorization of the current terms.

## Optional text and selected background

Save complete lyrics explicitly provided or approved by the user with
`replace_karaoke_lyrics`, using the draft's current `project_revision` and a stable
command key. Keep the supplied words and repeats; do not silently replace them
with a web result or an ASR guess. Saving an unstarted draft does not start work.

Use `update_karaoke_visuals` for a selected PNG, JPEG or WebP `background_file`
and/or supported `visual_settings`. A host file reference must include its actual
`file_id` and `download_url`; never invent these from an attachment label or local
path. A ChatGPT-generated image can be used only when the host makes its real
file reference available. This command does not generate another image.

Read each command's returned revision and stage before the next command. Present
the final current quote, chosen lyrics and background choice in the conversation;
only then call `start_karaoke` after confirmation. An unsupported image delivery
route is not permission to upload the file to an unrelated third party.
