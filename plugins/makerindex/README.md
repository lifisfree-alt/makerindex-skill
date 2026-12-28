# MakerIndex

[MakerIndex](https://makerindex.dev) is an index of software from independent makers and small teams. This plugin is for people who make websites and tools: it checks your own website from outside, helps you fix what the check finds, and lists a tool you made.

It contains two skills and nothing else. Nothing runs in the background, and it never asks for a password, key or token.

MakerIndex also has a connector for Claude. The connector searches the index for software. This plugin works on your own site and your own listing, and does not need the connector.

## What you can ask

- "Check https://my-site.example with MakerIndex and help me fix what it finds." The check needs no account.
- "Publish my tool to MakerIndex."
- "Add the MakerIndex badge to my README."
- `/makerindex:makerindex-fix`, followed by one finding you copied from a [MakerIndex site check](https://makerindex.dev/makers/check).

Claude can start the `makerindex` skill when you mention MakerIndex. `makerindex-fix` runs only when you call it.

## What it does in your project

Claude shows you every change first and waits for your approval.

- **Listing a tool with a GitHub repository:** adds `makerindex.json` (the card) and a GitHub Actions workflow named `makerindex.yml`. You copy the workflow text from the [MakerIndex docs](https://makerindex.dev/docs/api#publishing-title) and paste it to Claude, which reads it before saving it. You approve the commit and push.
- **Listing a tool without one:** writes the card text. You enter it at [makerindex.dev/submit](https://makerindex.dev/submit) with your own sign-in.
- **Proving ownership:** puts the tag or one-line file you copied from MakerIndex in your site.
- **Fixing a finding:** edits the file where the problem is, one finding at a time.
- **Badge:** adds a small link or picture to your site or README, only if you say yes. The picture loads from makerindex.dev, so your visitors' browsers contact it.

## What it sends, and where

The skills contact one service, `makerindex.dev`, which we run. They do not send your code.

| When | What is sent |
|---|---|
| You ask for a site check | The public address of the page and the language for the answer, to `https://makerindex.dev/api/v1/check`. MakerIndex then opens that page, its `robots.txt` and its sitemap from outside, along with other public settings such as its email records. |
| The GitHub workflow runs (when `makerindex.json` changes, on a release, or when you start it) | `makerindex.json` and a short-lived token from GitHub that identifies the repository, to `https://makerindex.dev/api/v1/publish`. This happens in your repository on GitHub, not on your computer. |

The address and the result of a site check are not stored. To apply the limit of 10 checks a minute and 50 a day, MakerIndex keeps a count under a scrambled value made from your IP address and the date, and deletes it after 7 days. The card you publish is public, and it stays until you hide it or ask for it to be removed. See the [privacy policy](https://makerindex.dev/privacy).

## Good to know

- Listing is free, and payment never changes the order of results.
- The site check reports what can be seen from outside on that day. Passing it does not mean a site is secure, and it does not promise that search engines or AI assistants will show it.
- Only check sites and publish tools that are yours.

## Help

If a check is refused or over the limit, wait and try again, or run it at [makerindex.dev/makers/check](https://makerindex.dev/makers/check). For anything else, see [support](https://makerindex.dev/support) or write to hello@makerindex.dev.

## License

MIT. The MakerIndex name and logo are not covered by it.
