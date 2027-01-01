# Version 1: implementation plan

A beginner-friendly guide to what we are building, in what order, and why. For the full project plan, see the [README](../README.md).

**Goal:** people can log in, join a channel, and chat live.

## The parts of the app

Think of a restaurant:

| Part | Restaurant | Its job |
|---|---|---|
| React | Dining room | What the user sees and clicks |
| ASP.NET Core | Kitchen | Checks the rules and does the work |
| PostgreSQL | Storeroom | Keeps the data, even after a restart |
| SignalR | Waiter calling "order ready!" | Tells people about new messages without them asking |

```mermaid
flowchart LR
    R["React<br/>in the browser"] -->|"HTTP: send and load"| A["ASP.NET Core<br/>backend"]
    A -->|"SignalR: live updates"| R
    A <-->|"EF Core: save and read"| P[("PostgreSQL")]
```

## What happens when someone sends a message

Ann types "Hello" in a channel that Ben is also in.

```mermaid
sequenceDiagram
    actor Ann
    participant API as Backend
    participant DB as PostgreSQL
    participant Hub as SignalR
    actor Ben
    Ann->>API: Send "Hello"
    API->>API: Is Ann logged in?
    API->>DB: Is Ann in this channel?
    DB-->>API: Yes
    API->>DB: Save the message
    DB-->>API: Saved
    API-->>Ann: OK, message sent
    API->>Hub: Announce the new message
    Hub-->>Ben: "Hello" appears on screen
```

- **We check first**, because the browser can't be trusted. Anyone can send a request without using our screens.
- **We save before announcing**, so nobody sees a message that was never stored.

## The five steps

```mermaid
flowchart LR
    S1["1. Channels"] --> S2["2. Login"] --> S3["3. Messages"] --> S4["4. Live updates"] --> S5["5. Deploy"]
```

Finish each step before starting the next.

### Step 1: channels (backend only)

**Why first:** it is the simplest feature, but it teaches the full path from a request to the database and back.

- [ ] Set up the backend project and run it in Rider
- [ ] C# warm-up: classes, records, null handling, exceptions, LINQ, `async`
- [ ] Create a channel, kept in memory
- [ ] List all channels
- [ ] Start PostgreSQL with Docker and save channels there
- [ ] Write the first tests

**Done when:** a channel is still there after restarting the app.

Creating a channel looks like this:

```mermaid
flowchart TD
    A["Request: POST /channels<br/>name = general"] --> B{"Is the name valid?"}
    B -->|No| C["Reply 400: explain the problem"]
    B -->|Yes| D{"Is the name already used?"}
    D -->|Yes| E["Reply 409: name is taken"]
    D -->|No| F["Save the channel"]
    F --> G["Reply 201: channel created"]
```

### Step 2: login

**Why now:** the app must know who you are before it can decide what you may see.

- [ ] Register with an invite code
- [ ] Log in and log out
- [ ] Require login to create and list channels
- [ ] Design mockup
- [ ] First React screens: login page and channel list

**Done when:** you can log in through the browser and see the channel list.

### Step 3: messages

**Why now:** each message needs a sender and a channel, which steps 1 and 2 give us.

- [ ] Join and leave channels
- [ ] Send a message, for channel members only
- [ ] Load recent messages, then older ones when scrolling up
- [ ] Chat screen

**Done when:** two people can chat, but must refresh to see new messages.

### Step 4: live updates

**Why after messages:** if something breaks, we know sending already works, so the problem is in the live part.

- [ ] Connect the browser to SignalR
- [ ] Announce new messages to channel members only
- [ ] Stop live updates when someone leaves a channel
- [ ] Reload recent messages after losing connection

**Done when:** a message typed in one browser appears in another without refreshing.

### Step 5: deploy

**Why last:** real users find problems we won't, but they need something that works first.

- [ ] Choose hosting
- [ ] Put the app online with HTTPS, keeping secrets out of the repo
- [ ] Set up database backups and test restoring one
- [ ] Tidy up the design
- [ ] Ask a few people to try it

**Done when:** a few people have used it from their own computers.

## Useful words

| Word | Meaning | Closest thing in Go |
|---|---|---|
| Endpoint | A URL that does one job, such as `POST /channels` | HTTP handler |
| Entity | A class for something we store, such as `Channel` | Struct for a database row |
| EF Core | Lets C# classes read and write tables | GORM |
| Migration | A saved step that changes the tables | golang-migrate |
| Dependency injection | ASP.NET Core hands your code what it needs, such as the database | Passing `db` into a handler, but automatic |
| Hub | The SignalR class that browsers connect to | WebSocket handler |
