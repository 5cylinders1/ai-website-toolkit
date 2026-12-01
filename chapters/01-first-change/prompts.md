# Prompts for the Saturday hours exercise

Start Codex or Claude Code in your copy of the starter project. Paste one prompt at a time. The next step depends on what you see.

## 1. Find the old hours

```text
Read the homepage source. Find every place a visitor sees ‘Saturday 9 am to noon’. Tell me the file and the two places on the page. Leave the files as they are.
```

Expect the assistant to identify `src/pages/index.astro` and both headings, Workshop hours and Plan a consultation.

## 2. Make the edit

```text
Change the two visible mentions of ‘Saturday 9 am to noon’ to ‘Saturday 10 am to 2 pm’. Keep all other hours and wording as they are. Show me which file you changed. Leave the change uncommitted so I can review it.
```

Open the local preview and read both sections.

## 3. Review the result

```text
Review the current changes. Tell me how many visible mentions of the new Saturday hours are in the homepage source, whether the old hours still appear there, and whether anything else changed. Leave the files and Git history as they are.
```

Expect two visible mentions of the new hours and zero of the old hours in the homepage source. Check `git diff` before making your commit.
