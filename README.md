# NPages - Personal Note-Taking Site

A GitHub Pages site for taking notes on different subjects and linking to code on GitHub.

## Setup

This site uses Jekyll and is designed to be deployed on GitHub Pages.

### Local Development

1. Install Ruby and Bundler if you haven't already
2. Install dependencies:
   ```bash
   bundle install
   ```
3. Run the site locally:
   ```bash
   bundle exec jekyll serve
   ```
4. Visit `http://localhost:4000` in your browser

## Adding Notes

1. Create a new markdown file in the `_notes` directory
2. Add front matter at the top of the file:
   ```yaml
   ---
   title: "Your Note Title"
   subject: Topic Name
   date: YYYY-MM-DD
   ---
   ```
3. Write your notes in Markdown below the front matter
4. Commit and push to GitHub

### Organizing by Subject

You can organize notes into subdirectories within `_notes/`:
- `_notes/react/`
- `_notes/typescript/`
- `_notes/architecture/`
- etc.

## Linking to GitHub Code

Use standard Markdown links to reference specific lines of code on GitHub:

```markdown
[Filename (lines X-Y)](https://github.com/user/repo/blob/commit-hash/path/to/file.ext#LX-LY)
```

Example:
```markdown
[ConvexAuthState.tsx (lines 190-232)](https://github.com/get-convex/convex-backend/blob/3d599861c91511d47f2bb4a8f85d958c2636b680/npm-packages/convex/src/react/ConvexAuthState.tsx#L190-L232)
```

## Deployment

This site is automatically deployed to GitHub Pages using GitHub Actions when you push to the main branch.

### Setup GitHub Pages

1. Go to repository Settings
2. Navigate to Pages section
3. Under "Build and deployment":
   - Set **Source** to "GitHub Actions"
4. Push changes to the main/master branch

The GitHub Actions workflow will automatically build and deploy your site.

Your site will be available at: `https://[username].github.io/npages/`

### Manual Deployment

You can also trigger a deployment manually:
1. Go to the Actions tab in your repository
2. Select the "Deploy Jekyll site to Pages" workflow
3. Click "Run workflow"