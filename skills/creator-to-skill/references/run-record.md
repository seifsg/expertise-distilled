# Run records and checks

Keep outputs in a writable run folder. Use this shape or the user's requested equivalent.

```text
run/
  index.json
  transcripts/
  evidence.md
  report.md
  skills/
    <generated-skill>/
      SKILL.md
      references/
```

## Index and resume

- Record the source or collection, scope, discovery boundary, and the date of the observation. Use one row per stable source ID.
- For each row store ID, order, title, link or relative path, duration when known, status, transcript path, method, any sidecar, and the last failure. Use explicit statuses such as pending, verified, blocked, and excluded. Preserve unknown values.
- For local items without IDs, use a path relative to the collection root as a stable identity. Keep original media and paired captions on one row. A caption-only source is verifiable as text. State whether speech was spot-checked against audio.
- On resume, compare the index to actual files. Reuse a verified transcript when its source identity and content still match. Process pending, changed, and newly unblocked items. A caption supplied later should unblock the original row where the association is clear.

## Evidence and delivery

- Give every usable transcript an evidence entry, even when it yields no applicable rule. Trace each useful rule through a timestamp or section. Preserve contradictions, context, and uncertainty. Keep the full evidence alongside a downstream summary.
- Include only the evidence the skill needs in its own folder or link to durable authorized material. Check that bundled relative references still resolve if the skill is moved on its own.
- Reconcile discovered, verified, blocked, excluded, and any still-pending items. Report stage reached, dependencies used or installed, validation actually performed, coverage limits, and paths. Track skill staging, installation, and discovery separately.
- For each blocker report which item or prerequisite failed, the route attempted, the safe error text or observable state, fallback tried, and one concrete action or condition that lets work resume. Remove credentials and other secrets from logs. If the host cannot write a report, give the same diagnosis and any recoverable index in the reply.
