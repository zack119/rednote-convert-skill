# MD-to-Rednote Skill Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a Claude Code skill that converts Markdown files into a series of Xiaohongshu-styled 1080x1440 PNG images with excellent typography and markdown element rendering.

**Architecture:** The skill consists of a SKILL.md (instructions for Claude), an HTML template with embedded CSS/JS for rendering markdown content as styled pages, and Playwright-based screenshot capture. Claude reads the .md file, injects content into the template, opens it in Playwright, and screenshots each page.

**Tech Stack:** HTML/CSS for rendering, markdown-it (CDN) for parsing, highlight.js (CDN) for code highlighting, Playwright MCP for screenshots.

---

### Task 1: Create Project Structure

**Files:**
- Create: `SKILL.md`
- Create: `assets/template.html`

**Step 1: Create directory structure**

```bash
mkdir -p /Users/liubin/Rednote/rennote-convert-skill/assets
mkdir -p /Users/liubin/Rednote/rennote-convert-skill/examples
```

**Step 2: Create a sample markdown test file**

Create `examples/test-article.md` with representative content covering all supported markdown elements: headings (H1-H4), paragraphs, bold/italic, inline code, code blocks (with language), tables, ordered/unordered lists, blockquotes, horizontal rules, and images.

The test file should be in Chinese to match Xiaohongshu's primary language. Include enough content to generate 3-5 pages.

---

### Task 2: Build the HTML Template

**Files:**
- Create: `assets/template.html`

This is the core rendering engine. A self-contained HTML file that:
- Loads markdown-it and highlight.js from CDN
- Contains all CSS for Xiaohongshu clean styling
- Accepts markdown content via a `<script>` tag or embedded variable
- Parses markdown and splits into pages
- Renders each page as a 1080x1440 div with class `.page`

**Step 1: Create the base HTML structure**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=1080">
  <title>MD to Rednote</title>
  <!-- CDN dependencies -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github.min.css">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/markdown-it/13.0.2/markdown-it.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js"></script>
  <style>/* All CSS here */</style>
</head>
<body>
  <div id="pages-container"></div>
  <script>
    const MARKDOWN_CONTENT = `__MARKDOWN_CONTENT__`;
    // parsing + page splitting + rendering logic
  </script>
</body>
</html>
```

**Step 2: Write the complete CSS**

Design requirements for the CSS:
- Page: `.page` div, exactly 1080x1440px, background `#FAFAF8`
- Content area: padding 80px top/bottom, 60px left/right
- Font stack: `"PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif`
- H1: 42px bold, `#1a1a1a`, with 4px wide colored left bar (`#FF6B6B`)
- H2: 34px bold, `#2a2a2a`, with 3px left bar (`#4ECDC4`)
- H3: 28px semibold, `#333`
- H4: 24px semibold, `#444`
- Body text: 22px, line-height 1.8, color `#333`
- Code blocks: 18px monospace, background `#F5F5F5`, border-radius 12px, padding 24px, with language tag in top-right
- Inline code: background `#FFF0F0`, color `#E74C3C`, padding 2px 8px, border-radius 4px
- Tables: border-radius 12px overflow hidden, header background `#F0F0F0`, zebra rows `#FAFAFA`/`#FFF`, border `#E8E8E8`
- Blockquotes: left 4px border `#4ECDC4`, background `#F0FAF8`, padding 16px 20px
- Lists: custom bullets (colored circles for ul, colored numbers for ol)
- Horizontal rule: gradient line from `#FF6B6B` to `#4ECDC4`
- Page footer: centered page indicator "1 / 5" style, color `#999`, 16px
- Cover page: special layout with large centered title, decorative elements

**Step 3: Write the JavaScript page-splitting logic**

The JS logic should:
1. Parse markdown with markdown-it (with highlight.js integration)
2. Create a hidden measurement container
3. Insert parsed HTML blocks one by one, measuring cumulative height
4. When height exceeds 1280px (content area), split to new page
5. Apply constraints: don't split code blocks/tables, don't leave headings at page bottom
6. First page = cover page with title extracted from first H1
7. Add page number footer to each page
8. Render all pages as `.page` divs stacked vertically

**Step 4: Test the template locally**

Manually open the HTML in a browser with sample markdown content to verify rendering. Verify:
- All markdown elements render correctly
- Pages split at appropriate points
- Styling looks clean and professional
- Chinese text renders with correct fonts

---

### Task 3: Write the SKILL.md

**Files:**
- Create: `SKILL.md`

The SKILL.md instructs Claude on the complete workflow. It should follow the conventions observed in other skills (imperative form, clear sections, progressive disclosure).

**Step 1: Write SKILL.md frontmatter and overview**

```yaml
---
name: md-to-rednote
description: Convert Markdown files into Xiaohongshu (Little Red Book) styled image series. Use when the user wants to convert a .md file to Xiaohongshu images, create social media image cards from markdown, or generate rednote-style content images from technical articles.
version: 1.0.0
---
```

**Step 2: Write the workflow instructions**

The SKILL.md should instruct Claude to:

1. **Read** the user-provided `.md` file
2. **Read** the template at `assets/template.html`
3. **Generate** the final HTML by replacing `__MARKDOWN_CONTENT__` placeholder with the escaped markdown content
4. **Write** the HTML file to a temporary location (e.g., `/tmp/md-rednote-<timestamp>.html`)
5. **Create** output directory `<filename>-rednote/` next to the source file
6. **Use Playwright** to:
   - Navigate to `file:///tmp/md-rednote-<timestamp>.html`
   - Wait for rendering to complete
   - Query how many `.page` elements exist
   - Screenshot each `.page` element individually, saving as `01.png`, `02.png`, etc.
7. **Report** completion with count of generated images

**Step 3: Include edge case handling instructions**

- What if markdown has no H1? Use filename as title
- What if content is very short? Single page is fine
- What if code blocks are extremely long? Allow them to overflow onto next page with continuation indicator
- Escape backticks and special characters in markdown content before embedding in HTML

---

### Task 4: Create Test Example and Verify

**Files:**
- Use: `examples/test-article.md`
- Verify: generated images in output directory

**Step 1: Verify the template renders correctly**

Use Playwright to open the template with the test article content and take a screenshot to verify the visual output.

**Step 2: Verify page splitting works**

Check that the test article (which should be 3-5 pages) splits correctly without broken code blocks or orphaned headings.

**Step 3: Verify all markdown elements render**

Confirm: headings, paragraphs, bold/italic, code blocks with highlighting, tables, lists, blockquotes, horizontal rules all render correctly in the screenshots.

---

### Task 5: Polish and Edge Cases

**Step 1: Handle markdown content escaping**

Ensure the SKILL.md instructs Claude to properly escape the markdown content when embedding it into the HTML template. Key escaping needs:
- Backticks (template literal delimiter)
- `${` sequences (template literal interpolation)
- Backslashes

**Step 2: Add visual polish**

- Ensure cover page has a visually distinct design
- Add subtle decorative elements (thin colored lines, subtle gradients)
- Verify spacing and typography rhythm across all element types

**Step 3: Final verification with multiple test documents**

Test with:
- Short document (1 page)
- Long document (5+ pages)
- Code-heavy document
- Table-heavy document
- Mixed content document
