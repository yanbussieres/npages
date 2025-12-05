---
layout: default
title: Home
---

# Welcome to NPages

This is a personal note-taking site for organizing development notes and linking to code snippets on GitHub.

## Recent Notes

{% for note in site.notes %}
- [{{ note.title }}]({{ note.url | relative_url }})
{% endfor %}

## How to Add Notes

1. Create a new markdown file in the `_notes` directory
2. Add front matter with `title` and optional `subject` tags
3. Write your notes using Markdown
4. Link to GitHub code using standard markdown links

### Example GitHub Code Link

You can link to specific lines of code on GitHub like this:

[ConvexAuthState.tsx lines 190-232](https://github.com/get-convex/convex-backend/blob/3d599861c91511d47f2bb4a8f85d958c2636b680/npm-packages/convex/src/react/ConvexAuthState.tsx#L190-L232)

## Organizing Notes by Subject

Notes are organized in the `_notes` directory. You can use subdirectories to organize by subject:
- `_notes/react/`
- `_notes/typescript/`
- `_notes/architecture/`
- etc.
