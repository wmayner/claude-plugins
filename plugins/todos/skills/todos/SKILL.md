---
name: todos
description: Use when the user asks to add, track, review or tick off a to-do, or asks what is due, or wants to note, find or file a research idea, or asks what is in another part of their Workflowy outline; and when something of the kind that goes on a calendar or planner comes up (a deadline, an application, a trip, an appointment, a dated commitment to someone), to offer adding it. The user's to-dos live in Workflowy, which they often call "wf" ("add that to wf", "what's in wf?").
---

# To-dos in Workflowy

The user keeps every to-do in one place: a top-level Workflowy bullet named `Tasks`. "wf" means Workflowy. When the user says "add that to wf" about something to do, it goes in `Tasks`; when it is a note or a reference rather than a task, ask where in the outline it should go.

## Adding

Add a to-do only when the user asks for one. Then confirm in one line, for example "Added to Tasks: draft grant report (Nov 5)."

**Offering.** When the conversation surfaces something the user would put on a calendar or planner, end your reply with a one-line offer, for example "Add to wf: submit travel reimbursement (due nov 20) #admin?" It qualifies if it is something the user has to do, happens outside the current session's work, and is either dated (a deadline, an application, an appointment to make, a trip to arrange, a dated promise to someone) or a substantial undertaking (a talk to prepare, a paper to write). Phrase it as the action: `prepare lab meeting talk (nov 20)`, not `lab meeting talk`. An event that is already arranged, such as a booked flight or a scheduled meeting, belongs on a calendar, not in `Tasks`; offer nothing for it. It does not qualify if it is a step of the task at hand, a code or experiment follow-up, something the session itself will do, or a small chore. Offer each item once; if the user doesn't take it up, drop it. Add nothing without a yes.

Before adding, read `Tasks`. If an open to-do already covers the same thing, add nothing; if the new information changes it (a new date, a new source), edit that item and say so.

Make one to-do for each action the user will perform separately, even when the actions are related. Applying to a conference and changing a flight to attend it are two to-dos. A step with its own date, such as a draft due to a reviewer before the final deadline, is also its own to-do.

Each to-do has up to four parts:

1. **Text**: terse lowercase shorthand, the way a person jots a list: a verb, the object, nothing else. Drop articles, background and explanations. Write `apply to coevolution conference`, `change flight home to dec 7`, `email editor re figures`, not `Apply to the Coevolution Conference (Dec 4–6, Bay Area) and move the flight home`.
2. **Date**, if it has one: the day the user should **act**. A hard deadline that differs from that day goes in the text as `(due nov 20)`. If the user named no day to act, choose one that leaves time for the work, and name it in the confirmation line.
3. **Tags**, so the user can batch similar tasks without nesting. First exactly one for the kind of action: `#reply` (a message to send or answer), `#people` (calls and plans with people), `#read`, `#write` (essays, applications), `#research` (thinking, experiments) or `#admin` (logistics, money, bookings, forms). Then add `#ideas` if it is an idea to think over rather than a commitment (a research idea goes in `Research ideas` instead; see that section), and `#someday` if it is worth keeping but not now. So `#reply`, `#research #ideas`, `#write #someday`. Tags are lowercase, one word each. Make a new tag only when none of these says how the user would group the item, such as a project with several to-dos (`#penobscot` was one). Check the tags already in `Tasks` first, reuse one that fits, and never add a synonym of one (`#idea`, `#email`).
4. **Source**, only when there is one worth opening: the bare link or file path, with no label or commentary.

The connector also records when each to-do was added. Each of the three dates has its own form:

- the day to act is a Workflowy date tag with no time, at the start of the item: `[Nov 12, 2026] submit mats extension application (due nov 13) #write`;
- a hard deadline is text: `(due nov 20)`;
- the time added is the item's note: the word `added` and a Workflowy date tag with the time, in Pacific time, such as `added Thu, Nov 5, 2026 at 9:14 PM`. The connector writes it and keeps it when the item is edited; never write it yourself.

Both date tags count in Workflowy's calendar and date searches, so an item shows on its day to act and on the day it was added.

Older items have one tag, the date at the end of the text and no note. Leave them as they are; `list_todos` reads them, and an edit moves the date to the start.

## Which route to use

Use the first that is available.

