# MakerIndex

[MakerIndex](https://makerindex.dev) is an index of software from independent makers and small teams. This plugin finds software in that index for you. If you make websites or tools, it also checks your own website from outside, helps you fix what the check finds, and lists a tool you made.

It contains two skills and one connection to MakerIndex. The connection only searches and reads the index, and needs no login. The plugin never asks for a password, key or token.

MakerIndex is also in Claude's connector directory. That is the same connection, so you do not need to add both. If you have both, Claude Code uses one of them.

## What you can ask

- "Find an app on MakerIndex that tracks club dues."
- "Check https://my-site.example with MakerIndex and help me fix what it finds." The check needs no account.
- "Publish my tool to MakerIndex."
- "Add the MakerIndex badge to my README."
- `/makerindex:makerindex-fix`, followed by one finding you copied from a [MakerIndex site check](https://makerindex.dev/makers/check).

Claude can start the `makerindex` skill when you mention MakerIndex. `makerindex-fix` runs only when you call it.

## What it does in your project

Claude can edit files in your project. If you ask it to fix everything, it may edit first and then tell you what it changed, so look over the changes before you commit. The skills tell Claude to ask you before it commits, pushes or publishes anything.

- **Listing a tool with a GitHub repository:** adds `makerindex.json` (the card) and a GitHub Actions workflow named `makerindex.yml`. You copy the workflow text from the [MakerIndex docs](https://makerindex.dev/docs/api#publishing-title) and paste it to Claude, which reads it before saving it. You approve the commit and push.
- **Listing a tool without one:** writes the card text. You enter it at [makerindex.dev/submit](https://makerindex.dev/submit) with your own sign-in.
- **Proving ownership:** puts the tag or one-line file you copied from MakerIndex in your site.
- **Fixing a finding:** edits the file where the problem is. `makerindex-fix` works on one finding at a time.
- **Badge:** adds a small link or picture to your site or README, only if you say yes. The picture loads from makerindex.dev, so your visitors' browsers contact it.

## What it sends, and where

The plugin contacts one service, `makerindex.dev`, which we run. It does not send your code or your conversation.

| When | What is sent |
|---|---|
| You look for software, open a card or ask about a link | The search words and filters, the card's name, or the link, to `https://makerindex.dev/mcp`. |
| You ask for a site check | The public address of the page and the language for the answer, to `https://makerindex.dev/api/v1/check`. MakerIndex then opens that page, its `robots.txt` and its sitemap from outside, along with other public settings such as its email records. |
| The GitHub workflow runs (when `makerindex.json` changes, on a release, or when you start it) | `makerindex.json` and a short-lived token from GitHub that identifies the repository, to `https://makerindex.dev/api/v1/publish`. This happens in your repository on GitHub, not on your computer. |

MakerIndex keeps the search words, without who asked, and deletes them after 180 days. It keeps only the counts. Links you ask about are not stored.

The address and the result of a site check are not stored. To apply the limit of 10 checks a minute and 50 a day, MakerIndex keeps a count under a scrambled value made from your IP address and the date, and deletes it after 7 days. The card you publish is public, and it stays until you hide it or ask for it to be removed. See the [privacy policy](https://makerindex.dev/privacy).

## Good to know

- Listing is free, and payment never changes the order of results.
- Cards are written by makers or summarized from public information. Being listed does not mean a tool is safe.
- The site check reports what can be seen from outside on that day. Passing it does not mean a site is secure, and it does not promise that search engines or AI assistants will show it.
- Only check sites and publish tools that are yours.

## Help

If a check is refused or over the limit, wait and try again, or run it at [makerindex.dev/makers/check](https://makerindex.dev/makers/check). For anything else, see [support](https://makerindex.dev/support) or write to hello@makerindex.dev.

## License

MIT. The MakerIndex name and logo are not covered by it.
