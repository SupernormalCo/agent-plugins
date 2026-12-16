<!-- Generated from integrations/agents in the Supernormal monorepo. Do not edit this folder by hand. -->

<p align="center">
  <a href="https://supernormal.com"><img src="assets/logo.png" alt="Supernormal" width="96" height="96"></a>
</p>

<h1 align="center">Supernormal</h1>

<p align="center">Your Supernormal Rooms in your AI agent: wiki, documents, databases, chat, tasks and connected apps.</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.9.1-2563eb" alt="Version 0.9.1">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-16a34a" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/MCP-remote%20server-7c3aed" alt="Remote MCP server">
  <img src="https://img.shields.io/badge/Claude-plugin-d97757" alt="Claude plugin">
  <img src="https://img.shields.io/badge/Cursor-plugin-111111" alt="Cursor plugin">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-it-can-do">What it can do</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#privacy-and-security">Privacy and security</a> ·
  <a href="#support">Support</a>
</p>

---

Supernormal Rooms are shared workspaces for a team: conversation, files, a wiki, databases such as issue trackers, and each member's own notes, meetings and task board. This plugin lets your agent work in your Rooms the way you would: catch you up on a Room, find what was decided in a meeting, draft a document, triage an issue tracker or work through a task.

## Install

You need a Supernormal account ([sign up](https://supernormal.com)). The first time the agent uses a Supernormal tool, you sign in to Supernormal in your browser.

- **Claude (web and apps):** add **Supernormal** from the plugin directory.
- **Claude Code:**

  ```
  /plugin marketplace add SupernormalCo/agent-plugins
  /plugin install supernormal
  ```

- **Cursor:** install **Supernormal** from the Cursor Marketplace, or ask your team admin to add it from your team's marketplace.
- **ChatGPT and Codex:** add **Supernormal** from the plugin directory.
- **Any other MCP agent:** connect to `https://rooms.supernormal.com/mcp` as a remote MCP server with OAuth sign-in. The skills are optional there.

## What it can do

> "Catch me up on what happened in my Supernormal Rooms this week."
>
> "What did we decide about the launch date in the Marketing Room?"
>
> "Draft a project plan in our team Room from today's meeting notes."
>
> "File the bugs from yesterday's standup in the Engineering Room's tracker."
>
> "What's on my plate in Supernormal? Start on the most urgent task."

### What's included

- **A connector** to the Supernormal MCP server at `https://rooms.supernormal.com/mcp`, which provides the tools.
- **Skills** that teach the agent how to use those tools well:

| Skill                   | What it covers                                                                                           |
| ----------------------- | -------------------------------------------------------------------------------------------------------- |
| `supernormal`           | Start here: what a Room is, what the agent may change, and which skill to read next                      |
| `supernormal-context`   | Find and read wiki pages, documents, meetings with their notes and transcripts, chat, goals and activity |
| `supernormal-documents` | Write, edit, rename and move documents in a Room                                                         |
| `supernormal-databases` | Read and update issue trackers, boards and other Room databases                                          |
| `supernormal-chat`      | Post in a Room's chat, reply in a thread and comment on documents, as you                                |
| `supernormal-tasks`     | Work on tasks from your task board, report back on them and create new ones                              |
| `supernormal-apps`      | Use the apps connected to your Rooms, such as mail, calendar, trackers, docs and CRM                     |

## Tools

The agent acts as you and sees only the Rooms you can see.

**Tools that read:** finding and reading Rooms, documents, meetings and their transcripts, chat, comment threads, goals, databases, tasks and recent activity.

**Tools that write or send,** all as you, in places your teammates see:

| Area              | Tools                                                                      | What they do                                                                                                                                                                                       |
| ----------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Documents         | `room_write`, `room_edit`, `room_multi_edit`, `room_move`, `room_transfer` | Write and edit documents, rename and move them, and move a document or meeting into another Room                                                                                                   |
| Databases         | `db_` tools                                                                | Create databases, add and change columns, and create and update rows                                                                                                                               |
| Tasks             | `task_create`, `task_update`, `task_move`, `task_comment`                  | Create tasks, change them and comment on them. A task can be assigned to a teammate                                                                                                                |
| Chat and comments | `room_post`, `conversation_reply`, `doc_comment`, `doc_chat_post`          | Post messages and comments that the Room's members see                                                                                                                                             |
| Connected apps    | `connector_execute_write`                                                  | Run an action in an app connected to a Room, such as sending an email, creating a calendar event or updating a record in a tracker or CRM. Mail and invites reach the people they are addressed to |
| Feedback          | `report_feedback`                                                          | Send the Supernormal team a short report about a tool that fell short                                                                                                                              |

**When it writes or sends:** the skills tell the agent to change things only when you ask, to post or comment only after showing you the exact text, and to ask before changing many records at once. It cannot react to messages, change goals, delete files, change a Room's members or connect apps.

## Privacy and security

- **Sign-in:** OAuth in your browser. The agent acts as you and sees only the Rooms you can see.
- **Where data goes:** tool calls go to `https://rooms.supernormal.com/mcp`, and Supernormal handles them under its [privacy policy](https://www.supernormal.com/privacy-policy). A connected-app tool call is passed on to that app through the Room's connection.
- **Nothing runs locally:** the plugin has no hooks, scripts or local servers.
- **Not your agent's own data:** the tools never read your agent's own memory, chat history or files.

See [security](https://www.supernormal.com/security) and [subprocessors](https://www.supernormal.com/subprocessors) for more.

## Support

- [Contact us](https://www.supernormal.com/contact-us)
- [Privacy policy](https://www.supernormal.com/privacy-policy)
- [Terms of service](https://www.supernormal.com/terms)

## License

The plugin files are released under the [MIT License](LICENSE). The Supernormal service is governed by its [Terms of Service](https://www.supernormal.com/terms).

© 2026 Supernormal Technologies, Inc.
