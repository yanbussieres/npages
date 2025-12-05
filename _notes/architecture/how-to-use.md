---
title: "How to Use This Note-Taking System"
subject: Getting Started
date: 2025-12-05
---

# How to Use This Note-Taking System

This guide explains how to effectively use this note-taking system for organizing your development notes.

## Creating a New Note

1. Navigate to the `_notes` directory
2. Create a new markdown file (e.g., `my-note.md`)
3. Add front matter:
   ```yaml
   ---
   title: "Your Note Title"
   subject: Topic Name
   date: YYYY-MM-DD
   ---
   ```
4. Write your content in Markdown

## Organizing Notes

Organize notes by creating subdirectories:
- `_notes/react/` - React-related notes
- `_notes/typescript/` - TypeScript notes
- `_notes/architecture/` - Architecture patterns
- `_notes/algorithms/` - Algorithm implementations
- etc.

## Linking to GitHub Code

The primary purpose of this system is to document and link to interesting code patterns on GitHub.

### Linking to a Specific File

```markdown
[Filename](https://github.com/user/repo/blob/commit-hash/path/to/file.ext)
```

### Linking to Specific Lines

```markdown
[Filename (lines X-Y)](https://github.com/user/repo/blob/commit-hash/path/to/file.ext#LX-LY)
```

### Pro Tips

- Use commit hashes instead of branch names for permanent links
- Add context about why the code is interesting
- Tag related notes with similar subjects
- Include your own analysis and takeaways

## Examples

See the example note in `_notes/react/example-convex-auth-state.md` for a complete example.
