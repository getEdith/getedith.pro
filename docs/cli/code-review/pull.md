# `ed code-review pull`, `files`, `changes`, `comment` and `review`

Read one pull request or checkout, and answer on GitHub. The iPhone app uses
these commands for its Code Review page.

```sh
ed code-review pull example/app 41 --json
ed code-review files example/app 41
ed code-review files example/app 41 --file Sources/Search.swift
ed code-review changes ~/code/storefront --json
ed code-review comment example/app 41 --yes -- "Looks good to me"
ed code-review review example/app 41 --decision approve --yes
```

They need the enabled Code Review extension. All but `changes` use the GitHub
CLI signed in to github.com on this Mac.

| Command | What it reads or changes |
| --- | --- |
| `pull` | Title, text, branches, size, merge state, `checks`, latest `reviews`, `comments` and line `threads` |
| `files` | Every changed file with its changed lines, up to 1,000 files |
| `changes` | The difference between a worktree and its last commit, new files included |
| `comment` | Posts a comment. `--file`, `--line`, `--side` and `--commit` place it on a changed line, `--reply-to` answers a thread |
| `review` | Posts a review with `--decision approve`, `changes` or `comment`. `--commit` ties it to the commit that was read |

`files` and `changes` print the same JSON: `path`, `previousPath`, `status`,
`additions`, `deletions`, `patch` and `reason`. `patch` holds the hunks of a
unified diff. It is missing when the file is `binary`, or `large` when it does not
fit with the others; read that file alone with `--file`.

`comment` and `review` only say what they would do until you add `--yes`. Others
see what they post. Put the text after `--` so a leading dash stays text.
A long text can be split into several arguments; they are joined as they are.

`changes` accepts `--machine <name>` for a connected machine.

[CodeReview commands](./README.md) · [CLI index](../README.md)
