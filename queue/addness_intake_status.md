# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-11T19:24:33Z
- **detail:** _turns":1,"subtype":"success","api_error_status":429,"api_error_type":"rate_limit_error","api_error_origin":"first_party","api_error":"usage_limit_reached","result":"You've hit your weekly limit · resets Dec 14, 10pm (Etc/GMT-9)","type":"result","duration_ms":908,"uuid":"79bc3528-8128-44a2-9dfc-e40189f1d15b","queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.556Z"}

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
