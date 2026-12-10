# next-step-cv

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that builds a CV tailored to a specific job or internship posting. Made for students, new grads and anyone taking their next career step.

It reads the posting, learns your real background through short questions, and produces an ATS-friendly CV that fits the role, the company and the country. **It never invents experience, skills or grades**: gaps are flagged, with concrete ideas for closing them.

## Features

- **Posting analysis:** extracts must-haves, nice-to-haves, ATS keywords and company values.
- **Two paths:** improve an existing CV, or build one from scratch starting from your transcript.
- **Tailoring:** position-specific summary, natural keyword use, strong action verbs, quantified results.
- **Country and sector rules:** Turkey, US/UK, Germany/Europe; academic, tech and creative roles.
- **Gap analysis and ATS score** (out of 100) with a table of missing keywords.
- **Output** in Word, PDF, LaTeX or plain text, named `Name_Company_Position_CV`.
- **Works beyond Claude:** adapters for ChatGPT, Gemini and `AGENTS.md`-based coding agents.
- **Extra modules:** cover letter, interview prep (with mock interview), LinkedIn profile, and multiple CV versions from one master CV.

## How it works

1. Share the posting (link or text) and confirm the summary.
2. Tell Claude whether you already have a CV.
3. Answer short questions, one or two at a time.
4. Claude tailors the CV and applies country/sector rules.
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

### Other AI tools

`SKILL.md` follows the open [Agent Skills](https://agentskills.io) format, so tools that support it (for example OpenAI Codex, Gemini CLI, GitHub Copilot and Cursor) can load the `next-step-cv` folder as is. Put it in that tool's skills folder; check the tool's docs for the exact path.

For tools without skill support, use the ready-made files in [`adapters/`](adapters):

| Platform | File | Setup |
|---|---|---|
| ChatGPT (Custom GPT) | [`adapters/chatgpt/instructions.md`](adapters/chatgpt/instructions.md) | Explore GPTs > Create > Configure. Paste the file into **Instructions** (it fits the 8,000-character limit). Optionally enable Code Interpreter so it can produce Word/PDF files. |
| Gemini (Gem) | [`adapters/gemini/instructions.md`](adapters/gemini/instructions.md) | Gemini > Gems > New Gem. Paste the file into **Instructions** and save. |
| Coding agents that read `AGENTS.md` | [`adapters/agents-md/AGENTS.md`](adapters/agents-md/AGENTS.md) | Copy it to the root of your project (or merge it into an existing `AGENTS.md`). |

Any other chatbot: paste `adapters/chatgpt/instructions.md` as the system prompt or as the first message.

## Example prompts

- "Here's an internship posting, help me write a CV for it: <link>"
- "Tailor my CV to this data analyst job." (attach your CV)
- "I don't have a CV yet. Here's my transcript."
- "Write a cover letter for the posting we just used."
- "Give me an ATS score for my CV against this posting."
- "Prepare me for the interview for this role."
- "I'm applying to three postings, make a version of my CV for each."

## License

[MIT](LICENSE)
