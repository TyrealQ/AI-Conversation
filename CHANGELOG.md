# Changelog

All notable changes to this project will be documented in this file.

## [2026-12-30]

### Added
- [Sports Analytics Pedagogy](https://ryurko.github.io/sports-analytics-pedagogy/) — searchable catalog of college and university sports analytics courses by Ron Yurko, Amanda Glazer, and Scott Powers (Teaching & Learning > Courses & Slides)

### Changed
- `AI-Ethics/README.md` now links Pan et al. 2024, Tamkin et al. 2025, and Yang et al. 2024 to arXiv instead of storing the PDFs, whose license does not allow redistribution
- The image classification example in `Basic_Multimodal.ipynb` uses a CC0 ballpark photo, now included in the folder, with predictions rerun to match

### Fixed
- "Open In Colab" links in all three notebooks, which had pointed to old folder names and returned 404

## [2026-12-06]

### Added
- [The Slop Machine Is a Great Editor](https://felixrieseberg.com/the-slop-machine-is-a-great-editor/) — Felix Rieseberg's essay on using LLMs as editors of human-written drafts (LLMs & AI Agents > Guides & Articles)

## [2026-11-30]

### Added
- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) — Maarten Grootendorst's illustrated comparison of four open-source agent harnesses (Pi, OpenCode, Hermes, OpenClaw) (LLMs & AI Agents > Guides & Articles)

## [2026-10-02]

### Added
- [Jev Cookbook](https://github.com/datawhalechina/jev-cookbook) — Datawhale's Chinese-language notebook tutorial on Jev, TypeSafe AI's typed-decision model (LLMs & AI Agents > Courses)

## [2026-09-14]

### Added
- [Build a Multi-Agent System (Hands On AI)](https://www.youtube.com/watch?v=rHtRWyxVQps) — Google Cloud Tech video on multi-agent architecture with ADK and MCP (LLMs & AI Agents > Guides & Articles)

### Fixed
- Added the missing `https://` scheme to the OpenAI Academy, LLM Resource Calculator, and MCP Course links, which had been rendering as relative paths and returning 404 on GitHub

### Changed
- `AI-Ethics/README.md` now lists the eight papers in the folder, each linked with its authors and a one-line summary of what it shows

## [2026-06-15]

### Added
- [Illustrated Agent Skills](https://github.com/JimLiu/Illustrated-Agent-Skills) — companion repo of skill templates and ready-to-use agent skills for the book "Illustrated Skill" (LLMs & AI Agents > Platforms & Tools)

## [2026-05-27]

### Added
- [Digitally Accountable Public Representation (DAPR)](https://www.nature.com/articles/s41597-025-05857-1) — Scientific Data dataset of online communication by U.S. elected officials (Research Tools & Platforms)

## [2026-05-24]

### Added
- [Papers with Code](https://paperswithcode.co/) — hub linking ML papers to code, datasets, and benchmark leaderboards (Research Tools & Platforms)

## [2026-04-12]

### Added
- [Hermes Agent: LLM Wiki Skill](https://github.com/NousResearch/hermes-agent/blob/main/skills/research/llm-wiki/SKILL.md) — Karpathy's LLM Wiki pattern as a Hermes Agent skill (LLMs & AI Agents > Platforms & Tools)
- [Obsidian AI Orange Book](https://github.com/alchaincyf/obsidian-ai-orange-book) — guidebook on pairing Obsidian with Claude Code to rebuild a second brain (LLMs & AI Agents > Guides & Articles)

## [2026-03-20]

### Added
- [Lenny's Podcast](https://www.youtube.com/@LennysPodcast) — product management and growth podcast (YouTube Channels)

## [2026-03-13]

### Added
- [Learn Claude Code](https://github.com/shareAI-lab/learn-claude-code) — 12-session course building a Claude Code-like agent from scratch (LLMs & AI Agents > Courses)

## [2026-03-08]

### Added
- [MiroFish](https://github.com/666ghj/MiroFish) — multi-agent simulation engine (LLMs & AI Agents > Platforms & Tools)

### Changed
- Renamed **Demos & Tools** → **Hands-On Portfolio**
- Left-aligned tutorial video thumbnails (removed center wrappers)
- Reordered tutorials: LLM for NLP101 now appears before NLP101

### Removed
- **Development Tools** subsection — overlapped with Learning Journey resources
- **AI Application Demos** sub-header — redundant as the only content in the section

## [2026-03-06]

### Changed
- Merged `Resources/README.md` into main README as the **Learning Journey** section
- Renamed **Tutorial Videos** → **Tutorials**
- Renamed **Tools & Applications** → **Demos & Tools**

### Removed
- `Resources/` folder — content now lives in the main README

## [2026-03-04]

### Added
- [From Chatbots to Agents](https://youtu.be/ZdxtN3y6Wpk) tutorial video — Claude Code and agentic workflows (Tutorial Videos)

### Changed
- Switched all tutorial video thumbnails to YouTube-hosted images for consistency
- Linked Agentic Workflows section name to q-skills repo and simplified key features

## [2026-02-24]

### Added
- [CS146S: The Modern Software Developer](https://themodernsoftware.dev/) — Stanford course on modern software development (Programming Fundamentals > Courses)

## [2026-02-23]

### Added
- [SkillsMP](https://skillsmp.com/) — agent skills marketplace for Claude Code, Codex CLI, and ChatGPT (LLMs & AI Agents > Platforms & Tools)
- [DeepWiki: Claude Code](https://deepwiki.com/anthropics/claude-code) — technical wiki for Claude Code agentic tool (LLMs & AI Agents > Platforms & Tools)
- [Obsidian](https://obsidian.md/) — knowledge base and note-taking tool (Development Tools, Resources > Programming Fundamentals)
- Agentic Workflows section with [q-skills](https://github.com/TyrealQ/q-skills)

### Changed
- Updated AI Ethics and Resources descriptions in README to reflect current contents

## [2026-02-22]

### Added
- `CLAUDE.md` for Claude Code guidance — project context, notebook details, runtime environment, code patterns, and model references

### Changed
- Reorganized `Resources/README.md` by learning journey progression:
  - **Programming Fundamentals** — consolidated coding courses, platforms, and tools (moved Cursor Learn here)
  - **AI & ML Foundations** — core AI/ML courses, platforms, and guides (moved Prompt Engineering whitepaper and GAI Progress here)
  - **LLMs & AI Agents** — agent/MCP/RAG courses, platforms, and guides (moved json.visuals.zip and GPT-4o Images here)
  - **Research Tools & Platforms** — academic research tools (moved AI for Grant Writing here)
  - **Reference Materials** — consolidated books and whitepapers
  - **Teaching & Learning** — merged former Teaching Resources and Learning Techniques sections (moved slideland here)

### Removed
- **Miscellaneous** section — all items redistributed to topical sections
- **Teaching Resources** section — merged into Teaching & Learning
