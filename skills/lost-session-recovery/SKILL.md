---
name: lost-session-recovery
description: Recover a lost OpenCode transcript to get context or put an app or workflow back together.
---

## When
- A project directory was deleted/moved and you need what an agent did there.
- You need context from an old OpenCode session to rebuild code, docs, or a workflow.

## Source of truth
- OpenCode SQLite DB: `~/.local/share/opencode/opencode.db`
- Key tables: `session`, `message`, `part` (inspect first; schema can vary by version).

```sh
sqlite3 ~/.local/share/opencode/opencode.db ".tables"
sqlite3 ~/.local/share/opencode/opencode.db ".schema session"
sqlite3 ~/.local/share/opencode/opencode.db ".schema message"
sqlite3 ~/.local/share/opencode/opencode.db ".schema part"
```

## Recovery flow
1. **Identify candidate sessions.** Filter by directory, title, time window, or model. `session.time_created`/`time_updated` are ms epoch.
   ```sh
   sqlite3 ~/.local/share/opencode/opencode.db "
   SELECT id, directory, title, datetime(time_created/1000,'unixepoch'),
          datetime(time_updated/1000,'unixepoch')
   FROM session
   WHERE directory LIKE '%<project-fragment>%'
   ORDER BY time_updated DESC;"
   ```
   If the directory path is unknown, search by title/keyword or scan recent sessions and inspect their `directory`.

2. **Confirm the right session.** Check message/part counts and sample user text before extracting everything.
   ```sh
   sqlite3 ~/.local/share/opencode/opencode.db "
   SELECT json_extract(m.data,'$.role'), substr(json_extract(p.data,'$.text'),1,200)
   FROM message m JOIN part p ON p.message_id=m.id
   WHERE m.session_id='<ses_id>' AND json_extract(p.data,'$.type')='text'
   ORDER BY m.time_created LIMIT 40;"
   ```

3. **Extract a readable transcript.** Dump user/assistant text parts in time order to a working file under `/tmp/opencode/<recovery>/`.
   ```sh
   sqlite3 -separator $'\t' ~/.local/share/opencode/opencode.db "
   SELECT datetime(m.time_created/1000,'unixepoch'),
          json_extract(m.data,'$.role'),
          json_extract(p.data,'$.text')
   FROM message m JOIN part p ON p.message_id=m.id
   WHERE m.session_id='<ses_id>' AND json_extract(p.data,'$.type')='text'
   ORDER BY m.time_created, p.time_created;" > /tmp/opencode/recovery/transcript.tsv
   ```

4. **Extract actionable changes.** Tool parts contain edits/patches/commands; `part.data` is JSON.
   - Find tool names used: `SELECT DISTINCT json_extract(data,'$.tool') FROM part WHERE session_id='<ses_id>' AND json_extract(data,'$.type')='tool';`
   - For `edit`: inspect `$.state.input.filePath`, `oldString`, `newString`.
   - For `apply_patch`/patch-like tools: inspect patch/diff fields in `$.state.input` or `$.state.output`.
   - For shell/write/read evidence: inspect relevant tool inputs/outputs.
   - Export raw tool parts to JSON/TSV before rewriting anything.

5. **Recover baselines when possible.** Early read/cat/snapshot tool outputs may contain original file contents. Save them separately; do not assume they match the current repo.

6. **Rebuild with verification, not blind replay.** If the target codebase diverged, re-implement intent semantically: apply requested behavior/wording fixes, then run the project's tests/build/audit. Record what was recovered, what was inferred, and what was not recoverable.

## Rules
- Be honest about gaps: deleted files, missing DB rows, compacted context, or divergent baselines are limits, not guesses.
- Do not overwrite a live repo from stale session snapshots without diffing against current state.
- Keep recovery artifacts in `/tmp/opencode/...`; do not dump raw DB extracts into the user's project unless asked.
- Redact secrets/tokens found in transcripts before sharing.
