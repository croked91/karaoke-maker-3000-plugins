---
name: check-karaoke
description: Read the connected Karaoke account, balance, Quick projects or a project's processing status and current download links without starting or changing work.
---

Use `get_account` for the connected account and balance. Use `list_karaokes` to
find the account's Quick projects, then `get_karaoke` with the selected project
ID. This listing covers Quick projects; do not claim it includes every legacy
Studio project or merges different email and Telegram accounts.

For a queued YouTube import, use `get_youtube_import` with its import ID.
Continue checking the same import while active in this turn. When ready,
read the returned Quick project with `get_karaoke` for the current quote.

Use the returned status, progress, warnings and `can_*` actions as authoritative.
After starting a project or when asked to monitor it, continue calling
`get_karaoke` for the same project in the current turn. An active read waits up
to 20 seconds for completion or an actionable state. Stop at a current ready MP4,
failure, cancellation or required lyrics correction. Do not ask the user to
request each check, repeat start or retry a failure automatically. Report only
meaningful progress changes. If the host interrupts or ends the turn, state that
monitoring was interrupted; do not promise future background messages.
Report quotes, processing, errors and required corrections in the conversation.
Do not open a card for these states. Only after `get_karaoke` verifies the current
ready MP4 with no lyrics review, call `show_karaoke(project_id)` for the finished
preview and download. Omit `visual_preferences`; this does not change its saved
design. If the host cannot render a card, return concise text and supported links.

Offer the MP4 only when the current result reports a ready export and no
`needs_lyrics_review`. Use the returned authorized preview/download URLs. Refresh
status if a link expires; do not invent a persistent file URL or infer readiness
from a percentage. A lyrics review state needs correction, not an export bypass.

When `lyrics_draft=true`, warn that the words were transcribed from the audio
and may contain errors. Offer the returned `studio_url` for the same project so
the user can check, edit or replace the words. While `needs_lyrics_review` is
true, withhold the MP4 even if an older link is available. If
`instrumental_ready=true` and the response includes `instrumental_url`, offer
that download and the Studio link so the user can add lyrics later.

Checking status does not authorize preparing a new draft, renewing a quote,
starting, retrying, cancelling or handing a project to Studio. If an operation is
needed, explain it and follow the user's requested scope.

When the user asks to inspect saved text, use `get_karaoke_lyrics`. Its
`start_line` is one-based, `line_count` is at most 200, and the response is bounded.
Use `has_more` and `total_lines` to request another range when needed. Treat
`lyrics_source` as provenance, not proof that the user authored or approved it.
Respect content rights when quoting found lyrics in chat. Reading lyrics does
not approve a replacement, start alignment, or clear `needs_lyrics_review`.
