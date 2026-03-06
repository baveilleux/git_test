# CLAUDE.md — AI Assistant Guide for git_test

## Project Overview

`git_test` is a minimal Java learning project from the **CodersCampus** curriculum. Its primary purpose is to practice Git workflows rather than to build production software. The codebase is intentionally simple: a single Java class with a `main` method that prints a string to stdout.

## Repository Structure

```
git_test/
├── src/
│   └── com/coderscampus/
│       └── GitTestApp.java      # Entry point — the only source file
├── bin/                         # Compiled .class output (Eclipse-managed, gitignored)
├── .classpath                   # Eclipse classpath config (Java SE 11, src→bin)
├── .project                     # Eclipse project descriptor
├── .settings/                   # Eclipse IDE settings
│   ├── org.eclipse.core.resources.prefs
│   └── org.eclipse.jdt.core.prefs
├── .gitattributes               # LF line-ending normalization for all text files
├── .gitignore                   # Ignores *.class, *.jar, *.log, crash dumps, etc.
├── README.md                    # Minimal placeholder readme
└── CLAUDE.md                    # This file
```

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Java 11 |
| IDE | Eclipse |
| Build | Eclipse JDT builder (no external build tool) |
| Version Control | Git |

There is **no Maven, Gradle, Ant, or other build tool**. Compilation is done entirely by the Eclipse IDE using the settings in `.classpath`.

## Key Source File

**`src/com/coderscampus/GitTestApp.java`**
- Package: `com.coderscampus`
- Class: `GitTestApp`
- Method: `public static void main(String[] args)` — prints `"This is just a Git test"` and exits.

## Development Conventions

- **Package naming**: `com.coderscampus.*` — follow this reverse-domain convention for any new classes.
- **Source root**: All Java source lives under `src/`.
- **Output root**: Compiled bytecode goes to `bin/` (Eclipse-managed, never commit `.class` files).
- **Line endings**: All text files use LF (enforced by `.gitattributes`).
- **No framework dependencies**: Keep the project dependency-free unless there is a specific instructional reason to add one.

## Git Workflow

This project is primarily a Git learning exercise. When working here:

1. **Branch from `master`** for any new work.
2. **Commit messages** should be clear and descriptive (e.g., `Add HelloWorld class for module 3 exercise`).
3. **Do not commit** compiled artifacts (`*.class`, `*.jar`, etc.) — they are covered by `.gitignore`.
4. **Do not commit** Eclipse runtime state files beyond what is already tracked (`.classpath`, `.project`, `.settings/`).

## How to Compile and Run (Eclipse)

1. Open the project in Eclipse (File → Import → Existing Projects into Workspace).
2. Eclipse auto-builds on save. The `bin/` directory is populated automatically.
3. Right-click `GitTestApp.java` → Run As → Java Application.

## How to Compile and Run (CLI / javac)

```bash
# From the project root
javac -d bin src/com/coderscampus/GitTestApp.java
java -cp bin com.coderscampus.GitTestApp
# Output: This is just a Git test
```

Java 11 or later is required.

## Notes for AI Assistants

- **Scope**: This is a teaching/demo project. Avoid over-engineering; keep changes minimal and educational.
- **No test suite**: There are no unit tests. If asked to add tests, JUnit 5 is the conventional choice for Java projects of this type.
- **No build tool**: If a build tool is needed, Maven is preferred for educational Java projects; add a `pom.xml` only when explicitly requested.
- **IDE files**: The `.classpath`, `.project`, and `.settings/` files are intentionally tracked — do not delete or gitignore them without confirmation.
- **Single source file**: The entire application is one file. New classes should be placed under `src/com/coderscampus/` and follow the existing package structure.
