# PuzzlePress — Free Puzzle Booklet Maker

A free, browser-based puzzle and activity-book creator. No account, API key, paid service, or build step is required.

## Features
- Generate randomized mazes with adjustable grid sizes.
- Use PuzzlePress AI Studio (Cloudflare Workers AI) to create cover concepts, quiz games, puzzle themes, word lists, and creative ideas.
- Play AI-generated multiple-choice quizzes and add printable versions with answer keys to a booklet.
- Create themed word searches from your own word lists.
- Generate Sudoku puzzles.
- Design a front and back cover with custom title, subtitle, publisher, colors, and artwork.
- Add pages, reorder them, remove them, and preview the booklet.
- Export using your browser's **Print → Save as PDF** workflow.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. After the deployment finishes, the site will be available at:
   `https://TTUS8907508605439686.github.io/puzzle-booklet-maker/`

Everything runs locally in the browser. Your puzzle content is not uploaded to a server.

## PDF export tips
Choose US Letter paper, portrait orientation, 100% scale, and enable background graphics. The print dialog's paper setting controls the actual output paper size.


## PuzzlePress AI
The public GitHub Pages site calls the separate Cloudflare Worker at `https://puzzlepress-ai.titusf2014.workers.dev/api/ai`. The Worker uses the Cloudflare Workers AI binding and the `@cf/qwen/qwen3.8-27b` model. No Cloudflare API token is placed in the browser or repository.

AI generation uses Cloudflare Workers AI. Usage is subject to the limits and pricing on your Cloudflare account; check the [Workers AI pricing page](https://developers.cloudflare.com/workers-ai/platform/pricing/) before heavy use. The current AI Studio generates text-based cover concepts, coordinated colors, quiz content, and puzzle ideas; it does not yet generate custom image files.
