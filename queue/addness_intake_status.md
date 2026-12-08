# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-08T04:39:52Z
- **detail:**  the full body, allow `mcp__addness__read_goal_detail`. I'd then call it with `offset=10000` to fetch the remaining 10,708 characters.","ttft_ms":3330,"type":"result","duration_ms":80744,"uuid":"618e2178-8d6c-436a-b575-4ba991bccd39","ttft_stream_ms":2518,"time_to_request_ms":398,"first_content_frame_ms":2518,"queued_turn_count":0,"result_index":0,"credential_expires_at":"2026-12-13T11:48:44.633Z"}

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
