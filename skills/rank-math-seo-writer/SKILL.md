---
name: rank-math-seo-writer
description: >
  This skill should be used when the user asks to "write a Rank Math optimized article",
  "write an article for Rank Math", "get a green Rank Math score", "Rank Math SEO article",
  "bulk Rank Math articles", or gives one or more focus keywords and wants articles that pass
  Rank Math's SEO checks. Uses WriterGPT's Rank Math mode through the bundled WriterGPT connector.
metadata:
  version: "1.0.1"
---

# Rank Math SEO Writer

Write articles that follow Rank Math's on-page SEO checks, one at a time or in bulk, using
WriterGPT's Rank Math mode. WriterGPT (https://writer-gpt.com/?ref=claude-plugin) is a paid
service; pricing: https://writer-gpt.com/pricing?ref=claude-plugin.

Tell the user once, before the first generation, that the articles are written by WriterGPT's
AI model, run by WriterGPT (writer-gpt.com), not by Claude.

## Step 1 — Check the connection and plan

1. If the WriterGPT tools are not available, say in one or two lines that this plugin runs on
   WriterGPT, that the user can connect it from Claude's connector settings, and link the home URL.
   Stop there.
2. Call `get_usage` and `get_mcp_credits`. If a tool says a paid plan is required, say so plainly,
   link the pricing URL, and stop. Never retry around a plan error.

## Step 2 — Find the Rank Math mode

Call `list_gpt_modes` and pick the mode whose label or description is Rank Math. Use only the
returned id as `seo_mode`; never invent one. If no Rank Math mode is listed, tell the user and
offer the closest returned mode instead. Use `get_mode_checklist` to show what the mode checks
when the user asks.

## Step 3 — Collect the brief

For each article: focus keyword (required), plus optional word count, tone, audience, language,
and a saved template (`list_seo_templates` / `get_seo_template`). For bulk jobs accept a pasted
list, a CSV/spreadsheet, or one keyword per line; deduplicate and show the final numbered list.

## Step 4 — Confirm before spending credits

Generation uses the user's WriterGPT word quota and mode packs use MCP article credits. Before
calling `get_mode_prompt` or `generate_articles`, state in one message: number of articles, the
Rank Math mode, approximate total words, and remaining usage from Step 1. Wait for a clear "yes".

## Step 5 — Run and deliver

- Call `generate_articles` with the confirmed keywords, mode and settings; track it with `get_job`
  and report status briefly.
- Fetch results with `get_article` (or `list_articles`) and present a table: keyword, title,
  word count, link to the article in WriterGPT.
- For each article, list the Rank Math fields to paste: focus keyword, SEO title, slug and
  meta description.
- Offer to save the articles as Markdown/HTML files.

## What Rank Math checks

The mode targets focus keyword in the SEO title (near the start), meta description, URL, first 10% of content and subheadings; keyword density; content length; a number in the title; power and sentiment words; table of contents; short paragraphs; image alt text with the keyword; internal and external links. Do not claim a specific Rank Math score unless a tool
returns one — the final score is shown inside WordPress.

## Limits

This connector does not publish to WordPress; `list_wordpress_sites` only shows connected sites.
Publishing happens inside writer-gpt.com.
