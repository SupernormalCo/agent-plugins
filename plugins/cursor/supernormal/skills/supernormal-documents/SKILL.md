---
name: supernormal-documents
description: Write, edit, open, rename and move documents in the member's Supernormal Rooms. Use when the member asks you to save, draft, write up or update something in a Room (a doc, a plan, notes, a wiki page), to open or show them a document so they can read or edit it, to add a decision or learning to a Room's memory, or to move a file or a meeting into another Room.
---

# Documents in Supernormal

A document is a text file in a Room, almost always markdown. Members open it in the app and may be
editing it while you work. You write as the signed-in member.

For anything with rows (a board, a tracker, a list to keep) use the supernormal-databases skill,
not a document.

## Write a new document

1. Find the Room (`list_rooms`). If the member did not say which Room and more than one fits, ask.
2. Check it does not exist already: `room_search` for its subject, or `list_room_files` on `/documents`.
   Update the existing document instead of writing a second one.
3. `room_write` with the path and the whole text as `content`. Leave `base` out.
4. Give the member the `href` the tool returned.

Where it goes:

- `/documents/<short-kebab-name>.md`, unless the member named a path.
- Start the file with a `# Title` line; the app shows it as the document's name.
- Use real line breaks in `content`, not `\n` written out.

## Change an existing document

Edit the part you are changing, the way you edit code:

1. `room_read` the file. For a long file, pass `offset` and `limit` to read the part you need.
2. `room_edit` with `old_string`, the exact text to change copied from your read (same spaces,
   line breaks and markdown), and `new_string`, what replaces it. `old_string` must occur once in
   the document: add the lines around it to make it unique, or pass `replace_all` to change every
   occurrence.
3. For several changes to one file, `room_multi_edit` takes a list of edits, applied in order and
   all or nothing.

Only the text you quoted changes, so members editing the document keep their place and their own
changes. An edit fails when you have not read the file, when `old_string` is not found or is found
more than once, or when someone changed that text since your read. Read the file again, then redo
the edit.

Rewrite a whole document with `room_write` only when the member asks for a new version of it. Then
`room_read` it first and pass the text exactly as `room_read` returned it as `base`: the Room merges
your text with edits members made after your read. Without `base` your write replaces whatever is
there, including a sentence someone typed a minute ago.

Read the document's comment threads first when the change is more than a small fix
(`conversation_list` with `node_path`; see supernormal-context). To comment on a document or reply
in its threads, use the supernormal-chat skill.

## Open a document for the member

`room_open` shows a markdown document beside the chat, where the member can read and edit it live.
Use it when the member asks to open, see or show a document, or when they would do better editing
it themselves. When you only need the text, use `room_read`.

- Markdown documents only. For anything else, give the member the file's path.
- It returns the text and a link. A host that cannot show the document still gets both; give the
  member the link.
- The member may edit it while it is open, so `room_read` it again before you change it, and change
  it with `room_edit`.

## Room memory

`/wiki/memory/decisions.md` and `/wiki/memory/learnings.md` hold what the Room has decided and
learned, and `/wiki/memory/history.md` holds what changed. The Room compiles all three itself from
chat and meetings, and nothing else writes them.

- You cannot write, move or delete them: the Room refuses.
- When the member asks you to record a decision or a learning, tell them you cannot write a
  Room's memory from here, and ask them to post it in that Room. The Room adds lasting facts from
  its chat to memory.
- Never write `/wiki/index.md`: the Room rewrites it.

## Paths the Room keeps itself

Goals, people, apps, databases, comment threads, the memory pages, `/tasks` and a meeting's
`shared-with.json` are stored as files, but they are not yours to write, move or transfer.
`room_write`, `room_move` and `room_transfer` refuse those paths, and a folder that holds any of
them, such as `/wiki`. Databases change through the `db_` tools, comment threads through the
supernormal-chat tools, and no tool changes goals. A meeting shared into the Room from another Room stays where it is.

## Rename or move

- `room_move` renames or moves a file or folder inside one Room. Links to the old path stop
  working, so do it only when the member asks.
- `room_transfer` moves a file, or a whole meeting (`/meetings/<id>`), into another Room the member
  belongs to. The source keeps a redirect, so old links still open. A meeting keeps its
  `/meetings/<id>` path in the destination.
- Do not copy a file across Rooms with `room_read` and `room_write` when the member asked to move
  it: that leaves two copies that drift.
- Moving something into a shared Room shows it to everyone in that Room. If it comes from the home
  Room, confirm with the member that they mean to share it.

## Rules

- You cannot delete a file. If one should go, tell the member.
- Do not rewrite a document a teammate wrote beyond what the member asked for.
- Do not put secrets (passwords, keys, tokens) in a Room file.
- Tell the member the path of everything you wrote or moved.
