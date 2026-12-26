# AI agent guidelines

## Project

**college-management-system-java**: a desktop app in Java Swing and MySQL to manage the students, faculty, hostels and timetables of a college.

This is an old project. Keep it working and safe. Do not modernize or restructure it unless the owner asks.

## Checks

Run `ant jar` before you call a change done. CI runs the same build with JDK 17, a secret scan of the whole history and a vulnerability scan of the jars. The repo has no tests.

## Good to know

- It is a NetBeans project. NetBeans generates each `initComponents()` method in `src/screens` from the `.form` file next to it, so change both together.
- The app connects to MySQL in `src/repository/DBConnection.java`. The database name, the user and the password there are placeholders. Never commit real ones.
- The jars in `lib/` are checked in, and Dependabot does not see them. When you replace one, change its name in `nbproject/project.properties` and its version in `lib/osv-scanner.json`. CI compares that list with the files and scans it.
- Git tracks old build output in `build/`. After a build, run `git restore build` before you commit.
- The repo has no SQL script for the tables. `screenshots/db_structure.png` shows them.

## CI

- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout, unless a later step pushes.
- Never use `pull_request_target`.
- When you add a package manager, add an entry to `.github/dependabot.yml`.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `main` changes only through a squash-merged PR. The PR title becomes the commit message.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
