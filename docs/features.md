# Features

Each feature as the person using the panel sees it. One line each.

## Opening the panel
- `/skills-panel` opens the panel beside the chat.
- A **Skills** button above the prompt opens it at any time.
- When new suggestions arrive while the panel is closed, a hint above the prompt offers **Show** and **Hide**.

## Finding a skill
- **Search skills** box filters the list; results show under **Matches (N)**.
- Skills sit in collapsible groups with counts; **My skills** holds the person's own skills from `~/.claude/skills`.
- **Newly found** groups skills the catalog doesn't know yet.
- **Star** / **Unstar** pins a skill to the **Starred** group; stars persist between sessions.

## Reading a skill
- **More** / **Less** expands a skill to show its **Try** prompt, **Tip**, and how it starts.
- Tags: **Auto** (Claude loads it when it fits) or `type /name` (only the person starts it).
- Tags for where it works: **PC only**, **Sign-in needed**, **Not connected**.
- Try prompts and tips written by Haiku are marked as auto-written.

## Suggestions
- **Suggested for this thread** lists ranked skills with a one-line reason each, once the thread has 3 messages and Claude has edited a file or run a command.
- Re-checks every 3 messages when new files, tools or topics appear, at most 10 times per thread.
- **Suggest now** asks right away (counts toward the 10).
- **Dismiss** hides one suggestion.
- A suggestion that needs the PC says "Move to a PC session to use this."

## Cloud sessions
- Skills only on the PC show faded and tagged **PC only**.
- **Update cloud list** (on the PC) asks Claude to refresh the cloud snapshot in `hooks/catalog.ts`.
