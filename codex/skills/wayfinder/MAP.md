# Decision map format

Use the tracker or document format already configured for the project. This is
a compact index; keep detailed evidence in the linked decision records.

```markdown
## Destination

<what reaching the end of this map looks like: the spec, decision, or change this effort is finding its way to. One or two lines; every session orients to it before choosing a ticket.>

## Notes

<domain; skills every session should consult; standing preferences for this effort>

## Decisions so far

<!-- the index: one line per closed ticket, enough to judge relevance, then zoom the link for the detail the ticket holds -->

- [<closed ticket title>](link): <one-line gist of the answer>

## Not yet specified

<!-- see "Fog of war": in-scope fog you can't ticket yet; graduates as the frontier advances -->

## Out of scope

<!-- see "Out of scope": work ruled beyond the destination; closed, never graduates -->
```

Each decision record contains its question, prerequisites, owner when work is
concurrent, evidence, resolution, and remaining uncertainty. Use existing tracker
labels and native dependencies when available; otherwise use explicit links in
local Markdown. Do not create labels or external issues without authorization.
