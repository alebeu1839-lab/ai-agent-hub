# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-09T15:38:12Z
- **detail:** rue,"num_turns":2,"subtype":"success","api_error_status":429,"api_error_type":"rate_limit_error","api_error_origin":"first_party","api_error":"usage_limit_reached","result":"You've hit your 5-hour limit · resets 5am (Etc/GMT-9)","type":"result","duration_ms":4038,"uuid":"91a34dd1-e5bc-45d5-94d7-af99be17b7d9","queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.633Z"}

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
