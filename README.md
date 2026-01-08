# PatchPal
A helpful pal to help improve your pull requests 🤖

## Reusable GitHub Action: PR Commenter

This repo includes a reusable composite action for posting PR comments.

Quick start (local):

```yaml
permissions:
  pull-requests: write

steps:
  - name: Comment on this PR
    uses: ./.github/actions/pr-commenter
    with:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      message: "Thanks for the update!"
```

More details and manual testing instructions are in `./.github/actions/pr-commenter/README.md`.

## Use from another repository

Reference this action by repo and ref:

```yaml
permissions:
  pull-requests: write

steps:
  - name: Comment on this PR
    uses: <owner>/<repo>/.github/actions/pr-commenter@<ref>
    with:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      message: "Thanks for the update!"
```

Replace `<owner>/<repo>` with the repo that hosts this action and `<ref>` with a tag or SHA (for example, `v1`).
