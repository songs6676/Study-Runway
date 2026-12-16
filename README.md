# Study Runway

A local study planner for courses, books, exercises, and projects. Tell it how much time you have each day. It uses prerequisites, progress, and deadlines to pick today’s reading and practice.

> **Archived.** The app still runs locally. The dashboard’s exam planner uses a fixed target date of June 15, 2026.

## Run locally

With Node.js and npm installed, run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open the address printed in the terminal. The interface is in Chinese.

## Plan your week

- **Library.** Add courses, books, or projects and break them into chapters or milestones.
- **Today.** Log the time you spend on each task. Mark a unit complete when you finish it.
- **Weekly plan.** Review the next two weeks. Move tasks or adjust your available time when plans change.

Progress lives in your browser’s `localStorage`. Use the same browser, address, and port to return to your plan. Clearing site data deletes your records.

[Scheduling engine](src/scheduling/scheduleEngine.ts) · [Plan storage](src/planner/plannerStorage.ts) · [Design decisions](DECISIONS.md)
