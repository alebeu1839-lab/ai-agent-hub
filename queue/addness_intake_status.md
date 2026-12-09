# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-09T00:40:55Z
- **detail:** IN_PROGRESS. It isn't completed, so I mapped it to \"NONE\". Addness returned only a date for each comment, so created_at has no time.","ttft_ms":2954,"type":"result","duration_ms":22397,"uuid":"054e4e57-8839-4ac2-ae78-aabda09fb1f1","ttft_stream_ms":2318,"time_to_request_ms":325,"first_content_frame_ms":2318,"queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.633Z"}

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
