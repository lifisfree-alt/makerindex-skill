# MakerIndex skill

A skill that lets your AI publish your own tool to [MakerIndex](https://makerindex.dev/makers), keep its card up to date, and check your site. Then you just say: "Publish my tool to MakerIndex", or "Attach my site to MakerIndex" to do the card, the site check and the fixes in one go.

## Claude Code

```
claude plugin marketplace add lifisfree-alt/makerindex-skill
claude plugin install makerindex@makerindex
```

## Codex

Copy `plugins/makerindex/skills/makerindex` to `~/.agents/skills/makerindex` (on Windows `%USERPROFILE%\.agents\skills\makerindex`).

## Other AIs

Ask your AI to read https://makerindex.dev/docs/agents. It is the same guide in one page.

## What it does

- Writes the tool card (`makerindex.json`) from your README and site, and adds a GitHub Actions workflow that keeps the card up to date when you release. You approve the change once.
- For tools without a repository, uses an agent key from your MakerIndex dashboard.
- Runs the free MakerIndex site check (can AI and search crawlers read the page, basic security settings), then fixes what it lists. It shows you each change first and leaves the optional items for you to decide. The address and the result are not stored.
- Never posts to other communities for you. It can write drafts you post yourself.

Listing is free forever. See https://makerindex.dev/free-forever.

## License

MIT. See [LICENSE](LICENSE). The MakerIndex name and logo are not covered by it.
