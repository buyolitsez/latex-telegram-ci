# latex-telegram-ci

Reusable GitHub Actions workflow: builds `main.tex` (and a latexdiff PDF against the last sent version) and sends both PDFs to Telegram.

Usage in a paper repository, `.github/workflows/compile-and-send.yml`:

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
      # watched_paths: "main.tex defs.sty refs.bib sections/"   # default
      # xelatex: false                                          # default: true
    secrets:
      TELEGRAM_BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
      TELEGRAM_CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}
```

`TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are read from the environment `TELEGRAM_BOT_TOKEN` of the paper repository, or from its repository secrets passed as above.
