# Team Chat

A Slack-style chat app for teams inside one company: channels, direct messages, and live updates.

> **Status:** planning. Nothing is built yet. "Team Chat" is a working name.

## Goals

- Build a working team chat app, one small version at a time.
- Learn C# and .NET by building something real.
- Have a project worth showing in a portfolio or interview.

**Not goals:** replacing all of Slack or Teams, video calls, a mobile app, or bots. Each one is big enough to stall the project.

## Tech stack

| Part | Choice | Why |
|---|---|---|
| Backend | C# with ASP.NET Core (.NET 10) | Official tools cover APIs, login, permissions, and background work. It is also a useful skill for jobs. |
| Live updates | SignalR | Part of ASP.NET Core. Handles connections and channel groups, and has a JavaScript client. |
| Database | PostgreSQL | Chat data is highly connected, and PostgreSQL joins it well and enforces valid links. Free, with no edition limits. |
| Database access | EF Core + Npgsql | Work with tables through C# classes and track table changes with migrations. |
| Login | ASP.NET Core Identity with cookies | Password hashing and account lockout are already built, so we don't write our own security code. |
| Frontend | React + TypeScript + Vite | React suits a screen with many changing parts. TypeScript catches mistakes before the app runs. |
| Server data in React | TanStack Query | Loads and caches data such as message history. |
| Styling | Tailwind CSS + shadcn/ui | Theme colours live in one file. shadcn/ui gives us accessible pop-ups and menus that we restyle. |
| File storage (version 3) | S3-compatible storage | Keeps large files out of the database. |
| Running it | Docker Compose | Starts the app and database together, and is enough for one server. |

### Why not the alternatives?

- **Go:** excellent with many connections, but we would choose and connect more pieces ourselves. One company won't need the extra efficiency.
- **Node.js:** a good option with one language everywhere, but learning C# is a goal of this project.
- **SQL Server:** would work almost as well, but the free edition has limits and the paid ones are expensive.
- **MongoDB:** users, channels, and messages are closely linked, and MongoDB does not enforce those links.
- **MUI:** best for forms and tables, but most of this app is a custom chat layout, and its Material look takes work to remove.
- **Next.js:** its main benefits are server rendering and a built-in backend. This app sits behind a login and already has a C# backend, so Next.js would add another server for little gain.

## Architecture

**A modular monolith with vertical slices:** one backend app, split by business area, with each feature's code kept together.

```
        React app (browser)
          |            ^
     HTTP |            | SignalR
   (send, load)        | (live updates)
          v            |
   +---------------------------+
   |     ASP.NET Core app      |
   |  Auth, Channels, Messages |
   |  Later: Files, Search,    |
   |  Notifications            |
   +---------------------------+
        |                |
        v                v
   PostgreSQL       File storage
                    (version 3)
```

### Why this architecture?

- **One app, not microservices:** much simpler for one developer to build, run, and debug.
- **Vertical slices, not full Clean Architecture:** most features are small, such as "only the sender can edit". Extra layers would mean more files for the same result.
- **Easy to read:** to understand sending a message, open `SendMessage.cs`.
- **Room to grow:** if one module becomes complex, add more structure to that module only.

The trade-off is that some code may be repeated, and we need discipline to stay consistent.

### Planned folders

This is the shape at the end of version 1. Create each folder only when a feature needs it.

```
team-chat/
  compose.yaml
  backend/
    Chat.slnx
    src/Chat.Api/
      Program.cs
      Modules/
        Auth/
          Register.cs
          Login.cs
          Logout.cs
          User.cs
        Channels/
          CreateChannel.cs
          ListChannels.cs
          JoinChannel.cs
          LeaveChannel.cs
          Channel.cs
          ChannelMember.cs
        Messages/
          SendMessage.cs
          GetHistory.cs
          Message.cs
      Realtime/
        ChatHub.cs
      Database/
        AppDbContext.cs
        Migrations/
    tests/Chat.Tests/
  frontend/
    src/
      main.tsx
      features/
        auth/
        channels/
        messages/
      shared/
```

Frontend features use the same names as backend modules, so `features/messages` matches `Modules/Messages`.

### Rules to follow

1. **Save first, then announce.** PostgreSQL holds the truth. SignalR only tells people what changed.
2. **Check membership on the server** for every read, send, and live channel subscription.
3. **Put important rules in the entity.** For example, `message.Edit(...)` refuses anyone but the sender.
4. **Modules don't change each other's data directly.** Messages asks Channels whether a user is a member.
5. **Keep `ChatHub` thin.** It manages connections, not business rules.
6. **Make retries safe.** Each message has a client-generated ID, unique per sender, so a retry can't create a duplicate.
7. **Load history with a cursor** ("messages before this one"), because page numbers shift as new messages arrive.

