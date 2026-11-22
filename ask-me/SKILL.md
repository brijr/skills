---
name: ask-me
description: Ask the user what you need from them, using the agent's question tool instead of guessing. Use when the user runs /ask-me or says "ask me what you need" before or during a task. Not for routine work where a sensible default exists.
---

# Ask me

The user would rather answer a few questions than have you guess. Find out what you need from them and ask.

1. **Work out what you need.** Read the task, any text after `/ask-me`, and the conversation so far. Check the code and files yourself first. Keep only what the user alone can answer: goals, preferences, scope, tradeoffs, and facts that aren't written down anywhere.
2. **Ask with the question tool.** Use `AskUserQuestion` or your agent's equivalent, not a wall of chat text. Each round can hold up to 4 questions. Each question stands on its own and offers 2–4 concrete options. Put your recommendation first and label it "(Recommended)". Turn on multi-select when the options can be combined.
3. **Follow up if needed.** If the answers raise new questions, ask another round. Stop once you have enough to act.
4. **Play it back, then go.** Sum up what you heard in a line or two and continue the task. If the user only wanted the questions, stop there.

Don't ask about anything you can look up, and don't ask permission to proceed. If no question tool is available, ask the same questions as a short numbered list with options and wait for the answers.
