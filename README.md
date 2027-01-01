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
| File storage (version 3) | S3-compatible storage | Keeps large files out of the database. |
| Running it | Docker Compose | Starts the app and database together, and is enough for one server. |

### Why not the alternatives?

- **Go:** excellent with many connections, but we would choose and connect more pieces ourselves. One company won't need the extra efficiency.
- **Node.js:** a good option with one language everywhere, but learning C# is a goal of this project.
- **SQL Server:** would work almost as well, but the free edition has limits and the paid ones are expensive.
- **MongoDB:** users, channels, and messages are closely linked, and MongoDB does not enforce those links.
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

```
team-chat/
  backend/
    src/Chat.Api/
      Modules/
        Auth/
        Channels/
          CreateChannel.cs
          JoinChannel.cs
          Channel.cs
        Messages/
          SendMessage.cs
          GetHistory.cs
          Message.cs
      Realtime/
        ChatHub.cs
      Database/
        AppDbContext.cs
    tests/Chat.Tests/
  frontend/
```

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

- [ ] Register, log in, and log out
- [ ] Create, join, and leave public channels
- [ ] Send messages and see them appear live
- [ ] Load older messages when scrolling up

**Why first:** it is the smallest useful chat, and it covers APIs, the database, login, and live updates.

### Version 2: a real team chat

- [ ] Private channels with invites
- [ ] Direct messages
- [ ] Edit and delete your own messages
- [ ] Unread counts
- [ ] Channel roles: owner and member
- [ ] Recover missed messages, edits, and deletes after losing connection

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

1. Learn C# basics with small console programs.
2. Build an API that creates and lists channels, in memory.
3. Save channels to PostgreSQL with EF Core.
4. Add login and channel membership.
5. Send and load messages over HTTP.
6. Add live updates with SignalR.
7. Build a plain React interface.
8. Deploy it and ask a few people to try it.

## Before real company use

- Get the employer's approval.
- Set up backups, and test restoring them.
- Decide how long messages are kept.