## Data

| Table | Holds |
|---|---|
| `users` | Name, email, hashed password |
| `channels` | Name and type: public, private, or direct message |
| `channel_members` | Who is in each channel, their role, and the last message they read |
| `messages` | Text, sender, channel, client-generated ID, and created, edited, and deleted times |

Direct messages are a type of channel, so one messaging system covers both. Temporary states such as "typing..." are not stored in the database.

## Design

A familiar Slack-style layout: channels on the left, messages on the right, and the message box at the bottom. It can change later.

**Screens in version 1:** log in / register, chat, and a pop-up to browse or create channels.

### Theme

Teal accent, a deep teal sidebar, and greys with a slight green tint. Light and dark mode follow the computer's setting. These are starting values, to be checked in a mockup before building the first screen.

| Used for | Light | Dark |
|---|---|---|
| Main background | `#FFFFFF` | `#141A19` |
| Sidebar (light text in both modes) | `#123C3A` | `#0D2625` |
| Main text | `#16201F` | `#EEF3F2` |
| Secondary text | `#4B5B59` | `#9DADAA` |
| Borders | `#DDE5E3` | `#2A3432` |
| Accent | `#0F766E` | `#2DD4BF` |
| Errors | `#B91C1C` | `#F87171` |

### Design rules

1. **Name colours by their job**, such as `accent` or `sidebar`, and define them in one file. Screens never use fixed colour values.
2. **Avoid the generic template look.** No default shadcn/ui styling, gradients, cards everywhere, or decorative icons.
3. **Build the sidebar, message list, and message box ourselves.** Use shadcn/ui only for parts such as pop-ups, menus, and tooltips.
4. **Keep it compact and plain.** Flat areas, thin lines, left-aligned messages instead of bubbles, and short wording.
5. **Use IBM Plex Sans and IBM Plex Sans Thai.**
6. **Make chat feel reliable.** Show sending and failed states, and never pull the reader down while they read older messages.

## Editors

| Part | Editor | Why |
|---|---|---|
| Backend | JetBrains Rider | Strong C# suggestions and refactoring, which help while learning |
| Frontend | VS Code | Light, with excellent React and TypeScript support |

Both work on macOS. The .NET SDK builds and runs the code, so the result is the same in any editor.

**If this app will be sold:** Rider's free licence is for non-commercial use only. Buy a licence, or use VS Code with C# Dev Kit for the backend.

## Feature versions

Finish and deploy each version before starting the next.

### Version 1: basic chat

- [ ] Register with an invite code, log in, and log out
- [ ] Create, join, and leave public channels
- [ ] Send messages and see them appear live
- [ ] Load older messages when scrolling up
- [ ] Reload recent messages after losing connection

**Why first:** it is the smallest useful chat, and it covers APIs, the database, login, and live updates.

### Version 2: a real team chat

- [ ] Private channels with invites
- [ ] Direct messages
- [ ] Edit and delete your own messages
- [ ] Unread counts
- [ ] Channel roles: owner and member
- [ ] Full recovery of missed messages, edits, and deletes after losing connection

**Why second:** teams need privacy and reliability before extras. These are also the hardest and most valuable parts to learn.

### Version 3: nice to use every day

- [ ] Threads and emoji reactions
- [ ] Mentions and notifications
- [ ] File and image uploads
- [ ] Search
- [ ] Online status and "typing..."
- [ ] Admin page to manage users

**Why third:** these make the app pleasant, but they all depend on solid messaging.

**Watch out:** PostgreSQL's built-in search does not split Thai text into words well. Test Thai search early in this version.

### Version 4: what makes it different

- [ ] Turn a message into a task with an owner and due date

**Why last:** it is only useful once people already use the chat. This idea may change.

## Build order for version 1

For a beginner-friendly explanation with diagrams and checklists, see the [version 1 plan](docs/version-1-plan.md).

Build a small piece of the backend, then its matching screen. The backend goes first because it decides the shape of the data and can be tested without a screen.

| Step | Backend | Frontend |
|---|---|---|
| 1 | Short C# warm-up, then create and list channels: first in memory, then in PostgreSQL | None yet; test from Rider |
| 2 | Register with an invite code, log in, log out | Mockup, then login page and channel list |
| 3 | Join and leave channels, send and load messages | Chat screen; refresh to see new messages |
| 4 | Live updates with SignalR | Messages appear live; reload after reconnecting |
| 5 | Deploy (hosting not chosen yet) | Tidy up the design, then ask a few people to try it |

## Before real company use

- Get the employer's approval.
- Set up backups, and test restoring them.
- Decide how long messages are kept.
