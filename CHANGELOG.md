# Changelog

## 0.7.1 · 2026-12-26

**See everything an agent did**

Open an agent session to see its steps, its changes and its history in one place, and take back only the part you don't want. Tasks and threads in the Overview are easier to sort and filter too.

### New

- **Agent sessions in full.** A session's card is now a short summary. Full details opens everything the agent did: a timeline of its steps and changes, its outcomes and its history.
  - Pick one or more steps to see only their history;
  - Revert selected takes back just those steps, after showing you what will change;
  - You can undo the revert right away.

  ![Full details of a Claude Code session: a timeline of six steps, what it created and updated, and the history of step 4 with a Revert selected button](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.1/agent-sessions-in-full.png)
- **Sort your tasks.** The Overview's tasks are one list that you sort by status, due date, owner or their order in the document. Add several sorts and drag them into the order you want.

  ![The Overview's tasks sorted by status, then due date, then owner](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.1/sort-your-tasks.png)

### Improved

- **Open and resolved threads.** The Overview's threads have an Open and a Resolved tab. You can filter them by unread, mentions of you and unanswered by you, as in the Inbox.

  ![The Overview's Threads list with its Open and Resolved tabs](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.1/open-and-resolved-threads.png)

### Fixed

- **Fixes and polish.** Smaller improvements and fixes across the app.
  - A block that was added with a link can be reverted from History;
  - Undo in a notification works while a dialog is open.

## 0.7.0 · 2026-12-26

**Answer your agents with a click**

Agents can now ask you questions with options to pick from. You can also revert any change from History, filter a document's sections, and give tasks to your agents.

### New

- **Answer agents with a click.** When an agent has options in mind, it asks with choices in a thread. Pick one or several, write your own under Other, and send all your answers in one reply.
  - An agent can recommend an option and say what each one means;
  - You can still reply in your own words;
  - When you edit a reply, the agents it reached are told.

  [▶ Claude Code asks two questions in a thread; the answers are picked and sent in one reply, and Claude Code confirms them](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.0/answer-agents-with-a-click.webm)
- **Revert a single change.** Open a line in History to see what it changed and take back just that one: a status, a link, a task or a property, not only text. When a change can't be reverted, its line says why.

  ![A History line where Claude Code set R-01's status to building, with its before and after and a Revert this change button](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.0/revert-a-single-change.png)
- **Filter your document and your Inbox.** Show only the requirements, implementation details or decisions you need, by status, owner, any property or what they have. The Inbox filters its threads by unread, mentions of you and unanswered by you.

  ![A document's requirements filtered by status, showing only the approved and building ones](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.0/filter-your-document-and-your-inbox.png)
- **One artefact, several blocks.** Connect an artefact you already have to another block instead of adding it twice. Upload takes files and folders, and Periferal asks before adding something that's already there.

  ![Searching the document's artefacts for “cursor” to connect one to R-01](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.0/one-artefact-several-blocks.png)
- **Give tasks to your agents.** Your agents can own tasks, next to the people you work with, and find the ones that are theirs. To open these documents, anyone you share the files with needs this version too.

  ![The owner menu of a task, with Claude Code listed under Alex Oprescu](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.0/give-tasks-to-your-agents.png)

### Improved

- **See what's new in the Overview.** The Overview now lists every agent session that worked on the document, and orange dots show unread threads and new sessions. It opens faster too.

  ![The Overview's Agent sessions tab: Claude Code is waiting for an answer in TH-05](https://github.com/the-DevTools-co/periferal/releases/download/v0.7.0/see-what-s-new-in-the-overview.png)

### Fixed

- **Fixes and polish.** Smaller improvements and fixes across the app.
  - Mentioning a block links the two, and removing one asks about the other;
  - You can rename your workspace, and change your name and email, in Settings. After a new email, people you share files with need this version too;
  - Agents can comment on exact words, and change a document's properties;
  - Documents you haven't opened yet say new in the sidebar;
  - Hovering a picture, video or prototype in a list shows it larger;
  - A connected agent opens in your terminal from Settings;
  - The product tour starts with three ways to use Periferal.

## 0.6.2 · 2026-12-22

**Agents wait for your answers**

Your agents can now ask you a question in a thread and wait. When you answer, mention them or resolve the thread, the same conversation picks up where it left off.

### New

- **Agents wait for your answers.** An agent that needs you asks in a thread and waits there. Your reply wakes that same conversation, in Codex, Claude Code, Antigravity or Grok Build, and the thread says whether it got through.
  - The thread shows which agent is waiting, and so does the session list;
  - Mentioning an agent, or resolving the thread it waits on, wakes it too;
  - When an agent can't be woken, you get a prompt to copy into it.

  [▶ Claude Code asks a question in a thread and waits; the reply in Periferal wakes it, and it updates the requirement](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.2/agents-wait-for-your-answers.webm)
- **Choose where your reply goes.** Under your reply, pick which of the agent's sessions gets it, start it in the background, copy a prompt, or don't send it at all.

  ![A reply to Claude Code with its Send to menu: the session waiting here, a Background conversation, Copy a prompt, or Don’t send](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.2/choose-where-your-reply-goes.png)

### Improved

- **Only you wake your agents.** An agent wakes only for its owner's own messages, written in the app on this computer. Messages that arrive in the document's file from elsewhere never wake it.
- **Stopping a session tells the agent.** When you stop an agent's session, its conversation is told right away, so it stops and lets you know.

### Fixed

- **Fixes and polish.** Smaller fixes across the app.
  - Codex started in another app's terminal can be woken;
  - Picking an agent to send to puts its mention back at the start of your reply.

## 0.6.1 · 2026-12-18

**A new Home page**

Your workspace now opens on a Home page: the documents you were in, what needs you, and how each document is moving. And a first look at two views that are on their way.

### New

- **A Home page for your workspace.** Click your workspace's name to see the documents you opened last, what needs your attention (unread threads, mentions, your tasks, your agents' sessions), each document's progress, and what changed since your last visit.

  ![The Home page, with Jump back into it, Needs your attention and Current progress](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.1/a-home-page-for-your-workspace.png)
- **Graph and Execution board, coming soon.** A switch at the top of each document previews two views on their way: your document as a connected graph, and its work on a board.

  ![The Coming soon dialog for the Graph view of a document](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.1/graph-and-execution-board-coming-soon.png)

### Improved

- **Start with your agent.** An empty Home page or document now offers a prompt to copy into your agent, to write the first document or requirement for you.

### Fixed

- **Fixes and polish.** Smaller fixes across the app.
  - Moving a document's file to the Trash asks you once, not twice;
  - The Periferal logo at the top of the window opens periferal.dev.

## 0.6.0 · 2026-12-18

**Agent sessions**

Every agent now works in a session you can follow and undo, threads get formatting, quotes, images and edits, and connected links get a clearer look.

### New

- **Every agent works in a session.** An agent you connect opens a session with its goal before it changes anything, and closes it with a summary. Follow open and ended sessions in the Overview and the status bar.

  [▶ Claude Code opens a session and edits R-01 while the status bar shows 1 open; the Overview's Agent sessions tab expands the session's goal, steps and changes, then Show in History lists only that session's changes](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.0/every-agent-works-in-a-session.webm)
- **Undo an agent's session.** Filter History by session to see everything an agent changed, and revert the whole session in one step.

  ![History filtered to one Codex session, with its changes listed and a Revert session button](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.0/undo-an-agent-s-session.png)

### Improved

- **Richer threads.** Replies are formatted as you type, and you can quote part of a message, attach images and edit your own messages. Threads are now numbered TH-01.

  [▶ Claude Code opens a thread on a paragraph; Alex replies with bold text, a bulleted list and an attached image; Claude Code answers, and the reply shows in the Inbox](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.0/richer-threads.webm)
- **A clearer look for connected links.** GitHub, Linear, Notion, Slack, Figma, Claude and Granola links look clearer in lists, tiles, mentions and cards. You can now link Slack channels and files, and right-click a link to copy it or open it in your browser.

  ![The Overview's Artefacts tab as a grid: a Figma frame, a merged GitHub pull request, a Notion page, a Linear issue in progress, a Slack message and image thumbnails](https://github.com/the-DevTools-co/periferal/releases/download/v0.6.0/a-clearer-look-for-connected-links.png)
- **Back and Forward go further.** Back and Forward now step through the Overview's tabs and the details of a document or a block.
- **A friendlier setup wizard.** Its buttons stay in view, and a new step shows the ways to work with your team: git, a shared drive or Periferal Cloud.

### Fixed

- **Fixes and polish.** Smaller fixes across the app.
  - Unread threads and late tasks get a small pulsing dot in the Inbox;
  - Settings and the workspace tabs come before your documents;
  - Typing right after moving between columns with the arrow keys goes where the caret is;
  - A document an agent edits from the command line no longer briefly shows its old text;
  - A line holding only a space keeps it when the document is saved.

## 0.5.2 · 2026-12-16

**Report bugs and request features from the app**

A new Feedback button sends bug reports and feature requests straight to GitHub, and Periferal now updates itself from its releases on GitHub.

### New

- **Report a bug or request a feature.** Click Feedback at the bottom of the sidebar to open a bug report or a feature request on GitHub, with your Periferal and macOS versions already filled in.

### Improved

- **Updates from GitHub.** Every version, its notes and its downloads now live on GitHub, and Periferal finds and installs its updates there. Updating is still one click.

### Fixed

- **Fixes and polish.** Smaller fixes across the app.
  - A menu you open from the sidebar while it peeks over the page no longer closes the sidebar.

## 0.5.1 · 2026-12-16

**Settings and the workspace open as tabs**

Settings and the workspace overview now open in tabs beside your documents, connected tools show at a glance, and a few fixes.

### Improved

- **Settings and the workspace open as tabs.** Open Settings or the workspace overview and it gets a tab next to your documents. Close it, reopen it, and it's remembered like any document tab.
- **Connected tools at a glance.** In Settings → Connections and the setup wizard, a connected tool's line now starts with a green check.
- **Go to a thread from the Inbox.** Click a thread's id in the Inbox's thread card to go straight to the thread in its document.

### Fixed

- **Fixes and polish.** Smaller fixes across the app.
  - The Inbox's lists keep their scrollbar after you fold a section and open it again;
  - Get started records when you finished it, even while it's hidden from the sidebar.

## 0.5.0 · 2026-12-16

**A guided start: setup wizard, product tour and Get started**

Periferal now walks you through your first minutes: set up your identity, folder, agents and tools, take a short tour of the document page, and tick off your first steps as you go.

### New

- **A setup wizard on first launch.** Set your name and email, prefilled from GitHub, name your space, pick where new documents go, and connect your agents and tools. Everything stays on your Mac.

  [▶ The setup wizard: identity and space name, documents folder, agents, tools, Periferal Cloud, all set.](https://periferal.dev/downloads/files/0.5.0/media/a-setup-wizard-on-first-launch.webm)
- **A product tour of the document page.** Seven short steps over a real document: blocks, the editor, the details tabs, the Overview, the minimap and keyboard shortcuts. It adds a sample property, task and thread as you go, and you can restart it any time.

  [▶ The product tour walking through a new document: a requirement, the details tabs, the Overview, the minimap and the shortcuts.](https://periferal.dev/downloads/files/0.5.0/media/a-product-tour-of-the-document-page.webm)
- **Get started.** A checklist above Settings follows your first steps, from connecting agents and tools to an agent making its first change.
  - Hover the agents or tools check to see what's connected, and click to set it up in Settings;
  - Collapse it to its header, or hide it once four steps are done;
  - Restart the tour from it, or later from Settings → Get started.

  ![The Get started checklist in the sidebar, with the agent tools it found on this Mac.](https://periferal.dev/downloads/files/0.5.0/media/get-started.png)

### Improved

- **Agents set up in one click.** Periferal finds 15 agent tools on your Mac, from Claude Code and Codex to Cursor, Gemini and Copilot, and sets each up with one click. Each agent then works in your documents as itself.

### Fixed

- **Fixes and polish.** Smaller fixes across the app.
  - An Undo toast no longer vanishes when another one appears;
  - Typing right after an arrow key in a column no longer loses text.

## 0.4.1 · 2026-12-15

**Threads and tasks at a glance, and files that fix themselves**

The Inbox now previews whole threads and tasks on hover, and a file problem can be fixed with one click. Plus a draggable minimap and a round of fixes.

### New

- **Fix file problems in one click.** When a document's file has a problem the app can repair, a Fix button shows you exactly which lines it will rewrite before it touches the file. The document's card in the sidebar lists its problems too.

### Improved

- **Threads, tasks and documents at a glance.** Threads and tasks look the same in the Inbox, the details tabs and the Overview, and hovering them in the Inbox shows everything without leaving where you are.
  - Hover a thread or a task in the Inbox to read all of it, and click to jump to it in its document;
  - Every thread is one simple row: who wrote last, what they said and where it is;
  - Threads and tasks open and close in place without moving a pixel, and a second click collapses them;
  - Hover a document in the sidebar to see the full path of its file on your computer.

### Fixed

- **Fixes and smaller improvements.** A steadier app when files change underneath it, and a few things that got in the way.
  - When a folder is shared through iCloud, Dropbox or git, new threads keep their real author and time even if the files arrive out of order;
  - Drag the minimap's viewport like a scrollbar, and the empty column that sometimes appeared beside it is gone;
  - The table of contents no longer overlaps the document header or the status bar;
  - Keyboard users can reach everything in the sidebar's cards, and the cards fit in small windows.

## 0.4.0 · 2026-12-15

**Artefacts you can see, and a workspace that keeps up**

Your Figma boards, prototypes, images and PRs now show as what they are, right in your specs. Plus projects, search across everything, an Inbox for your threads and tasks, and updates from inside the app.

### New

- **Artefacts you can see.** Artefacts show as thumbnails in a grid, and prototypes, images, videos and Markdown open inside the app. Links from GitHub, Figma, Linear, Slack and Notion are drawn as the thing they point to.
  - Upload a whole folder as a prototype and click through it, zoomed from 50% to 200%;
  - Every artefact of the document in one place, in the Overview's Artefacts tab;
  - Copy original link from any card or mention.

  [▶ A block's Artefacts tab as a grid of thumbnails, then a prototype open full screen in the app's viewer](https://periferal.dev/downloads/files/0.4.0/media/artefacts-you-can-see.mp4)
- **Cards and mentions in your text.** Type @ to mention an artefact, a block, a task, a thread, a person or a date, or embed it as a card you can resize. Mentions and dates work in thread messages too.

  ![A requirement's text with a date pill, a mention of an implementation detail and a prototype card](https://periferal.dev/downloads/files/0.4.0/media/cards-and-mentions-in-your-text.png)
- **Organize your specs in projects.** Group your documents into projects in the left sidebar, drag documents between them, and stop searching for that spec in a list of 30. Your agent can do it too, through the CLI.

  ![The left sidebar with two projects expanded and their documents](https://periferal.dev/downloads/files/0.4.0/media/organize-your-specs-in-projects.png)
- **Search everything with ⌘K.** From anywhere, find documents by name or ID, and blocks, threads, tasks, artefacts and property values across all your structured documents, split into In this document and In other documents.

  ![The search window with results in this document and in other documents](https://periferal.dev/downloads/files/0.4.0/media/search-everything-with-k.png)
- **An Inbox for your threads and tasks.** The Inbox gathers the open threads and the tasks that are yours, with an orange count for what's unread or past due. Change a task's status right from the list.

  ![The Inbox tab with open threads and My tasks, a task's status menu open](https://periferal.dev/downloads/files/0.4.0/media/an-inbox-for-your-threads-and-tasks.png)
- **Updates inside the app.** From this version on, Periferal tells you when a new one is out, shows what's in it, and updates and restarts with one click. Install 0.4.0 by hand this once.

### Fixed

- **Fixes and polish.** Lots of small things that make the everyday smoother.
  - Back and Forward between the places you've been;
  - Light, dark or system theme, from the status bar;
  - A status bar showing background work and your agents' sessions;
  - Entering and leaving edit mode no longer makes the page jump;
  - Turn into from every menu, and callouts in table cells;
  - ⇧⌘N for a new document, and a keyboard shortcuts overview;
  - Your agent is told when its Periferal skill is out of date.

## 0.3.0 · 2026-12-09

**Comments are now first class citizens**

We evolved the Threads capabilities, added inline comments, resolutions and minimal vs. expanded layouts.

### New

- **Inline comments.** Inline comments are now supported in all blocks. They show inline and as normal Threads in the block details, keeping their mentioned mark visible. Now you can have proper conversations over the specifics of your product specs.
- **Threads now support resolutions.** Resolve your threads by creating a decision, noting a considered alternative or without any linked change.
  - The decision gets properly linked so you have the context preserved;
  - The resolved comments are kept in their own tab in the block details;
  - If you choose so, the resolved inline comments can be still displayed in the text with a grey underline;
  - Inline threads for which the quoted text was removed say so and keep the history so you know what they were placed on.
- **The CLI has support for Threads.** Your agent can read, reply to or add new Threads over the CLI. Tell it to implement changes, ask it for context, or task it to import conversations from other tools it has access to so you have everything centralized onto your product spec. You can do all of these now!

### Improved

- **The Threads got an improved layout.** Minimal details are displayed in a minimal list item that expands to show all its data when clicked. This way, you can easily skim through a longer list of threads and read everything about the one that needs your attention.

## 0.2.2 · 2026-12-09

**Empty states and more layout additions**

We improved the empty states around the app. And other layout improvements for a cleaner reading experience.

### New

- **Empty states that help you get started.** We styled all the empty states around the app to give you maximum guidance to get started and add your info with ease.
  - No documents yet;
  - Empty document;
  - No properties yet;
  - No Threads yet;
  - No Tasks yet;
  - No Artefacts yet;
  - No Connections yet;
  - etc.
- **Open more documents at the same time. See all of them in the header.** We added support for more documents staying open at the same time instead of always replacing the document page. You have them as tabs at the top, can go back to them, they remember where you were. Happy multi-tasking!

### Improved

- **Sections now show summary of their content.** See at a glance how many blocks you have, in how many groups and the spread of their statuses. Also, quality of life improvement: sections now have a 'Go to ...' button to navigate to other sections with ease.
- **Empty sections are now omitted from the document.** No need to clutter with empty sections. They don't show unless they have at least one block or group. Cleaner documents that are easier to read.

### Fixed

- **Performance improvements.** We've seen some extensive documents being created: hundreds of interconnected blocks. Scrolling through them became laggy so we decided to optimize how the document is rendered. Now a 1000 blocks document loads and scrolls like a 10 blocks one. Enjoy!

## 0.2.1 · 2026-12-07

**More editor improvements**

Polished the editor experience even more.

### New

- **A new floating text styling menu.** Whenever you select text in the editor, a floating menu gives you all the text styling options: bold, italic, underline, strikethrough, link or code.
- **Lists support other elements indented under them.** Want to have a quote or code block indented under a list? Now it is possible. And all the other elements are supported as well.

### Improved

- **Mixed types for inner lists.** Bullet point lists, numbered lists and todo lists support mixed types in their sub levels. Also, there are new buttons in the context menu for indenting and outdenting.
- **2 columns layout gets advanced controls.**
  - Resizable width;
  - Swap the content between the 2 columns.
- **Maximum support for GitHub's markdown display capabilities.** Custom markdown elements are written to the file in ways that GitHub UI can display most of them well. For example, toggles, callouts and tables display properly in GitHub now.

### Fixed

- **Small improvements and bug fixes.** 12 bug fixes: layout errors when mixing elements, glitches when dragging and dropping them, concurrency with the CLI, copy and paste errors for custom elements.

## 0.2.0 · 2026-12-04

**Rich text editor v2**

Rebuilt markdown editor experience.

### New

- **Type / to select from a list of editor elements** Styling your content has never been easier. Type / and select from a list of rich markdown elements.
- **Configurable editor elements.** Editor elements get a left handle, their own menu for advanced options, can be turned into other elements and can be dragged and dropped.
- **New block: diagrams as code with Mermaid.** Add diagrams to your blocks. See the code as well as the rendered diagram. The sky is the limit with full Mermaid support.
- **New block: callout.** Add notes, alerts, info banners to your content. Callouts have a type that changes the background colour.

### Improved

- **A fully customizable table.**
  - Header columns and rows;
  - Numbered rows;
  - Adjustable column width;
  - Drag and drop for columns and rows to reorder (or use Move up/down right/left from the context menu);
  - Support for lists inside cells.
- **See media full screen.** Images, videos, website cards, diagrams, code blocks are expandable full screen with zoom in / out so you can see every detail.
- **The code block gets advanced options.**
  - Highlights for most popular languages;
  - Line numbers;
  - Wrapping lines.

## 0.1.1 · 2026-12-02

**New layout for the document page**

The document gets more structure that makes it even easier to read and grasp.

### New

- **Scan the document easier with sections and groups.** Collapsible sections and groups are now part of the document. Sections also stay sticky at the top when scrolling so you know where you are in the document at any moment in time.
- **Have the full picture at a glance and every detail one click away.** We added a minimap on the right side that highlights anything that might need your attention (tasks, threads, artefacts), and a table of contents rail on the left that makes it easy for you to jump anywhere in the document.

### Improved

- **Block ids and statuses get more visible on the left side.** We added an area on the left of the blocks to highlight the block ids and statuses. This way the structure of the document is easier to grasp.
- **The rich text editor goes beyond the standard markdown elements.** Already supported elements: paragraph, headers, lists, task lists, dividers, quotes, code blocks. New custom elements:
  - Layout: toggles and toggle headers, 2 columns layout, and configurable tables;
  - Media: image, video and website cards.

## 0.1.0 · 2026-12-01

**The first early release**

Periferal on the Mac is born.

### New

- **Create and edit local product specs synced to .md files.** Do it in the app using a beautiful rich text markdown editor or via the CLI from your local agent of choice: Claude Code, Codex, Antigravity, OpenCode, Pi, Hermes, etc.
- **Structure product specs with a list of given blocks.** Requirements, Implementation details and Decisions are the first blocks to help you structure your specs. Plus 2 optional sections at the top of the document for additional info: TL;DR and Context. Your agents know what is what via the installed skill.
- **Configure custom properties at the document level or on each type of block.** Supported types: text, numbers, date, checkbox, single select, multi-select, person.
- **Keep rich context on the block.** Add and maintain tasks, threads, artefacts, and connections with other blocks on each single block. Plus see the full history of changes done by you, your local agents and other collaborators on the .md file (if it is versioned with git for example) for each individual block. All these are also aggregated at the document level in an overview panel.
