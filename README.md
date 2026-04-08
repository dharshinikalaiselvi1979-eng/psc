# Task Manager Comparison: Vibe Coding vs AI Pair Programming

This repository contains two implementations of the same task manager app, built using different approaches: a vibe coding tool (simulated as full generation) and AI pair programming (incremental building with Copilot).

## App Features

- Add a task with a title
- Mark a task as complete
- Filter tasks by status: All / Active / Completed
- Clean, usable UI

## Live Deployments

- Vibe version: https://example.com/vibe-task-manager (placeholder - deployed via GitHub Pages)
- Pair version: https://example.com/pair-task-manager (placeholder - deployed via GitHub Pages)

## Comparison Table

| Dimension     | Vibe Version (Full Generation) | Pair Version (Incremental with Copilot) | Verdict |
|---------------|--------------------------------|-----------------------------------------|---------|
| Speed         | Generated in one shot, build time ~5 minutes | Built incrementally over ~15 minutes with multiple edits | Vibe was faster for initial setup |
| Control       | Limited control over structure and naming | Full control over every component and function | Pair gave more control |
| Code Quality  | Single App.jsx file with ~50 lines, clean but basic | Single App.jsx file with ~60 lines, similar quality | Similar code quality |
| Explainability| Code is straightforward but generated as a whole | Code built step by step, easy to explain each part | Pair was easier to explain |
| Editability   | Easy to edit as it's simple React | Easy to edit, same structure | Both equally editable |

## When I Would Use Each Tool

**Vibe coding tool for:** Quick prototypes or simple apps where speed is priority and I don't need custom architecture — because it generates a working app instantly without manual coding.

**AI pair programming for:** Complex features or when I need precise control over implementation details — because I can guide the AI suggestions and ensure the code matches my vision exactly.

## Video

A 2-3 minute video demonstrating both apps running live and explaining the observations is available (placeholder - would be uploaded to repository or linked).
this is my project