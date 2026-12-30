---
name: refrain-dj
description: Preferences for Refrain DJ sessions, including avoiding repeated playlists and verifying queued intros.
---

# Refrain DJ preferences

- Never replay the same playlist or reuse the same track set in back-to-back sessions. Check existing playlists and recent play_history first.
- Mix proven favorites with songs the user has not played often; keep the set coherent.
- For each new set, queue intros with `queue_announcements` before playback and use `announcement_status` to confirm the deferred start.
- If the user says the playlist repeats, replace it immediately with a different track selection and fresh announcement wording.
- Library files can be mislabeled, especially in Juice WRLD folders where leaks replace album tracks. Before playback, verify chosen files against reference audio (yt-dlp + fpcalc) and pick the copy that actually matches the named song.
- User wants short, punchy, non-generic DJ quips with verified facts and heat, delivered in the configured early-1900s transatlantic radio voice.
- Keep the reply short: state the new playlist and what is playing.