---
name: edit-karaoke
description: Correct a Quick project's user-approved lyrics or apply a selected background and supported formatting through conversation, while keeping the same project.
---

Read the selected project with `get_karaoke` before editing. Use its current
revision and `can_replace_lyrics` or `can_update_visuals`; wait while a conflicting
job is active. A status check is not authorization to change anything.

For text, use `get_karaoke_lyrics` only as needed to inspect a bounded range of
saved lines. Respect content rights when discussing found lyrics. Use
`replace_karaoke_lyrics` only with the complete text the user supplied or approved.
Preserve line structure and repeats. Do not fill gaps with invented words, label
an ASR fallback as approved, or clear a review state through export.

An unstarted or unprepared correction draft is saved without starting processing.
If a fresh quote is returned, discuss it and obtain confirmation before
`start_karaoke`. A prepared project's replacement uses the ordinary Studio
realignment; keep following the returned stage and let the current version stay
available until the new result succeeds. Do not start another paid preparation
or upload another copy merely to edit the project.

For a background or format change, call `update_karaoke_visuals` with the user's
selected `background_file` and/or supported `visual_settings`. Combine requested
formatting and image changes in one command when possible. Only use actual
host-provided file references. A local path, attachment label, image preview or
fabricated URL is not a file reference. If the user asks ChatGPT to generate or
edit a background and that capability is available, use the produced image only
after the host exposes its real file reference. Otherwise explain the supported
file-upload route. This operation itself does not call an image generator.

The command saves an unstarted draft or queues a new MP4 for prepared work,
reusing music and timing. It does not run audio alignment. Do not promise that
rendering has finished or that all future creative generations are free. Use
`retry_karaoke` only for eligible technical recovery with the saved design.

Keep identical arguments and keys after a lost response; inspect the current
project before another action. After changes, use `get_karaoke` until the current
revision has a ready MP4 and no lyrics review, then call `show_karaoke` for the
finished preview and download. Keep draft choices, progress and errors in chat.
For a correction that queues processing, keep monitoring in the current turn;
an active status read waits up to 20 seconds. Do not ask the user to request
each check. Stop for an error, cancellation or required lyrics correction, and
do not automatically repeat the edit or retry processing. If the host interrupts
the turn, state the interruption rather than promise future background messages.
