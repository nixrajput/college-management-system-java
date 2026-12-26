# Contributing to College Management System

Thanks for your interest in College Management System. Please follow the [Code of Conduct](https://github.com/nixrajput/.github/blob/main/CODE_OF_CONDUCT.md).

## Set up

```bash
git clone https://github.com/nixrajput/college-management-system-java.git
cd college-management-system-java
git config commit.template .gitmessage
```

Open the folder as a project in NetBeans, or use Ant. The [README](README.md#run) describes the database.

## The checks

```bash
ant jar
```

CI runs the same build with JDK 17. It also scans the history for secrets and the jars in `lib/` for known vulnerabilities. The repo has no tests, so try the screens that you changed.

A build changes files that Git tracks in `build/`. Run `git restore build` before you commit.

## Workflow

1. Create a branch from `main` with a descriptive name, such as `fix/empty-input`.
2. Change only what the PR is about.
3. If users see the change, update the README in the same PR.
4. Open the PR. Its title becomes the commit message, so write it as a Conventional Commit: `fix: handle empty input`.

## Report a problem

Bugs and ideas go to [Issues](https://github.com/nixrajput/college-management-system-java/issues). Never report a vulnerability in a public issue. Follow the [security policy](https://github.com/nixrajput/.github/blob/main/SECURITY.md) instead.
