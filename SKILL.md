---
name: md-to-rednote
description: Convert Markdown files into Xiaohongshu (Little Red Book) styled image series. Use when the user wants to convert a .md file to Xiaohongshu images, create social media image cards from markdown, generate rednote-style content images from technical articles, or mentions "小红书" and image conversion together.
version: 1.0.0
---

# Markdown to Xiaohongshu Image Converter

Convert a Markdown file into a series of beautifully styled 1080x1440 PNG images optimized for Xiaohongshu (小红书). Each image renders markdown content with professional typography, syntax-highlighted code blocks, styled tables, and clean visual design.

## When This Skill Applies

- User provides a `.md` file path and wants Xiaohongshu-style images
- User asks to convert markdown to social media image cards
- User mentions converting content for 小红书 posting

## Workflow

### Step 1: Read the Markdown File

Read the user-provided `.md` file. If the user gives a relative path, resolve it from the current working directory.

### Step 2: Read the HTML Template

Read the template file bundled with this skill at `assets/template.html`. This template contains all CSS styling and JavaScript logic for rendering and page splitting.

### Step 3: Prepare the Content

URL-encode the markdown content using Python:

```python
python3 -c "
import urllib.parse, sys
with open('INPUT_FILE_PATH', 'r') as f:
    content = f.read()
encoded = urllib.parse.quote(content, safe='')
with open('TEMPLATE_PATH', 'r') as f:
    template = f.read()
result = template.replace('__MARKDOWN_CONTENT_ENCODED__', encoded)
with open('OUTPUT_HTML_PATH', 'w') as f:
    f.write(result)
"
```

Replace:
- `INPUT_FILE_PATH` with the user's markdown file path
- `TEMPLATE_PATH` with the absolute path to `assets/template.html` (relative to this skill's directory)
- `OUTPUT_HTML_PATH` with `/tmp/md-rednote-<timestamp>.html`

### Step 4: Serve and Open in Playwright

The HTML file must be served via HTTP (file:// protocol is not supported by Playwright MCP). Start a temporary HTTP server:

```bash
cd /tmp && python3 -m http.server 18765 &
```

**IMPORTANT: Before navigating, resize the Playwright viewport to exactly 1080x1440** to match the page dimensions. Use `browser_resize` with width=1080, height=1440.

Then navigate Playwright to `http://localhost:18765/md-rednote-<timestamp>.html`.

Wait for the page to load and check that `data-pages-ready` attribute is set on body.

### Step 5: Create Output Directory

Create the output directory next to the source markdown file:
- If source is `/path/to/article.md`, create `/path/to/article-rednote/`

```bash
mkdir -p /path/to/article-rednote
```

### Step 6: Screenshot Each Page

Use Playwright MCP's `browser_run_code` to set device scale factor and batch-screenshot all pages:

```javascript
async (page) => {
  // Set 2x device scale for crisp text rendering
  await page.evaluate(() => {
    document.body.style.transform = 'scale(1)';
  });
  const cdp = await page.context().newCDPSession(page);
  await cdp.send('Emulation.setDeviceMetricsOverride', {
    width: 1080,
    height: 1440,
    deviceScaleFactor: 2,
    mobile: false
  });
  // Wait for re-render
  await page.waitForTimeout(500);

  const pages = await page.$$('.page');
  const outputDir = 'OUTPUT_DIR_PATH';
  for (let i = 0; i < pages.length; i++) {
    const num = String(i + 1).padStart(2, '0');
    await pages[i].screenshot({ path: outputDir + '/' + num + '.png' });
  }
  return `Generated ${pages.length} images`;
}
```

Replace `OUTPUT_DIR_PATH` with the absolute path to the output directory created in Step 5.

Each `.page` div is exactly 1080x1440 CSS pixels. With `deviceScaleFactor: 2`, images are output at 2160x2880 physical pixels for crisp text rendering on high-DPI screens.

### Step 7: Cleanup

Stop the HTTP server:

```bash
kill %1 2>/dev/null
```

Remove the temporary HTML file:

```bash
rm /tmp/md-rednote-<timestamp>.html
```

### Step 8: Report Results

Report to the user:
- Number of images generated
- Output directory path
- Suggest they preview the images

## Edge Cases

- **No H1 heading**: The cover page will use the filename (without extension) as the title
- **Very short content**: A single page is generated
- **Oversized code blocks/tables**: They get their own dedicated page
- **No markdown file provided**: Ask the user for the file path
- **Non-existent file**: Report the error clearly

## Image Specifications

- **Dimensions**: 1080 x 1440 pixels (3:4 portrait)
- **Format**: PNG
- **Style**: Clean, minimal - off-white background, colored accent bars, syntax-highlighted code, zebra-striped tables
- **Font**: PingFang SC (Apple's system Chinese font)
