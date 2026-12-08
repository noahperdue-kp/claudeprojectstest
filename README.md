# Claude Projects Test

This is a test repository for trying out Claude Projects.

## What is Claude Projects?

Claude Projects is a shared workspace where you work with Claude on one goal or codebase.

- **Project chat:** You talk to a coordinator Claude in one place. You can drop in one request or a whole to-do list.
- **Threads:** For each request, the coordinator starts a separate thread. Threads run in parallel, so several tasks can move at once.
- **Real work:** Each thread does the job itself, such as writing code, editing files, or opening a pull request for you to review and merge.
- **Updates:** The coordinator keeps you posted as threads finish or need your input.

## How a request becomes a change

This README was made the Claude Projects way:

1. **Ask:** In the project chat, Noah asked for a README with a screenshot.
2. **Thread:** The coordinator started a thread for that one request.
3. **Work:** The thread wrote the README and saved the screenshot.
4. **Check in:** The repo had no `main` branch yet, so the thread asked Noah how to handle it before going further.
5. **Pull request:** The thread opened a pull request so Noah could look over the change.
6. **Merge:** Noah merged it, and the change went live in the repo.

Nothing reaches `main` until you merge it, so you always get the final say.

## Screenshot

![The Claude Projects chat, with the coordinator suggesting threads to start](docs/screenshot.png)
