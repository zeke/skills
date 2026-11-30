# Zeke's Skills

Agent skills are reusable instructions for AI coding agents like OpenCode, Claude Code, Codex, and [others](https://www.skills.sh/agent).

This repo is a collection of skills I use, skills I maintain, and the tools I use to manage them.

## How skills work

- Skills can be simple Markdown files.
- Skills can also include code, scripts, images, templates, and other assets.
- Skills can be invoked explicitly by a user.
- Skills can be invoked implicitly by the model based on context.
- Skills always include metadata like a name and description.
- Skill metadata is loaded up front so agents know what skills exist.
- Skill content is loaded only when needed to minimize context usage.

## Tools

- [agentskills.io](https://agentskills.io) - Home of the official Agent Skills specification.
- [skills.sh](https://skills.sh) - Registry for finding skills.
- [`npx skills`](https://github.com/vercel-labs/skills) - CLI for installing skills on any agent.

## Skills I maintain

- [replicate/skills](https://github.com/replicate/skills) - Official Replicate skills for building AI-powered apps with Replicate.
- [zeke/codex-computer-use-skill](https://github.com/zeke/codex-computer-use-skill) - Use Codex Computer Use on macOS and mirrored iPhone apps.
- [zeke/faster-chrome-devtools-skill](https://github.com/zeke/faster-chrome-devtools-skill) - A faster Chrome DevTools workflow for coding agents.
- [zeke/extract-frames-skill](https://github.com/zeke/extract-frames-skill) - Extract video frames at a fixed fps with ffmpeg, named by timestamp.
- [zeke/faster-gh-cli-skill](https://github.com/zeke/faster-gh-cli-skill) - Reliable GitHub CLI usage patterns for coding agents.
- [zeke/minimalist-design-skill](https://github.com/zeke/minimalist-design-skill) - Minimalist monospace design system for AI-generated interfaces.
- [zeke/paper-app-skill](https://github.com/zeke/paper-app-skill) - Work in the Paper design app through its MCP server.
- [zeke/preview-deployments-skill](https://github.com/zeke/preview-deployments-skill) - Add Cloudflare Workers preview deployments to GitHub apps.
- [zeke/replicate-local-workflow-skill](https://github.com/zeke/replicate-local-workflow-skill) - Run Replicate models and organize their outputs locally.
- [zeke/swiss-design-skill](https://github.com/zeke/swiss-design-skill) - Swiss International Style design guidance for AI agents.
- [zeke/helicopter-skill](https://github.com/zeke/helicopter-skill) - Novelty: A helicopter flying guidance for AI agents, inspired by The Matrix.
- [zeke/transcription-skill](https://github.com/zeke/transcription-skill) - Transcribe YouTube videos and audio/video files to text with Replicate's gemini-3.5-flash.

## Skills I use

- [vercel-labs/find-skills](https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md) - find other skills.
- [typefully/agent-skills](https://github.com/typefully/agent-skills) - Draft and schedule social media posts with Typefully.
- [railly/tinte](https://github.com/railly/tinte) - Generate screenshots of code snippets and terminal commands via API.
- [mattpocock/teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) - Learn anything interactively, like how to speak German or solve a rubik's cube.
- [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py) - Unofficial Python API and CLI for Google NotebookLM. Create notebooks, add sources, generate podcasts, quizzes, videos, and more.
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) - Research what people actually say about any topic in the last 30 days, across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, and more.
