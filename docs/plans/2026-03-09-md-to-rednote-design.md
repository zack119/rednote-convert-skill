# MD to Rednote Image Converter - Design Document

## Overview

A Claude Code skill that converts Markdown files into a series of Xiaohongshu (Little Red Book) styled images. The skill reads a `.md` file, intelligently splits content across multiple pages, renders each page as styled HTML/CSS, and captures screenshots via Playwright to produce publication-ready PNG images.

## Input / Output

- **Input**: User provides a `.md` file path
- **Output**: A folder `<filename>-rednote/` in the same directory, containing numbered PNGs (`01.png`, `02.png`, ...)

## Image Specifications

- **Dimensions**: 1080x1440 (3:4 portrait, standard Xiaohongshu format)
- **Format**: PNG
- **Content area**: 960x1280 (80px top/bottom padding, 60px left/right padding)

## Architecture

### Core Flow

```
Read .md file
    |
Parse markdown into block-level AST nodes
    |
Smart split blocks into pages (fit within 1280px content height)
    |
Generate HTML+CSS per page (Xiaohongshu clean style)
    |
Open HTML in Playwright (viewport 1080x1440)
    |
Screenshot each page -> save as PNG
```

### Smart Splitting Strategy

1. Parse markdown into block-level elements: headings, paragraphs, code blocks, tables, lists, blockquotes, horizontal rules
2. Estimate rendered height of each block (font size + line height + margins)
3. Greedy bin-packing: accumulate block heights, split to next page when exceeding available height
4. Constraints:
   - Never split inside a code block or table
   - Never leave a heading as the last element on a page
   - First page serves as cover: article title + brief summary
5. Page footer shows page indicator (e.g., 1/5)

### Visual Design (Clean & Minimal)

- **Background**: Warm off-white `#FAFAF8`
- **Headings**: Dark bold text with colored left accent bar
- **Code blocks**: Rounded card + light gray background + syntax highlighting (highlight.js CSS)
- **Tables**: Rounded card + zebra-striped rows
- **Lists**: Custom bullet/number styling
- **Blockquotes**: Left border + tinted background
- **Inline code**: Rounded background pill
- **Footer**: Page number indicator

### Font Stack

```css
font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Noto Sans SC", sans-serif;
```

### Supported Markdown Elements

| Element | Rendering |
|---------|-----------|
| `# H1` | Cover title / section title |
| `## H2` - `#### H4` | Hierarchical headings, decreasing size |
| Paragraphs | Standard text layout |
| **Bold** / *Italic* | Corresponding styles |
| `inline code` | Rounded background pill |
| Code blocks | Rounded card + syntax highlight + language tag |
| Tables | Rounded card + zebra stripes |
| Ordered/unordered lists | Custom styled markers |
| Blockquotes | Left border + background tint |
| Horizontal rules | Decorative separator |
| Images | Rounded display (local paths embedded as base64) |

## Technology Stack

- **Markdown parsing**: Manual AST parsing or markdown-it (embedded in HTML as CDN)
- **Syntax highlighting**: highlight.js (embedded in HTML)
- **Rendering**: HTML + CSS in a single self-contained HTML file
- **Screenshot**: Playwright MCP plugin (already available in environment)

## Skill Implementation

The skill is a SKILL.md file that instructs Claude to:

1. Read the provided `.md` file
2. Parse content and split into pages
3. Generate a self-contained HTML file with all pages
4. Use Playwright to navigate to the HTML file
5. Screenshot each page section
6. Save images to output directory

All logic is driven by Claude following the SKILL.md instructions - no external scripts needed beyond the HTML template generation.
