English · [中文](README.zh-CN.md)

# Portable AI Memory with Obsidian and Markdown

Tired of explaining your background, preferences, and past projects every time you switch AI tools? Keep that context in one local Markdown folder that any AI tool with access to the files can consult on demand. Edit it in Obsidian or any text editor.

## Quick start

1. Download or clone this repository. Open [the English example folder](en/examples/) as an Obsidian vault, or browse it in a text editor.
2. Select that same folder as the working directory for a new task in an AI tool with local file access, such as Codex or WorkBuddy. See [setup and troubleshooting](en/docs/setup.md).
3. Ask one of the questions below without supplying a file path. Ask which files the agent actually read.

| Test prompt | Expected result |
| --- | --- |
| What did the conversational mind map tool do? | Identify Branch Map and cite its project note. |
| What did the old assistant do? | Ask whether you mean the mind map or meeting assistant. |
| How should you introduce a tool walkthrough? | Read the example profile and state the expected result first. |
| After editing the example profile, ask the same walkthrough question in a new task. | Use the revised preference and cite the profile. Repeat with a different agent to check portability. |

## Make it yours

Copy [the English template folder](en/template/) and start with a short profile and one or two past projects. Index projects by the names you naturally use, and write down their context, decisions, and sources. Use the inbox for changes that need confirmation.

For an active project, add a handoff note when you need to resume work across chats. For recurring questions that span projects, write a topic page that links to its source notes. Try the [example Wiki topic](en/examples/wiki/confirmation.md) by asking when an AI workflow should pause for confirmation.

## Tool compatibility

This template uses plain Markdown. For any AI tool that can read local files, use its instruction mechanism to point it to the memory folder. For web-only tools with file uploads, attach the relevant notes. Codex and WorkBuddy are the tested examples documented here.

## Scope and validation

Codex and WorkBuddy need access to the selected local folder. With a web-only AI, attach the relevant files and replace uploaded copies when your local notes change. The Wiki is a workflow you initiate.

The author tested project alias lookup with Codex and WorkBuddy in a personal vault and verified that WorkBuddy read an updated preference. The examples in this repository are fictional and designed for readers to reproduce.

The Wiki example takes inspiration from [Andrej Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## License

The template, examples, and documentation are available under the [MIT License](LICENSE).
