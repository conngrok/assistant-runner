# assistant-runner

Runs the Fife Gazette assistant on GitHub's schedule. This repo is public only so the Actions minutes are free.
It contains **no code, no data and no secrets**: the workflow checks out a private repo using an encrypted secret, runs the bot once, and exits.

## One-time step (needs the GitHub website)

The workflow file could not be added automatically, because the saved token cannot write to `.github/workflows`. To switch it on:

1. Open `workflow-to-install/assistant.yml` in this repo.
2. Click the pencil (Edit this file).
3. In the file-name box at the top, change the path to `.github/workflows/assistant.yml` (type the slashes, GitHub creates the folder).
4. Click **Commit changes**.

Then open the **Actions** tab, pick **Assistant**, and press **Run workflow** once to test it.

## Notes

- Runs about every 5 minutes (GitHub can run scheduled jobs late), plus on demand.
- Quiet logs: no message text is ever printed here.
- A `keepalive.txt` commit about once a month stops GitHub from switching the schedule off after 60 days of inactivity.
