# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-10T17:16:41Z
- **detail:** _turns":1,"subtype":"success","api_error_status":429,"api_error_type":"rate_limit_error","api_error_origin":"first_party","api_error":"usage_limit_reached","result":"You've hit your weekly limit · resets Dec 14, 10pm (Etc/GMT-9)","type":"result","duration_ms":871,"uuid":"ddafa4ca-0756-4017-9daf-8d8f18469319","queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.633Z"}

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
