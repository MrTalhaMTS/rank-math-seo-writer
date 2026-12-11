---
name: rank-math-seo-writer
description: >
  This skill should be used when the user asks to "write a Rank Math optimized article",
  "write an article for Rank Math", "get a green Rank Math score", "Rank Math SEO article",
  or gives one or more focus keywords and wants articles that follow Rank Math's on-page SEO
  checks, or wants an existing draft checked against them.
metadata:
  version: "1.1.0"
---

# Rank Math SEO Writer

Write articles that follow Rank Math's on-page SEO checks. You write the article yourself, in
this conversation. This skill uses no connector, no sign-in and no outside service, and it sends
nothing anywhere. It is unofficial and not affiliated with Rank Math.

## Step 1 - Collect the brief

For each article you need the **focus keyword** (required). Ask once, in one message, only for
what the user has not said: target word count (default 1,500), audience, tone, language, and
country or region. If the user gives a list of keywords, deduplicate it, show the numbered list,
and write the articles one at a time in that order.

If a web search tool is available, look at what currently ranks for the keyword to judge intent
and depth. Never copy wording from those pages, and never invent a source or a URL.

## Step 2 - Plan before writing

1. Decide the search intent (informational, commercial, transactional, navigational) and the
   reader's main question.
2. Draft the outline: one H1, H2s for the main sections, H3s under them, and a FAQ section.
3. Fix the four Rank Math fields first, because the article has to match them:
   - **Focus keyword**: exactly as the user gave it.
   - **SEO title**: 60 characters or fewer, focus keyword near the start, one number, one power
     word, and a positive or negative sentiment word where it reads naturally.
   - **Permalink slug**: lowercase, hyphenated, contains the focus keyword, 75 characters or fewer.
   - **Meta description**: 160 characters or fewer, contains the focus keyword, says what the
     reader gets.

## Step 3 - Write the article

Follow these checks while writing, without making the text read like a checklist.

**Basic SEO**
- Focus keyword in the SEO title, the meta description and the slug.
- Focus keyword in the first 10% of the content, ideally the first paragraph.
- Focus keyword appears in the body at a natural density of about 1% (roughly 1 to 1.5%). Use
  close variants and related terms as well. Never stuff.
- Content length matches the brief. Rank Math scores longer content higher, with full marks at
  2,500 words or more. Do not pad to reach a number.

**Additional**
- Focus keyword in at least one H2 or H3.
- A place for at least one image whose alt text contains the focus keyword. Write it as
  `[image: what to show | alt text]`. Do not invent image URLs.
- Internal links: mark 2 to 4 places as `[internal link: suggested page topic | anchor text]`.
- External links: cite real, authoritative sources only when you are sure they exist. Otherwise
  write `[external link: type of source to cite]`. At least one should be a followed link.

**Content readability**
- A table of contents after the introduction, listing the H2s.
- Short paragraphs: none longer than about 120 words.
- Use lists, tables or step-by-step blocks where they help the reader.

**Quality**
- Answer the reader's question in the first paragraph.
- Facts must be true. Do not invent statistics, quotes, studies, prices or product features. If
  a claim needs checking, mark it `[verify]`.
- End with a FAQ of 4 to 6 real questions with direct answers.

## Step 4 - Deliver

Return, in this order:

1. **Rank Math fields**: a table with focus keyword, SEO title (with character count), slug, and
   meta description (with character count).
2. **The article** in Markdown, starting from the H1.
3. **Check results**: a short list of the checks above that you verified against the text you
   wrote. Everything listed must be true. If a check fails, fix the text before sending.
4. **Finish in WordPress**: what only the user can do, namely add real images and alt text,
   replace the link placeholders, and read the final score in Rank Math.

Offer to save the article as a Markdown or HTML file. For a keyword list, deliver each article
this way before starting the next.

## Checking an existing draft

When the user shares a draft and a focus keyword, run the same checks, report each as pass or
fail with the reason, then offer a corrected version that changes as little as possible.

## Limits

- The final Rank Math score is calculated inside WordPress. Never claim or promise a specific
  score or a ranking.
- This skill does not publish to WordPress and does not connect to any account.
