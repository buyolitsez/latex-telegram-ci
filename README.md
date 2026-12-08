# latex-telegram-ci

A reusable GitHub Actions workflow for LaTeX papers. On every push that changes the manuscript it

- builds the main LaTeX file (`main.tex` by default);
- builds a [latexdiff](https://github.com/ftilmann/latexdiff) PDF against the last version that was sent, with a list of changed sections on its first page;
- publishes both PDFs as a GitHub Release (tag `pdf-<short sha>`), before and independently of Telegram, so the PDF is there even if Telegram is down or its secrets are missing or wrong;
- sends both PDFs to a Telegram chat, with the commits since the last sent version and a link to the release in the caption;
- sends an error message instead if the PDF fails to build.

The newest PDF is always at `https://github.com/<owner>/<repo>/releases/latest`.

The last sent commit is remembered by the `telegram-sent` tag in the paper repository.

## Setup

1. Create a Telegram bot with [@BotFather](https://t.me/BotFather) and add it to the chat that should receive the PDFs.
2. In the paper repository, add the secrets `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`, either as repository secrets or in an environment named `TELEGRAM_BOT_TOKEN`. Without them the workflow still builds the PDFs and publishes the release, and only leaves a warning that Telegram was skipped.
3. Add `.github/workflows/compile-and-send.yml` to the paper repository:

```yaml
name: Build LaTeX and send PDF

on:
  push:
    branches:
      - main
  workflow_dispatch:
    inputs:
      baseline_commit:
        description: "Optional commit SHA to compare main.tex against"
        required: false
        type: string

permissions:
  contents: write

jobs:
  build-and-send:
    uses: buyolitsez/latex-telegram-ci/.github/workflows/compile-and-send.yml@main
    with:
      title: "Paper title"
      baseline_commit: ${{ inputs.baseline_commit }}
    secrets:
      TELEGRAM_BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
      TELEGRAM_CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}
```

`contents: write` is needed to create releases and to move the `telegram-sent` tag.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `title` | required | Paper title shown in the Telegram caption |
| `root_file` | `main.tex` | Main LaTeX file in the repository root; the PDFs are named after it (`paper.tex` gives `paper.pdf` and `paper-diff.pdf`) |
| `watched_paths` | `defs.sty refs.bib sections/` | Space-separated paths watched in addition to `root_file`; a push that changes none of them is skipped |
| `xelatex` | `true` | Build with XeLaTeX; set to `false` for pdfLaTeX |
| `baseline_commit` | empty | For manual runs: the commit to diff against (by default, the previous commit that changed the manuscript) |

## Finding the chat id

Send a message to the chat with the bot in it (in groups, `/start@your_bot` works even with privacy mode on), then open

```
https://api.telegram.org/bot<TOKEN>/getUpdates
```

and take `message.chat.id`. Group ids are negative; supergroup and channel ids start with `-100`.
