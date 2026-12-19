# Research — SantaDesk

Checked 2026-12-19. Bolna API details were verified against the official Bolna AI skills repository, which documents current v2 agent creation and its Hindi configuration.

- Agent creation: `POST https://api.bolna.ai/v2/agent`, Bearer token, root fields `agent_config` and `agent_prompts`; current Hindi example confirms Deepgram `nova-3` / `multi-hi`, Sarvam `meera` / `bulbul-v2`, Plivo WAV, streaming OpenAI config, and a conversation task. [Official Bolna create-agent guidance](https://github.com/bolna-ai/skills/blob/main/create-agent/SKILL.md)
- Post-call extraction: a second `summarization` task with `request_json: true` produces structured `extracted_data` for webhook and execution retrieval. Same official create-agent reference.
- Outbound call: `POST https://api.bolna.ai/call`, required `agent_id` and E.164 `recipient_phone_number`, optional `user_data`; execution IDs are used for lookup. [Official Bolna make-call guidance](https://github.com/bolna-ai/skills/blob/main/make-call/SKILL.md)
- API execution retrieval path `/executions/{execution_id}` is referenced by official create-agent guidance; execution result also appears via Bolna's `get-executions` capability. See create-agent reference above.

Implementation should keep Bolna's API base URL and Bearer auth in the server module and return upstream errors without including request headers or secrets.
