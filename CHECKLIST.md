# Checklist: fs-ai-desk

This repo is the program description for the AI desk: Forms only, no code of its own.

- [ ] AI-6: program description (Forms): account cards, chat, tasks, restart buttons - waits for AI-4 (fs-module-ai-sessions)

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. Human and AI settings forms differ · The settings form comes from the kind; AI in person (crate fs-person-ai) and group (crate fs-group-ai) are separate sections
- [ ] 21.12. Shared thread for humans and AIs · Build a shared conversation thread for people and AIs in the style of Zed/Delta, copied in idea, not code
- [ ] 21.12. Weekly tokens and limits on the account · Weekly token budget and limits are stored on the account
- [ ] 21.12. AI account as a group-like contact · One holder's account (subscription) is a group-like kind whose named instances are its members; providers and models are database data in a registry.
- [ ] 21.12. Automatic handoff before the prompt cache expires · When something was written, the instance hands off before the cache time-to-live runs out, so long idle waits cost no tokens.
- [ ] 21.12. Create the sibling repositories and first checklists · Check that fs-ai-desk, fs-module-ai-sessions, fs-lib-llm-anthropic, fs-lib-llm-openai and fs-lib-llm-claude-code exist and give each its first CHECKLIST.md.
- [ ] 21.12. Restart button per instance and per group · Restart means: handoff, clear, come back under the same name; available per instance and for a whole group.
- [ ] 21.12. Transport chosen per instance · Each instance uses either the API or the Claude Code adapter, selectable per instance.
- [ ] 21.12. The repo has no CI workflow · pushes and branches run no check at all; add the shared check and Windows jobs before the first code lands
