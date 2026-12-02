# Creator to Skill

Turn a creator's reels, playlist, recordings, or transcripts into an agent skill you can use again. The skill inventories the source, builds timestamped transcripts where the inputs allow, and turns the evidence into guidance for new cases.

## Install

Run this from your project with Node.js available.

```sh
npx skills add seifsg/creator-to-skill --skill creator-to-skill
```

Use `-a codex` or `-a claude-code` to select an agent explicitly. Add `-g` for a user-wide install. For a manual install, copy the whole [skill folder](skills/creator-to-skill) into your agent's skills directory so the linked references come with it. An agent without a skill loader can read [SKILL.md](skills/creator-to-skill/SKILL.md) and follow its linked references.

<details>
<summary>Claude Code marketplace</summary>

Run these as separate commands in Claude Code.

```text
/plugin marketplace add seifsg/creator-to-skill
/plugin install creator-to-skill@creator-to-skill
```

Invoke the marketplace version with `/creator-to-skill:creator-to-skill`.

</details>

## Use

Replace the example URL with your own source.

```text
Use creator-to-skill on https://example.com/creator/playlist.
Build a skill for planning and running better usability interviews.
Dependency setup: ask.
```

Use `$creator-to-skill` in Codex or `/creator-to-skill` for a standalone skill install in Claude Code. A local folder of audio, captions, or transcripts also works. Give the agent the source, what the new skill should help with, and any scope limits.

## What you get

- A source index with coverage, status, and a path to each transcript.
- One Markdown transcript per usable item, with a source link or path and timing when available.
- Evidence linked to the lessons and a generated `SKILL.md`.
- A run report with checks performed, failures, and what to supply to resume.

## Requirements

The workflow needs a tool-enabled agent with file access. Web sources may also need an authorized browser session. Audio-only sources need a working transcription route. Start from existing captions or transcripts when those are available. To authorize free task-local dependency installs, include `Dependency setup: auto`.

The [Agent Skills format](https://agentskills.io/specification) defines the shared skill folder. The [skills CLI](https://github.com/vercel-labs/skills) installs it across supported agents. The same folder is loaded by the Claude Code marketplace.
