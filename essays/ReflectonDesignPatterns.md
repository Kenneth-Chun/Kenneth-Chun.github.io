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

## Patterns as Familiar Positions

In chess, a beginner stares at the board and tries to calculate every possible move, wasting time and lacking direction. An experienced player, however, doesn't calculate blindly. They look at the board and instantly recognize familiar positions: a pinned piece, an open file, a forcing move. This allows them to ignore dozens of unproductive options and focus only on the moves that matter. They aren't inventing strategies on the fly; they are applying proven methods to handle specific situations.

Software design patterns serve the exact same purpose. They are not rigid rules or a checklist of features forced onto a project. Rather, they are proven solutions to common problems. Think of them as the “recognized positions” of software engineering. When you face a familiar architectural challenge, you apply a standard solution instead of starting from scratch.

## Front Controller

We applied this exact mindset when building the UH Class Notes project. Starting with an existing Next.js, React, and Prisma template, we had a clear goal: enabling users to create, manage, and share class notes. This naturally led us to the Front Controller pattern, handled cleanly by Next.js through its App Router. The App Router acts as a single entry point for the application, catching every web request and directing it to the appropriate page, layout, or API route. Think of it as the Tournament Director at a chess event: a centralized authority that receives all move submissions, verifies the context, and routes the action to the correct board, ensuring the tournament runs smoothly and without conflict.

## Singleton

For resource management, we relied on the Singleton pattern. Opening a new database connection for every web request would quickly max out the database’s connection limits. To prevent this, our `src/lib/prisma.ts` file initializes and exports a single, shared `PrismaClient` instance, which every route and server action imports. This functions much like an official tournament chess clock: it may track two different timers, but it’s a single clock that both players rely on. If players just used their own stopwatches, the timing would be a mess. Similarly, our application relies on that single, cached Prisma instance to ensure the entire system interacts with the database through one unified connection.

## Model-View-Controller

To keep the code organized, we used a loose Model-View-Controller (MVC) pattern. While we don’t have literal `models/`, `views/`, or `controllers/` directories, the architecture cleanly divides responsibilities. The Model resides in the `prisma/` directory, housing the database schema, migrations, and data-import scripts. The View is built into `src/app/` and `src/components/`, handling the UI and capturing user input. The Controller logic lives within Next.js Server Actions and backend utilities in `src/lib/`, where we process requests, validate input, and coordinate database operations.

This separation mirrors the game of chess. The Model represents the abstract state of the game. The View is the physical board, whose sole purpose is to display that state. The Controller is the player, who observes the board, validates a move against the rules, and executes the update. Just as chess separates abstract rules, physical display, and player logic, our Next.js architecture cleanly separates data, UI, and server actions.

## Recognizing the Right Pattern

When an interviewer asks, “What design patterns have you used in your code?”, they aren't just looking for memorized textbook definitions. They are testing your positional intuition—your ability to look at a codebase and understand why it is structured the way it is. In the UH Class Notes project, a framework-level Front Controller handled our routing, a module-level Singleton protected our database resources, and a loosely structured MVC kept our codebase maintainable. Like an experienced chess player, we didn't force the board to fit a preconceived strategy. We recognized the position and used that understanding to make the best move.

---

*Note: AI was used to help write this essay, specifically for finding patterns, fixing grammar, and improving sentence structure.*