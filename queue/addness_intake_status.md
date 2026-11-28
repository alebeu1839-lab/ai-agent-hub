# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-11-28T17:37:06Z
- **detail:** ty","api_error":"usage_limit_reached","result":"You've hit your weekly limit · resets Nov 30, 10pm (Etc/GMT-9)","type":"result","duration_ms":1414,"uuid":"a22d12a2-ac86-4807-b03e-e466f4a53df8","queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.642Z"}

SessionEnd hook [node "${CLAUDE_PLUGIN_ROOT}/scripts/session-lifecycle-hook.mjs" SessionEnd] failed: Hook cancelled

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
