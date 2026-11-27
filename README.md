# Iss

A primitive issue tracker for OSS work.

It's not meant to be a long term issue log, though git gives you that for free.

## Supported Trackers

Paste one of these as the `url` and `tools/iss` shows its live status:

| Tracker | Example `url` | Status |
| --- | --- | --- |
| GitHub issue or PR | `https://github.com/owner/repo/issues/12`<br>`https://github.com/owner/repo/pull/34` | open, closed, merged (through `gh`) |
| GitLab issue or MR, on any instance | `https://gitlab.freedesktop.org/mesa/mesa/-/issues/12`<br>`https://gitlab.gnome.org/GNOME/gtk/-/merge_requests/34` | open, closed, merged |
| Forgejo or Gitea issue or PR, on any instance | `https://codeberg.org/owner/repo/issues/12`<br>`https://codeberg.org/owner/repo/pulls/34` | open, closed, merged |
| Bugzilla, on any instance | `https://bugzilla.mozilla.org/show_bug.cgi?id=123456` | the bug's status, or its resolution once resolved |
| Launchpad | `https://bugs.launchpad.net/ubuntu/+source/mesa/+bug/123456` | the bug's status in that project |
| Debian BTS | `https://bugs.debian.org/123456` | open, forwarded, fix pending, fixed, done |
| SourceHut todo | `https://todo.sr.ht/~owner/tracker/12` | the ticket's status, or its resolution once resolved |
| Patch on Patchwork, on any instance | `https://patchwork.kernel.org/project/linux-input/patch/20261103091500.12345-1-you@example.com/` | the patch's state, like new, changes requested, accepted |
| Patch on lore | `https://lore.kernel.org/all/20261103091500.12345-1-you@example.com/` | sent, or replied once someone else answers it |
| Patch on another mailing list (lists.freedesktop.org, lists.sr.ht) | `https://lists.freedesktop.org/archives/wayland-devel/2026-November/012345.html` | sent |

Replies on lore count anywhere under your message in its thread, so a reply to one patch of a series counts for its cover letter. The other mailing lists have no state to ask for, so a patch there stays `sent`. Trackers are asked without logging in, except GitHub through `gh`, so private projects show `?`, like any other tracker.

## Getting started

```sh
git clone https://github.com/faetalize/iss
iss/tools/iss
```

The first run asks where your issues should live and whether to sync them to a private GitHub repo. Your issues stay in their own repo, so `git -C iss pull` updates the tool without touching them. iss remembers where they are in `.issues-path` next to the tool, and keeps everything else of its own in `.iss/` in your issues repo, so it syncs with them.

