# DocLens — Professional Document Summarization Toolkit

A secure, client-side document summarization tool that processes PDF, Word (.docx), and Text (.txt) files entirely in the browser. No data ever leaves your machine.

## Features

- **PDF / DOCX / TXT Support** — Parse documents using PDF.js and Mammoth.js
- **Extractive NLP Engine** — Custom TF-positional scoring algorithm ranks sentences
- **Structured Reports** — Generates executive summaries, core components, testing tables, insights & keywords
- **Real-time Streaming** — Typewriter animation renders the report word-by-word
- **Interactive Mind Map** — SVG radial diagram with animated node reveals
- **Architecture Flow** — Content-aware pipeline visualization adapts to document domain
- **Zero Backend** — 100% client-side processing, fully private

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Frontend | Vanilla HTML5 / CSS3 / JavaScript |
| Word Parsing | Mammoth.js (CDN) |
| PDF Parsing | PDF.js - Mozilla (CDN) |
| Fonts | Inter + JetBrains Mono (Google Fonts) |
| Hosting | Static — any web server |

## How It Works

1. **Upload** — Drop a `.pdf`, `.docx`, or `.txt` file
2. **Extract** — Text is parsed client-side (Mammoth.js for Word, PDF.js for PDF)
3. **Tokenize** — Sentences are split on punctuation boundaries
4. **Score** — Each sentence is scored on term frequency, position, length, numeric content, and indicator phrases
5. **Build** — Top sentences are slotted into a structured report template
6. **Stream** — Report renders with typewriter animation + synchronized SVG diagrams

## License

MIT
