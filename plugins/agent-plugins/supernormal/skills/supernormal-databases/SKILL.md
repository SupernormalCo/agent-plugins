---
name: supernormal-databases
description: Read and keep the databases in the member's Supernormal Rooms - issue trackers and any list with rows and columns. Use when the member mentions a tracker, backlog or list in a Room, asks you to file, update, triage or summarize issues, or asks you to set up a new tracker or add a column. Not for to-dos or the member's tasks, which are supernormal-tasks.
---

# Databases in Supernormal

A database is a table kept in a Room: rows (issues), columns (properties) and a page per row.
Members see it as a board or a list. Every database has a Title column. Rows have no keys: a row is
found by its row id, which `db_get` lists. A key such as `COLIN-3` names a task, not a row.

A row's page (`/documents/<slug>/rows/<row_id>.md`) holds its text: the title as its heading, then
the plan, notes and result. The `db_` tools read and write that text as `body`.

Two things that look alike and are not:

- **Tasks** are not databases and are not changed here. A task is work one person hands another, with an assigner
  and an assignee: use the supernormal-tasks skill and the `task_` tools.
- **A document** has no rows. If the member wants prose, use supernormal-documents.

## Find and read

1. `db_list` lists the Room's databases with id and slug. Either works as `database_id`.
2. `db_get` returns the whole database as a markdown table with an id column.
3. `db_query` returns the same table filtered by `status` (an option name) or `assignee`
   (`member:<user_id>`, with the user id from `room_members`).
4. `db_get_row` returns one row: each column's value, the values each column accepts, and its page
   text under `Body:`. `row_id` takes the row id.

Do not `room_read` a database's file: the `db_` tools return it in the form you can write back.

## Change a row

1. `db_get_row` first. It tells you the column names and the option names you may write, and the
   page text as it stands.
2. `db_update_row` with only what changes:
   - `properties` maps a column name to its new value.
   - `title` renames the row (the page heading follows).
   - `body` replaces the page text below the title. Start from the `Body` `db_get_row` returned,
     keep what should stay and add to it, and pass that `Body` as `base`: members may be editing the
     page, and with `base` their edits since your read are kept.

`body` at the top level is always the page. A column that happens to be named Body is written
through `properties`, like any other column.

Values by column type:

| Column type       | Value                                             |
| ----------------- | ------------------------------------------------- |
| status, select    | An option name exactly as `db_get_row` shows it   |
| multi_select      | A list of option names                            |
| person            | The member's name, or user id from `room_members` |
| checkbox          | `yes` or `no`                                     |
| date              | `YYYY-MM-DD`                                      |
| text, url, number | The value itself                                  |

A column or option that does not exist is refused, and the refusal names what does. Correct the
call; do not add a column or an option just to make a write go through.

The plan, notes and result for an issue belong on its page (`body`), not in a separate document.

## Add rows

- One row: `db_create_row` with `title`, `body` for its page text, and `properties` for the other
  columns.
- Two or more: show the member the rows you will add and wait for their yes, then `db_create_rows`
  once, not `db_create_row` in a loop. Each row maps column names to values; its `body` key is that
  row's page text.
- Before filing, `db_get` or `db_query` to check the issue is not already there.
- Give the member the title and `href` of what you created.

## Set up a database

Create one only when the member asks for an issue tracker or a list with columns. To-dos and work
for people are tasks (the supernormal-tasks skill), not a database.

- `db_create` with a `name`. With no `properties` you get only Title; add the columns the list
  needs, such as a status or a person column for a tracker.
- To choose columns, pass `properties`. select, status and multi_select take
  `options: [{ name, color }]`.
- `db_add_property` adds a column later. `db_update_property` renames one, changes its type or
  replaces its options; `key` is the column key `db_get_row` shows.
- Passing `options` to `db_update_property` replaces the whole list. Include every option you want
  to keep, or rows that use a dropped option lose their value.

## Rules

- Changing a column changes it for everyone who uses the board. Do it only when the member asks.
- You cannot delete a row or a database. Move a row to its closed status, or tell the member.
- You cannot comment on a row. A row's comments are the comments in its page: read them with
  `conversation_list` (`node_path` set to the row's page) before a large change; put what you have
  to say on the row's page or tell the member.
- Do not move other people's issues between statuses or reassign them unless the member asked.
- When you summarize a board, say which database and Room it came from and how many rows you read.