1. **The Workflowy Tasks connector**: tools named `list_todos`, `add_todo`, `update_todo`, `complete_todo`, `search_outline`, `read_outline`, and for the two collections `add_idea`, `mirror_into` and `annotate_item` (in Claude Code the names carry a prefix, such as `mcp__claude_ai_Workflowy_Tasks__add_todo`). It works from every Claude surface and can change only `Tasks` and `Research ideas`; `search_outline` and `read_outline` read the rest of the outline (see "Reading the rest of the outline"). `add_todo` takes `text`, `tags` (a list), `act_by` (`YYYY-MM-DD`) and `source`, puts the date first and writes the note with the time added. `list_todos` returns `todos`, each with its id, text, tags, date, time added and completed state, leaving completed items out unless asked, and `tags_in_use`, every tag in `Tasks` with how many items carry it; it takes a `tag` to list one kind of task. `update_todo` with `tags` replaces all of an item's tags, so pass the full set; with `act_by: null` it removes a date.
2. **The desktop `workflowy` tools** (`tree_seek`, `tree_patch`; only on a Mac with the Workflowy desktop app open):
   - Find `Tasks`: `tree_seek` from `"root"`, `direction: "downward-deep"`, `max_match_edge_distance_from_start: 1`, `limit: 5`, `truncate_text_at: 50`, filter `text_matches_any: [{pattern: "^Tasks$"}]`.
   - Read it: `tree_seek` from the `Tasks` id, `max_match_edge_distance_from_start: 1`, `limit: 200`, `truncate_text_at: 300`. The output does not mark completed items, so run the same request again with filter `{completed_after: 0}`; the items it returns are the completed ones.
   - Add: `tree_patch` with `{insert_after: <Tasks id>, inside: true, items: [{name, block_format: "todo", children: [{name: <source>, block_format: "bullets"}]}]}`. Start the name with the day to act as `<time startYear="2026" startMonth="11" startDay="17">Nov 17, 2026</time>`, then the text, then the tags. If `tree_patch` takes a note, set it to `added <time startYear="2026" startMonth="11" startDay="5" startHour="21" startMinute="14">Thu, Nov 5, 2026 at 9:14 PM</time>` with the time now in Pacific time; if not, leave it out, since Workflowy records when the item was created. Set `block_format` explicitly; an item without one becomes a paragraph.
   - Edit: `{replace: <id>, name: <new text>}`. Complete: `{complete: <id>}`.
3. **Tools exist but calls fail**: say so, and fall through to the next case.
4. **No Workflowy tools**: give the user the text to paste and the day to date it, for example "Add to Tasks: submit travel reimbursement (due nov 20) #admin; date it Nov 17." Say that you couldn't check `Tasks` for an existing item.

## What a session may change

Inside `Tasks`: add, edit and complete to-dos. Inside `Research ideas`: add ideas, mirror bullets in, and append tags or a note line, as the next section says. Everything else in the outline, including other to-do lists and any move, merge or deletion, is a plan the user approves first. When a to-do is done, complete it; never delete. When a deadline moves, change the text and choose a new day to act.

## Research ideas

Every research idea the user might take up lives in one flat top-level bullet, `Research ideas` (short id `d7de6db89243`, https://workflowy.com/#/d7de6db89243), one idea per direct child, organized by tags rather than nesting. It was collected from the whole outline on 29 November 2026; ideas that belong in context elsewhere (meeting notes, `Tasks`, application notes) are mirrored in, and the rest were moved in.

- **Read its note first** (`read_outline` on `d7de6db89243`, depth 1). The note is the one list of tags and the rules; the tags are written there without `#` so the collection bullet doesn't match tag filters.
- **Tags.** Every idea carries its broad tag, `#ai` and/or `#consciousness` (an idea about AI consciousness gets both), then topic tags from the note's list, then kind-of-work tags (`#writing`, `#paper`, `#fiction`, `#replication`) and `#parked` for one kept but not pursued. Filter one topic in one domain with both tags (`#ai #introspection`). Never remove or rewrite existing text or tags; where an old tag has a listed equivalent (`#ai-alignment`, `#essay`), add the listed one beside it. If no topic tag fits, suggest a new one to the user; it goes into the note's list first, which the user edits.
- **Date.** An idea's note ends with `added` and a date tag with the time it was created. `add_idea` writes it.
- **Adding.** When the user voices a research idea and wants it kept, or agrees to an offer, use `add_idea` with the text in their words and the tags. When the idea already sits somewhere else in the outline (a meeting, `Tasks`), use `mirror_into` with `collection: "Research ideas"` instead of copying it, then `annotate_item` to append its tags and an `added` note line if it has none. Before adding, search the collection for the same idea and annotate the existing bullet instead of duplicating it.
- **Finding.** To answer "what ideas do I have about X", read the collection and filter by tag, or `search_outline` with the tag; mirrors show with `mirror_of`.

## Reading the rest of the outline

When the user asks what is in some other part of Workflowy ("what's in my #projects bullet?", "find my notes on X in wf"), start with `search_outline`, then open what it finds with `read_outline`. Both are read-only.

- `search_outline` takes `query` (words that must all appear in a bullet's text or note, each as a word prefix; `#projects` finds bullets tagged #projects), `limit` (default 20, at most 50) and `include_completed` (default true). Each hit has a short id, its text, its `path` (the bullets above it) and the matching part of its note. It reads an index refreshed every few hours, so a bullet added in the last few hours may be missing (`index_updated` says when, in UTC); if the user just wrote it, look with `read_outline` instead. If a search finds nothing, try fewer or shorter words before concluding.
- `read_outline` with an `id` returns that bullet, its note and its children down to `depth` levels (1 to 6), using the short ids that `search_outline`, `list_todos` and earlier `read_outline` results give. With no `id` it lists the top level of the outline (over a thousand bullets, in pages of up to 300: use `limit` and `offset`). Items at the deepest level shown may have children it does not show, and one call stops expanding when it has used its Workflowy calls (it says so); read those by id. Some parts of the outline are private (the journal) and never appear, so don't tell the user a bullet doesn't exist just because it isn't there; say you couldn't find it. Reading never needs the user's approval. Changing anything outside `Tasks` still does, and the connector can't do it, so offer the text to paste or use the desktop tools.

## Reviewing what is due

When asked what is due, or what is in wf, read `Tasks` and report the open to-dos in four groups, in this order: overdue, the next 7 days, later, and undated. Group by the date (the day to act) and mention any hard deadline from the text. Leave out `#someday` items unless asked. When the user wants to work through one kind of task ("my replies", "who do I need to call?"), list that tag.
