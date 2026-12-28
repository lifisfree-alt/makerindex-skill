# MakerIndex plugin

One connection and two skills for your AI:

- The connection searches [MakerIndex](https://makerindex.dev), an index of software from independent makers. You just say: "Find an app on MakerIndex that tracks club dues". It only reads, and needs no login.
- `makerindex` publishes your own tool to [MakerIndex](https://makerindex.dev/makers), keeps its card up to date and checks your site. You just say: "Publish my tool to MakerIndex", or "Attach my site to MakerIndex" to do the card, the site check and the fixes in one go.
- `makerindex-fix` works through one finding from a [MakerIndex site check](https://makerindex.dev/makers/check). It runs only when you call it.

## Claude Code

```
claude plugin install makerindex
```

Start a new session, or type `/reload-plugins`, to use it.

If your version of Claude Code can't find it, add this repository first:

```
claude plugin marketplace add lifisfree-alt/makerindex-skill
claude plugin install makerindex@makerindex
```

Added it from this repository before? Get the new version:

```
claude plugin marketplace update makerindex
claude plugin update makerindex@makerindex
```

## Codex

Copy the two folders in `plugins/makerindex/skills` to `~/.agents/skills` (on Windows `%USERPROFILE%\.agents\skills`). To get a new version, copy them again. To search for software too, [add the connection](https://makerindex.dev/connect).

Copy the whole `makerindex-fix` folder, not only `SKILL.md`. The file in its `agents` folder keeps Codex from starting it on its own.

## Other AIs

Ask your AI to read https://makerindex.dev/docs/agents. It is the `makerindex` guide in one page.

## Fix one finding

Open your project, call the skill and paste one finding you copied from your MakerIndex result. In Claude Code, type `/makerindex:makerindex-fix`. In Codex, type `$makerindex-fix`.

- Explains the finding and tells you which file or setting to change.
- Shows you the text before and after, and edits the file only after you approve. You commit and deploy it yourself.
- After you deploy, ask it to check again. It tells you what the free check does, runs it once you say yes, and reports whether that finding is fixed. It sends only your public address and your language.

## Publish and check

- Writes the tool card (`makerindex.json`) from your README and site, and adds a GitHub Actions workflow that keeps the card up to date when you release. You copy the workflow from the [MakerIndex docs](https://makerindex.dev/docs/api#publishing-title), and approve the change once.
- For tools without a repository, writes the card text. You enter it on the MakerIndex site with your own sign-in. The skills never ask for a password, key or token.
- Runs the free MakerIndex site check (can AI and search crawlers read the page, basic security settings), then fixes what it lists. It shows you each change first and leaves the optional items for you to decide. The address and the result are not stored.
- Never posts to other communities for you. It can write drafts you post yourself.

Listing is free forever. See https://makerindex.dev/free-forever.

## License

MIT. See [LICENSE](LICENSE). The MakerIndex name and logo are not covered by it.
