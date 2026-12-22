---
name: resume-karaoke
description: Continue an existing Quick karaoke project, retry an eligible failed stage, cancel when requested, or hand the same project to Studio for manual correction.
---

Find the known project with `get_karaoke`, or use `list_karaokes` if its ID is
unknown. Prefer the same project over preparing another copy of its MP3.

- For work still processing, report meaningful stage changes and continue
  monitoring the same project in the current turn with `get_karaoke`. An active
  read waits up to 20 seconds. Repeat until a current ready MP4, failure,
  cancellation or required lyrics correction. Do not finish with only a launch
  receipt or ask the user to request each check. Do not issue another start or
  retry a failure automatically. If the host ends or interrupts the turn, state
  that monitoring was interrupted instead of promising future background messages.
- For `awaiting_start`, show the current quote and saved or requested visual brief
  before `start_karaoke`. Pass the returned `quote_id`, `project_revision` as
  `expected_revision`, the final `visual_preferences`, and a stable idempotency
  key only after the user authorizes those terms. Renew an expired quote with
  `refresh_karaoke_quote` and show its new terms before starting.
- Use `retry_karaoke` only when requested and `can_retry` is true. It resumes the
  eligible failed stage and keeps completed work and the saved visual brief;
  retry is not a request to generate a different background.
- Use `cancel_karaoke` when requested and `can_cancel` is true. It stops successor
  stages; do not promise that already completed or running work is undone or free.
- Use `open_in_studio` when the user requests detailed correction and `can_handoff`
  is true. This stops Quick automation and hands the same project to Studio; it is
  an intentional workflow change, not a read-only preview link.

Treat `needs_lyrics_review` as correction work. Offer the Studio handoff when
appropriate; do not call an ASR draft final lyrics or bypass the review via export.
When `can_replace_lyrics` is true and the user provides or approves complete
replacement words, use `replace_karaoke_lyrics` in the same project. If the result
returns an unstarted draft, present its fresh quote and wait for confirmation
before `start_karaoke`. If prepared work is being realigned, follow that returned
processing stage; do not create another project or issue a second start.

For a requested background or formatting change, follow
[edit-karaoke](../edit-karaoke/SKILL.md) and use `update_karaoke_visuals` only when
`can_update_visuals` is true. This is a new creative command with a new key, not a
technical retry. It uses a selected image file and/or typed settings; it does not
authorize or claim a new paid image-generation request.
Keep quotes, confirmation, progress and errors in the conversation. Do not use
`show_karaoke` until `get_karaoke` verifies a current `ready`/`handed_off` MP4,
`project.has_export=true`, `project.export_status=ready` and no lyrics review.
Then call `show_karaoke(project_id)` once for its finished preview and download,
or use its current authorized media links if this host cannot render UI. Preserve identical
arguments and idempotency keys after lost responses; check status before another
mutation. Changed creative wishes are not a transport retry.

When `lyrics_draft=true`, warn that the words were transcribed from the audio
and may contain errors. Offer the returned `studio_url` for the same project so
the user can check, edit or replace the words. While `needs_lyrics_review` is
true, withhold the MP4 even if an older link is available. If
`instrumental_ready=true` and the response includes `instrumental_url`, offer
that download and the Studio link so the user can add lyrics later.
