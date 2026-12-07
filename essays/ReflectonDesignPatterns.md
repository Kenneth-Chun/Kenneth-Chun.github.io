---
layout: essay
type: essay
title: "From Chess to Code: Recognizing Design Patterns"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Design Patterns
  - Software Engineering
  - Nextjs
---

<img width="300px" class="rounded float-start pe-4" src="../img/project/chess.png">

***

In chess, a beginner player looks at a board and tries to think of every possible move, wasting time and never really knowing what to do. An experienced player doesn't calculate blindly. They look at the board and instantly recognize familiar positions: a pinned piece, an open file, a forcing move. This lets them ignore dozens of moves that wouldn't accomplish anything and focus only on the ones that matter. They aren't coming up with strategies on the fly; they're just applying proven methods to handle specific positions.

Design patterns in software engineering do the exact same thing. They aren't rigid rules or a checklist of features you force onto a project. They're just proven ways to handle common problems. Think of them as the “recognized positions” of software engineering. When you face a familiar problem, you just use the standard solution instead of figuring it out from scratch.

This approach is what we used when building the UH Class Notes project. We started with an existing Next.js, React, and Prisma template and a clear goal: letting users create, manage, and share class notes. This naturally led us to the Front Controller pattern, which Next.js handles through the App Router. It acts as a single entry point for the app, catching every web request and sending it to the right page, layout, or API route. Think of it like the Tournament Director at a chess event: a centralized authority that receives all move submissions, checks the context, and routes the action to the correct board, so the game doesn't get messed up. 

For resource management, we used the Singleton pattern. Opening a new database connection for every web request would quickly max out a database’s connection limits. To prevent this, our `src/lib/prisma.ts` file initializes and exports a single, shared `PrismaClient` instance. Every route or server action imports this instance. This works just like an official tournament chess clock. It tracks two different timers, but it’s a single clock that everyone agrees on. If players just used their own stopwatches, the timing would be a mess. Our app relies on that single, cached Prisma instance to ensure the whole system interacts with one database connection.

To keep the code organized, we used a loose Model-View-Controller (MVC) pattern. We don't have literal `models/`, `views/`, or `controllers/` folders, but the architecture cleanly divides responsibilities. The Model lives in the `prisma/` directory, housing the database schema, migrations, and data-import scripts. The View is built into `src/app/` and `src/components/`, handling the UI and capturing user input. The Controller logic lives in Next.js Server Actions and backend utilities in `src/lib/`, where we process requests, validate input, and coordinate database operations. 

This separation mirrors the game of chess itself. The Model is the abstract state of the game. The View is the physical board; its only job is to display that state. The Controller is the player, who observes the board, validates a move against the rules, and physically updates the state. Just as chess separates abstract rules, physical display, and player logic, our Next.js architecture separates data, UI, and server actions.

When an interviewer asks, “What design patterns have you used in your code?”, they aren't just looking for you to recite textbook definitions. They are testing your positional intuition. They want to know if you can look at a codebase and understand why it is structured that way. In the UH Class Notes project, a framework-level Front Controller handled our routing, a module-level Singleton protected our database resources, and a loosely structured MVC kept our code maintainable. Like the experienced chess player, we didn't force the board to fit a strategy. We recognized the board's position and used that understanding to make the best move.

AI used to support writing.
Used to find patterns.
Used to correct grammar.
Used to improve sentence structure.

