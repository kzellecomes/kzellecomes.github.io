# Kzel Lecomes portfolio

My one-page portfolio website. It is plain HTML, so there is nothing to install or build.

## What's in this folder

- `index.html` is the whole page: layout, styles and content.
- `images/` holds every photo, screenshot, certificate and logo.
- `videos/` holds the video samples (`.mp4`) and their cover images (`.jpg`).

## How to edit it yourself on GitHub

1. Open your repository on github.com and click `index.html`.
2. Click the pencil icon (Edit this file).
3. Press Ctrl+F and search for `EDIT YOUR CONTENT HERE`. All the content lists start there.
4. Change the text between the quotes. Keep the quotes, commas and brackets as they are.
5. Click **Commit changes**. Your live site updates in a minute or two.

### Common edits

| I want to… | Search for | What to do |
|---|---|---|
| Change a service | `const services` | Edit the title or description in quotes |
| Add a project card | `const more` | Copy one line and change its name, text and year |
| Add photos to a project gallery | `const G` | Copy a line like `['images/oa-heavy-results.jpg','Open Arms Cleaning: ...'],` and change the file name and caption |
| Change a project's pop-up text | `const INFO` | Edit the role, title, description or bullet points |
| Add a video | `const vids` | Copy a line, then change the file name (without .mp4) and caption |
| Add a job | `const jobs` | Copy a line: dates, role, company, one-line description |
| Add a tool | `const tools` | Add a name in quotes, separated by commas |
| Add a certificate | `certs:` | Copy a line and change the image and caption |
| Change the headline or About text | `<h1>` or `Hi, I'm Kzel` | Edit the words between the tags |

### Adding a new photo or video

1. In your repository, open the `images` folder (or `videos`).
2. Click **Add file › Upload files** and drop the file in.
3. Use a short name with no spaces, like `cmc-homepage.jpg`.
4. Add it to the right list in `index.html` (see the table).

Keep photos under about 500 KB and videos under about 10 MB so the site stays fast. Free tools like Squoosh (squoosh.app) shrink photos, and HandBrake shrinks videos.

## Tips

- If something breaks after an edit, a quote or comma is usually missing. Open the repository's **History**, view the last working version, and copy it back.
- Check the site on your phone after every change.
