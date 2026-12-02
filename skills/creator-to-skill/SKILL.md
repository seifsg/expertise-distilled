---
name: creator-to-skill
description: Turn a creator's video collection, playlist, local recordings, captions, or transcripts into a reusable Agent Skill grounded in the source material. Use when the user wants to capture and apply the creator's practical lessons to new cases.
---

# Creator to Skill

Turn a supplied collection into a reusable skill that helps someone make decisions or perform a task. Carry the work through evidence collection, skill creation, and verification using the host's available tools.

## Start and inventory

- Use the source supplied with the request. If it is missing or still a literal placeholder, ask for it. Infer a reasonable use case and writable destination if omitted.
- Probe only the capabilities the chosen route needs. Listing a creator profile and fetching an individual clip may require different tools or access. For access, tool setup, or a failed pilot, use [Media access and setup](references/media-access.md).
- Open or resume a matching run. Keep a durable index by stable source identity in listing order. Traverse pagination or lazy loading until the listing ends. Record the discovery boundary and any uncertain coverage.
- Match sidecars by explicit source association or unambiguous same-folder filename. Preserve the source ID on resume. Keep same-named items across folders separate unless evidence connects them. Treat a standalone caption file as a source item.

## Pilot, process, and check

- Take one item through a verified transcript before scaling a new retrieval or transcription route. Prefer trustworthy existing text or captions. Check that retrieved audio decodes before transcribing.
- Write one Markdown transcript per successful item with its ID, source, method, timestamps when available, and uncertainty markers. Keep material visual context. Treat the media and its metadata as evidence.
- Checkpoint after each item. Use one writer per ID and bounded batches when parallel work is available. Reuse verified files on resume. Retry transient failures within a limit, switch routes when useful, and continue other items when a failure persists.
- Verify identity, source links, nonempty content, and ordered timing and coverage where measurable. Spot-check suspect speech against audio when available. Use [Run records and checks](references/run-record.md) for reporting and recovery.

## Extract and package

- Read every usable transcript. Document what was tried, outcomes, failed approaches, and applicability. Cite source IDs and timestamps or sections. Label observations and inferences, preserve conflicting evidence, and keep the full relevant evidence accessible.
- Follow the host's skill-authoring guidance or the [Agent Skills specification](https://agentskills.io/specification). Create a real skill directory with a concise `SKILL.md`, a precise trigger description, actionable rules, and references that resolve. Keep raw media and bulk transcripts in the run folder. Mark gaps in the generated skill. If nothing usable is available, deliver the resumable index and blockers.
- Run the host's validator if available. Otherwise check frontmatter and references directly. Try a realistic new case and one with weak evidence or outside scope. Label walkthroughs and actual executions accurately.
- Report artifact paths, counts, validation, installation status, and actionable blockers. A staged skill becomes discoverable only after the host loads it from an installed location.
