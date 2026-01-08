# PR Commenter Action

A reusable composite action that posts a comment to a pull request.

## Inputs

- `github-token` (required): Token with `pull-requests:write` or `issues:write` permissions.
- `message` (required): Comment body (Markdown supported).
- `pull-request-number` (optional): PR number. If omitted, the action uses the current `pull_request` event.
- `repository` (optional): `owner/repo` to comment on. Defaults to the current repository.

## Example usage

```yaml
permissions:
  pull-requests: write

steps:
  - name: Comment on this PR
    uses: ./.github/actions/pr-commenter
    with:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      message: |
        Thanks for the update! I'll review shortly.
```

## Example usage from another repository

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

## Example usage (manual test)

```yaml
on:
  workflow_dispatch:
    inputs:
      pull-request-number:
        description: "PR number to comment on"
        required: true
      message:
        description: "Comment to post"
        required: true

jobs:
  comment:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - uses: ./.github/actions/pr-commenter
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          pull-request-number: ${{ inputs.pull-request-number }}
          message: ${{ inputs.message }}
```
