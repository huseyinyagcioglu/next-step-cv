# next-step-cv

**An AI career skill that works with any AI assistant: Claude, ChatGPT, Gemini, and coding agents like Codex, Gemini CLI, Copilot and Cursor.**

It finds job or internship postings that fit you, then builds a CV tailored to the one you choose. Made for students, new grads and anyone taking their next career step.

It learns your real background through short questions and produces an ATS-friendly CV that fits the role, the company and the country. **It never invents experience, skills or grades**: gaps are flagged, with concrete ideas for closing them.

| Works with | How |
|---|---|
| Claude (claude.ai, Claude Code) | Native skill: [`next-step-cv/SKILL.md`](next-step-cv/SKILL.md) |
| Codex, Gemini CLI, Copilot, Cursor and other [Agent Skills](https://agentskills.io) tools | Same `SKILL.md`, open standard |
| ChatGPT | Custom GPT: [`adapters/chatgpt`](adapters/chatgpt) |
| Gemini | Gem: [`adapters/gemini`](adapters/gemini) |
| Agents that read `AGENTS.md` | [`adapters/agents-md`](adapters/agents-md) |
| Any other chatbot | Paste the instructions as the system prompt |

## Features

- **Job and internship finder:** asks about your field, location, level and languages, searches the web for current postings, and gives you a shortlist with links. On assistants without web access it suggests search terms and sites instead.
- **Posting analysis:** extracts must-haves, nice-to-haves, ATS keywords and company values.
- **Two paths:** improve an existing CV, or build one from scratch starting from your transcript.
- **Tailoring:** position-specific summary, natural keyword use, strong action verbs, quantified results.
- **Country and sector rules:** Turkey, US/UK, Germany/Europe; academic, tech and creative roles.
- **Gap analysis and ATS score** (out of 100) with a table of missing keywords.
- **Output** in Word, PDF, LaTeX or plain text, named `Name_Company_Position_CV`.
- **Cross-platform:** one skill for Claude, ChatGPT, Gemini and coding agents.
- **Extra modules:** cover letter, interview prep (with mock interview), LinkedIn profile, and multiple CV versions from one master CV.

## How it works

1. No posting yet? Answer a few questions and pick from a shortlist of current postings. Already have one? Share the link or text.
2. Confirm the posting summary and say whether you already have a CV.
3. Answer short questions, one or two at a time.
4. The assistant tailors the CV and applies country/sector rules.
5. Review the gap analysis and ATS score.
6. Pick a format, request changes, and optionally run the extra modules.

## Installation

### Claude Code

Copy the skill folder into your skills directory:

```bash
git clone https://github.com/huseyinyagcioglu/next-step-cv.git
cp -r next-step-cv/next-step-cv ~/.claude/skills/
```

### Claude.ai

1. Zip the `next-step-cv` folder (the one containing `SKILL.md`).
2. Go to **Settings > Capabilities > Skills** and upload the zip.

### Other AI tools and assistants

`SKILL.md` follows the open [Agent Skills](https://agentskills.io) format, so tools that support it (for example OpenAI Codex, Gemini CLI, GitHub Copilot and Cursor) can load the `next-step-cv` folder as is. Put it in that tool's skills folder; check the tool's docs for the exact path.

For tools without skill support, use the ready-made files in [`adapters/`](adapters):

| Platform | File | Setup |
|---|---|---|
| ChatGPT (Custom GPT) | [`adapters/chatgpt/instructions.md`](adapters/chatgpt/instructions.md) | Explore GPTs > Create > Configure. Paste the file into **Instructions** (it fits the 8,000-character limit). Enable **Web Search** so it can find postings, and Code Interpreter so it can produce Word/PDF files. |
| Gemini (Gem) | [`adapters/gemini/instructions.md`](adapters/gemini/instructions.md) | Gemini > Gems > New Gem. Paste the file into **Instructions** and save. |
| Coding agents that read `AGENTS.md` | [`adapters/agents-md/AGENTS.md`](adapters/agents-md/AGENTS.md) | Copy it to the root of your project (or merge it into an existing `AGENTS.md`). |

Any other chatbot: paste `adapters/chatgpt/instructions.md` as the system prompt or as the first message.

## Example prompts

- "I'm a 3rd-year computer engineering student. Find me summer internships in Istanbul or remote."

- "Here's an internship posting, help me write a CV for it: <link>"
- "Tailor my CV to this data analyst job." (attach your CV)
- "I don't have a CV yet. Here's my transcript."
- "Write a cover letter for the posting we just used."
- "Give me an ATS score for my CV against this posting."
- "Prepare me for the interview for this role."
- "I'm applying to three postings, make a version of my CV for each."

## License

[MIT](LICENSE)
