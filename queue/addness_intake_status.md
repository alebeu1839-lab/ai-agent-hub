# Addness intake status

- **status:** blocked: addness auth
- **runner:** `windows-myaddness`
- **updated:** 2026-12-14T13:00:09Z
- **detail:** or":true,"num_turns":1,"subtype":"success","api_error_status":null,"result":"Failed to authenticate: this login reached its time limit and cannot be renewed. Run `claude auth login` to sign in again, or use `claude setup-token` and set CLAUDE_CODE_OAUTH_TOKEN for unattended jobs","type":"result","duration_ms":444,"uuid":"2e8755f6-1157-47b1-a8d5-5d44428436e0","queued_turn_count":0,"result_index":0}

**Owner action needed:** re-authenticate the Addness MCP connection in Claude Code on the runner PC (`claude` → `/mcp` → addness → authenticate). The runner keeps polling and resumes automatically.