You need Python 3 and git.
For GitHub specifically, you need the [`gh`](https://cli.github.com/) CLI. Log in with `gh auth login` if you track GitHub issues or PRs.

## Structure

One folder per issue.

`<project>-<slug>/`

Each folder has one `README.md`, plus whatever files the issue needs (repros, patches, logs, screenshots). The README starts with:

```
---
url:
---

# Title
```

* url: the issue, MR or PR once it's filed, or the lore link for a patch sent by email. An MR or PR doesn't need an issue first. Empty while it's a draft. Filing means pasting the link here, nothing else.
* more `url:` lines: link the MR that fixes the issue, or the issue behind an MR. The first `url:` sets the status, the others show under it with their own.
* hold: add `hold: true` for something parked on purpose.

Below that, write whatever is useful: the draft write-up before filing, notes the issue doesn't have after. Don't record the status or the title's tracker state. `tools/iss` fetches them.

To point at another issue, use its URL, or `../<folder>/` for a draft.

## Tools

`tools/iss` starts a local web page at http://127.0.0.1:8765/ (the next free port if that's taken) and opens it in the browser. New (or `n`) starts a draft, or paste a link there to fill in the title and folder name. Drop files on an issue, pick them with Add files, or paste a screenshot to add them to its folder. While you're editing the README, they're also linked where the cursor is. On an issue, the link button next to its url (or `l`) adds a link, and the × next to a linked one removes it.

The page reloads itself when `tools/iss.html` changes, and the server restarts itself when `tools/iss` does, after an edit or a `git pull`. The page waits while you have unsaved text, and keeps working across the restart; a version of `tools/iss` that doesn't start, like one caught halfway through a pull, leaves the old one running.

`tools/iss list` prints the issues in the terminal, `tools/iss new <project>-<slug>` starts a draft, `tools/iss new <url>` starts one that's already filed, with its title and folder name taken from the tracker (add a name after the url to pick your own), `tools/iss delete <folder>` deletes one, and `tools/iss link <folder> <url>` and `tools/iss unlink <folder> <url>` add and remove links. Statuses aren't stored: every tracker is asked at once, and each one fills in as it answers.

## Your own GitHub repos

Setup also asks whether iss should manage your own GitHub repos. Say yes and the page gets views: each one is a name and a few GitHub searches you write, run live every time you open it and paged like GitHub's own lists. Nothing is cached, and nothing is fetched until you make a view. You can turn this on or off later from the command palette (`Ctrl K`).

Views live in `.iss/views.json` in your issues repo, so they sync with your issues. The switcher at the top of the list (or `v`) lists your issues, your views, and folders to group them in. Make a view or a folder at its bottom, edit one with its pencil, and drag a view onto a folder to move it in, or out of it to move it back:

* Searches: GitHub search syntax, one search per line. A view shows every line's results together, each issue once, so a line per thing to look for works like an OR. Every line needs `repo:`, `user:`, `owner:` or `org:`, and so does each side of an `OR` in it, since GitHub's own OR outside brackets splits the whole line. Issue fields work too, like `field.priority:Urgent,High`, `no:field.effort` or `status:"In review"`.
* Group by, Sort by: a single select field like Priority, the type, status, milestone, repository (when every search names its `repo:`), issue or PR, or open or closed. Labels and assignees aren't there, since an issue can have several.
* Then: newest, oldest, recently updated or most commented, and the other way around.

GitHub's search can only sort by those last few, so iss walks the rest: sorting by priority is a search for the Urgent ones, then one for the High ones, and so on, then one for those without a priority, each sorted by GitHub and shown one after another. That's the whole result in order, and only the part you look at is fetched. Grouping works the same way, with a heading at each value. Each of those searches reaches at most 1,000 results, GitHub's limit.

A few searches that help with sub-issues and dependencies: `no:parent-issue` leaves sub-issues out and `no:sub-issue` leaves parents out (singular: GitHub ignores `no:sub-issues`), and `is:blocked`, `-is:blocked` and `is:blocking` pick by dependencies.

`-linked:open-issue` is iss's own term, for PRs that no open issue carries: a PR that an open issue closes is that issue's work and shows on its row, so it's left out, while a PR with no issue, or whose issues are all closed, stays. GitHub's search can't tell those apart, so iss asks for the PRs without the term and leaves out the carried ones itself, and the count of a search like that is only exact once it's all loaded.

A search that already picks a value of what the view groups or sorts by, like `field.priority:High` in a view sorted by priority, isn't allowed: GitHub keeps only the last of two values for the same thing.

Typing in the filter box while a view is open adds to its searches. Each issue shows its status, type, fields, labels and milestone, the PRs that close it (an open one in color), the open issues it's blocked by or blocks, its parent issue, and how many of its own sub-issues are done; the dot is its state on GitHub, like your issues' dots. Pick one and set its status, type, a field, its milestone or its labels from the keyboard (`1` to `9`); labels toggle one at a time, with the picker staying open. Anything else opens it on GitHub (`o`). An issue you change stays in place until you refresh the view.

Issue fields, issue statuses and the search that reads them are GitHub previews, so they may still change.

## License

GPL-3.0, see [LICENSE](LICENSE).
