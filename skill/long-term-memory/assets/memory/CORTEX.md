# CORTEX

Project memory index and rules. Loaded at the start of every session.

## Reading rules

1. Read **only this file** at session start.
2. After reading this file, if `.memory/sessions/YYYY/MM/YYYY-MM-DD.md` exists for today, read only its latest entry to recover the last `Next`; do not read other session files.
3. If the task mentions a topic in the neuron index, open only that neuron file.
4. Do **not** read `sessions/`, `decisions.md`, or `lessons.md` in full. Use keyword search if needed.
5. Never load neurons unrelated to the current task.

## Neuron index (one line per topic)

<!-- Format: - <topic> -> neurons/<slug>.md -->
<!-- _example.md and _template.md are not real neurons; do not list them here. -->
- (empty — add entries as neurons are created)

## Memory types

- **Neurons** (`neurons/`): atomic knowledge about a project concept.
- **Sessions** (`sessions/YYYY/MM/YYYY-MM-DD.md`): episodic, append-only, one file per day.
- **Decisions** (`decisions.md`): durable choices. Append-only.
- **Lessons** (`lessons.md`): mistakes not to repeat. Append-only.
- **Archive** (`archive/`): obsolete neurons or old session folders (`archive/sessions/YYYY/MM/`).

## Lifecycle rules

| Type | Create when… | Update when… | Archive when… |
|---|---|---|---|
| Neuron | A new reusable concept appears | The concept changes | >6 months unused |
| Session | First episode of the day | Additional episode same day (append) | Month folder older than 12 months |
| Decision | A choice with future impact is made | Never (append-only) | Superseded → add note, don't delete |
| Lesson | A trap or error is discovered | Never (append-only) | Promoted to neuron/rule |