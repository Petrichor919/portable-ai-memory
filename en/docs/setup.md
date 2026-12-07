[中文接入指南](../../docs/setup.md) · [English README](../../README.md)

# Setup and troubleshooting

Use the working directory or custom instructions supported by your AI tool to point it at this Markdown library. The two examples below show how to do that with Codex and WorkBuddy.

## Codex

Open the memory folder as a local project and start a new chat. Its root `AGENTS.md` guides the agent. If working from a different directory, point your user-level instructions at the shared entry file and check that the chat can read it.

[Codex AGENTS.md documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## WorkBuddy

Start a local task and explicitly select the folder containing `AGENTS.md` and `CODEBUDDY.md`. The second file points to the shared rules. In the author's test, an empty task directory meant WorkBuddy searched only that workspace and its own memory. Selecting a workspace with a memory entry point let it follow the shared notes. Test your installed desktop version with a fresh task.

For a separate work folder, put the shared vault's absolute path in that work folder's entry instructions and check whether the task can read across folders.

[Desktop working directories](https://www.workbuddy.ai/docs/zh/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Task-Bar) · [WorkBuddy Code memory rules](https://www.workbuddy.ai/docs/zh/cli/memory)

## Web-only AI

Upload the profile and relevant index and project notes to a project, if supported. In its instructions, tell the AI to match aliases in the index and consult the relevant notes. Markdown links need their target files to be uploaded too. Replace uploaded files after local updates.

## If lookup fails

1. Ask the test question without a path and request the files actually read.
2. If it misses, explicitly ask it to open the working directory's `AGENTS.md`. If that works, check automatic instruction discovery and the task directory.
3. If the entry opens but a note does not, check the path and file access.
4. If an old preference appears, check whether the answer came from the shared profile, an uploaded copy, or the client's own memory.
