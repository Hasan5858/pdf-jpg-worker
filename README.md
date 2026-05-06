# PDF to JPG Converter (Cloudflare Worker)

A modern, fast, and serverless PDF to Image converter built as a Cloudflare Worker. This tool allows users to convert PDF pages into high-quality JPG, PNG, or WebP images directly in their browser.

## ✨ Features

- **Blazing Fast:** Leverages Cloudflare's global network to serve the tool instantly.
- **Client-Side Processing:** PDF conversion happens entirely in the browser using `pdf.js`, ensuring privacy and speed.
- **Multiple Formats:** Support for JPG, PNG, and WebP output.
- **Customizable:** Adjustable scale (resolution) and quality settings.
- **Bulk Download:** Option to download all converted pages as a single ZIP file.
- **Clean UI:** Responsive design with dark mode support.

## 🛠️ Built With

- [Cloudflare Workers](https://workers.cloudflare.com/) - Serverless platform.
- [PDF.js](https://mozilla.github.io/pdf.js/) - For PDF rendering.
- [JSZip](https://stuk.github.io/jszip/) - For creating ZIP files.
- Vanilla JavaScript & CSS.

## 🚀 Getting Started

### Prerequisites

- [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/) installed.

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/pdf-jpg-worker.git
   cd pdf-jpg-worker
   ```

2. Start the development server:
   ```bash
   npx wrangler dev
   ```

### Deployment

Deploy to your Cloudflare account with a single command:

```bash
npx wrangler deploy
```

## 📝 License

Distributed under the MIT License. See `LICENSE` for more information.

---

Built with ❤️ by Hasan Sarkar
