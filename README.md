# Rank Math SEO Writer by MrTalhaMTS (Unofficial)

A Claude skill that writes articles structured around **Rank Math**'s on-page SEO checks. Give
Claude a focus keyword and it writes the article, then hands you the fields to paste into Rank
Math in WordPress. Made by MrTalhaMTS. Not affiliated with or endorsed by Rank Math.

## What it does

- Writes a complete article around one focus keyword, or works through a list of keywords one
  article at a time
- Follows Rank Math's basic, additional, title and content readability checks while it writes
- Gives you the focus keyword, SEO title, permalink slug and meta description, each within Rank
  Math's length limits
- Ends with a checklist of what it verified in the text, and what only you can finish in
  WordPress (images, real internal links, the final score)

Claude writes the articles itself. No other model or service is involved.

## What it runs, sends and fetches

Nothing. The plugin is a single Markdown instruction file: no connector, no MCP server, no hooks,
no scripts, no sign-in and no network calls. Everything you share stays in your Claude
conversation. See [PRIVACY.md](PRIVACY.md).

## Example prompts

- "Write a Rank Math optimized article for 'best CRM for small business'"
- "Write Rank Math SEO articles for these five keywords, one at a time: ..."
- "Check this draft against Rank Math's tests and fix what fails"

## Install

In Claude Code:

```
/plugin marketplace add MrTalhaMTS/rank-math-seo-writer
/plugin install rank-math-seo-writer@rank-math-seo-writer-marketplace
```

## Limits

The final Rank Math score is calculated inside WordPress, so the skill never promises a specific
score. It does not publish to WordPress.

## License

MIT. Rank Math is a trademark of its owner; this plugin is unofficial.
