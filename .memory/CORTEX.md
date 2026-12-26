# CORTEX

Project memory index and rules. Loaded at the start of every session.

## Reading rules

1. Read **only this file** at session start.
2. If the task mentions a topic in the neuron index, open only that neuron file.
3. Do **not** read `sessions/`, `decisions.md`, or `lessons.md` in full. Use keyword search if needed.
4. Never load neurons unrelated to the current task.

## Neuron index (one line per topic)

<!-- Format: - <topic> -> neurons/<slug>.md -->
<!-- _example.md and _template.md are not real neurons; do not list them here. -->
- (empty — add entries as neurons are created)

## Memory types

- **Neurons** (`neurons/`): atomic knowledge about a project concept.
- **Sessions** (`sessions/YYYY-MM.md`): episodic, append-only log. One entry per work episode.
- **Decisions** (`decisions.md`): durable choices. Append-only.
- **Lessons** (`lessons.md`): mistakes not to repeat. Append-only.
- **Archive** (`archive/`): obsolete neurons or old session files.

## Lifecycle rules

| Type | Create when… | Update when… | Archive when… |
|---|---|---|---|
| Neuron | A new reusable concept appears | The concept changes | >6 months unused |
| Session | A work episode ends | Never (append-only) | Monthly file > ~50 KB |
| Decision | A choice with future impact is made | Never (append-only) | Superseded → add note, don't delete |
| Lesson | A trap or error is discovered | Never (append-only) | Promoted to neuron/rule |