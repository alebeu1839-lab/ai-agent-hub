# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-10T20:27:48Z
- **detail:** ty","api_error":"usage_limit_reached","result":"You've hit your weekly limit · resets Dec 14, 10pm (Etc/GMT-9)","type":"result","duration_ms":1314,"uuid":"9c323e9a-c6e7-4692-ab05-2eb7c3bca7a5","queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.633Z"}

SessionEnd hook [node "${CLAUDE_PLUGIN_ROOT}/scripts/session-lifecycle-hook.mjs" SessionEnd] failed: Hook cancelled

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
