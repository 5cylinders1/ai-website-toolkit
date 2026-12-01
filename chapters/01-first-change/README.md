# Make Your First Website Change with AI

The shop used to open at 9 on Saturday. Starting this week it opens at 10 and stays open until 2. A customer can find its hours under **Workshop hours** and **Plan a consultation**. Update both so the customer gets the same answer wherever they look.

## Start the example

1. Extract the toolkit ZIP. Open `chapters/01-first-change/starter` in the extracted folder. This is your working project. If you cloned the toolkit with Git instead, copy the entire starter folder, including its hidden files, outside that clone before beginning.
2. Open a terminal in your starter folder. Use Git and Node.js 24 LTS, version 24.22.3 or later in that line. Check with `git --version`, `node --version`, and `npm --version`. In Windows PowerShell, use `npm.cmd` in place of `npm` if PowerShell blocks the npm script.
3. Run `npm ci` in the same folder as `package.json`. Then run `npm run dev`. Open the **Local** address printed in the terminal, usually `http://localhost:4321`. Keep this terminal running. The browser should show the old Saturday hours twice.
4. Open a second terminal in your starter folder. Run the commands below one at a time to save your starting point. If Git asks for your name and email, set them in this project with `git config user.name "Your Name"` and `git config user.email "your-name@example.com"`, using the identity you want attached to the commits. Then repeat the commit command.

```sh
git init
git add .
git commit -m "Save the original workshop hours"
```

## Make the change

Open your chosen assistant in your starter folder and use [the three prompts](prompts.md), one at a time. After the edit, check the page yourself. Under each of the two headings you should see **Saturday 10 am to 2 pm**. The weekday line should still say **Monday to Friday 9 am to 5 pm** and Sunday should still say **Sunday closed**. On a small screen the two sections stack. Scroll down to check both.

Run `git diff` in your working project. Check the two changes in `src/pages/index.astro`. Then save the new hours.

```sh
git add src/pages/index.astro
git commit -m "Update Saturday workshop hours"
```

To practice returning to the old hours, run `git status --short`. In this exercise an empty result means you have saved your edits. Confirm with `git log -1 --oneline` that your latest commit is the Saturday hours edit. Run `git revert --no-edit HEAD` to make a new commit that brings back the old hours. Refresh the page and check both sections. Your edit and the reversal will both appear in `git log --oneline`.

## Ask for a repeatable check

Both of the example projects include a read-only skill named `check-shop-hours`. Open a new assistant session in your working project if you copied it while a session was running. In Codex use `$check-shop-hours`. In Claude Code use `/check-shop-hours`. Give the skill the hours you expect on the page. Compare its report with both sections in your browser.

## If your results differ

- **Only one entry changed.** Ask the assistant to locate the second visible mention. Use the page headings when describing the mismatch. Rerun the review prompt before saving.
- **The browser shows the old page.** Check which working folder your preview terminal is serving. Open the Local address it printed, refresh, then compare the two sections.
- **You need a reference.** Open [the finished homepage source](finished/src/pages/index.astro). To run the finished project, stop the starter server with Ctrl+C, open a terminal in `finished`, and run `npm ci` followed by `npm run dev`. The finished folder shows the edit before the reversal.
