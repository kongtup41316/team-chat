# Contributing

## Branches

Create a small branch from `main` for each piece of work, then open a pull request.
Never commit straight to `main`.

Names: `docs/v1-plan`, `feat/create-channel`, `fix/empty-channel-name`

## Commit messages

Format: `type(scope): summary`

    feat(version 1): add channel creation

    - Reject empty and duplicate names
    - Return 201 with the new channel

- The scope is the version being worked on.
- Write the summary in lowercase, as an instruction: "add", not "added".
- Add bullet points only when the summary isn't enough.
- Pull request titles use the same format.

| Type | For |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documents only |
| `test` | Tests only |
| `refactor` | Cleaner code, same behaviour |
| `chore` | Setup, tools, and dependencies |
