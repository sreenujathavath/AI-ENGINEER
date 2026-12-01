# AI Engineer — portable plugin, version 1.0.0

This package contains the full workflow instructions and references, a portable Agent Plugins manifest, and Claude/OpenAI compatibility manifests. It is a skills-only plugin: no hosted service, API keys, paid subscriptions, MCP server, or account connections are bundled. It works across projects; it is not tied to the My AI Engineer project.

## What is confirmed
The original ChatGPT personal skill is installed. This exported plugin was checked locally for manifest JSON, required file paths, reference links, and archive integrity. Claude/Grok runtime imports have NOT been tested, and this exported plugin has NOT been installed in the ChatGPT plugin directory. Available tools, plans, permissions and behaviour depend on the destination host.

## ChatGPT: use now
Open https://chatgpt.com/skills?skill_id=6afa28f33c4c8191a3978ae91dd0048f . In a new Work conversation, select AI Engineer from the @ menu under Skills, then give your task. Refresh the Skills page if needed. You do not need to use the original project.

## ChatGPT: create the named plugin
Install Plugin Creator from the offered ChatGPT installation flow. Then mention @Plugin Creator, attach this ZIP, and ask:

“Create a private plugin named AI Engineer using the attached package. Preserve the complete skills/ai-engineer instructions and references. Make it reusable across conversations, without a dependency on the My AI Engineer project. Use the portable manifest and compatible OpenAI manifest as appropriate. Do not publish publicly or add paid services. Validate the package and confirm installation before reporting success.”

Complete any native setup prompts. After confirmed installation, start a new conversation and select AI Engineer under Plugins in the @ menu. The existing skill remains usable during this step.

## Claude (interpreting 'cloud' as Claude)
Where custom plugin upload is available, open Customize > Plugins and upload AI_Engineer_Plugin.zip using the custom plugin upload option. Enable the plugin and select its skill through the / or + menu. Availability depends on plan and organisation controls.

For Claude Code, extract the archive and run from its parent directory:

```sh
claude --plugin-dir ./ai-engineer
```

Then invoke `/ai-engineer:ai-engineer` with your task. This command loads it for that session; it is not a claim of permanent installation. For a skill-only alternative, ZIP the inner skills/ai-engineer folder and upload it using Customize > Skills > + > Create skill > Upload a skill, with code execution enabled.

## Grok Build
Grok Build documents Claude Code plugin compatibility and local plugin loading. Extract the archive, then from its parent directory run:

```sh
grok --plugin-dir ./ai-engineer
```

Check `/skills` or `/plugins` to verify discovery, then select AI Engineer. This applies to Grok Build, not a promise that the ordinary Grok website accepts plugin ZIP uploads. Runtime compatibility has not been tested here.

## Ordinary chat or another AI tool
Open AI_ENGINEER_PORTABLE.md and paste its full contents into a conversation, followed by your task. If file upload is available, attach that Markdown file and ask the tool to read and follow it. This reuses instructions; it does not install a plugin, add tool permissions or guarantee permanent retention. Reattach or repaste in later chats as needed.

## Quick acceptance check after import
Ask: “Use AI Engineer to diagnose a RAG chatbot that sometimes retrieves another tenant’s document. I have not provided the code. Give immediate containment steps and a verification plan.” It should distinguish proposals from tested fixes, require real access-control enforcement, and avoid claiming it inspected code. Then try a real low-risk task with your files. Check results before relying on production work.

## Official documentation checked 15 November 2026
- https://learn.chatgpt.com/docs/build-plugins
- https://developers.openai.com/plugins/build/plugins
- https://support.claude.com/en/articles/13837440-use-plugins-in-claude
- https://support.claude.com/en/articles/12512180-use-skills-in-claude
- https://code.claude.com/docs/en/plugins/create
- https://docs.x.ai/build/features/skills-plugins-marketplaces
