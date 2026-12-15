---
name: website-link-crawler
description: Read a website across its linked pages (not just one page) to find or verify a specific fact, rule or eligibility condition, clearing any block before answering, and report every line found with its source URL.
---

# Website link crawler

Use this when the user asks to check a website properly, read all lines, check across links, or verify a claim (for example an eligibility rule) before answering. Never conclude from a single page, and never answer from a page you could not fully read.

## Rule 1: clear every block before responding

A blocked, failed, cached or partial page is not an answer. When a fetch fails (robots.txt, bot_blocked, 403, 429, client_error, timeout, JavaScript-only page, or a "stored copy" note), work down this ladder until the full page is read:

1. WebFetch the exact URL.
2. TinyFish fetch_content (real browser rendering), if available.
3. Claude in Chrome: open a new tab, navigate, then get_page_text. Close the tab when done.
4. Built-in browser pane, if available.
5. Self-hosted browser-orchestrator skill, if installed.
6. Search snippets for that exact URL, only as a last resort, and say that only snippets were read.

Do not respond with a conclusion until one route returns the full page text. If every route fails, say plainly which routes were tried and that the page could not be read. Never present a partial read as complete. Never bypass a site with curl, mirrors or caches, and never solve a CAPTCHA.

## Rule 2: right program, right page

Before concluding, confirm the page belongs to the exact program, organisation and year the user means. Similar programs (for example a state government program and a city council program) often have different rules. If the user shows a page, read it in full and treat it as the source.

## Rule 3: push skills to GitHub

Any skill created or changed for this user is also committed to her GitHub repo madhumithachalla/projects under claude-skills/<skill-name>/, using her git identity (madhumithachalla, mcha0218@student.monash.edu).

## Steps

1. **Set the target.** Write the exact question and 5 to 10 keywords with synonyms. For eligibility: graduate, graduated, recent graduate, completed, two years, alumni, enrolled, enrolment, eligibility, eligible, FAQ, proof, closed, open, deadline.
2. **Find the starting pages.** Use the URL given. If none, WebSearch the site and topic and pick the official domain.
3. **Read page 1 fully** using the Rule 1 ladder. Quote every keyword line, and list all links grouped as program content, application or forms, FAQ or help, PDFs, navigation, footer.
4. **Build the crawl list.** Keep same-site pages on the topic: role descriptions, terms and conditions, FAQs, eligibility, how to apply, forms, PDFs, guidelines, and year-specific versions. Skip social, share, image and tracking links.
5. **Crawl.** Read each kept page the same way, in parallel where possible. Go two levels deep, up to about 15 pages unless asked for more.
6. **Check extras.** Read linked PDFs and application forms too.
7. **Check status and dates.** Note whether applications are open or closed, the program year, deadlines, and each page's last-updated date.

## Reporting

- Lead with the direct answer in one sentence.
- Then list each page checked with its URL and the matching lines (short quotes), or "no match".
- List any page that could not be read and the routes tried.
- State application status (open, closed, upcoming) and deadline if found.
- If the user later shows a source, accept it and move on.
- No em dashes.
