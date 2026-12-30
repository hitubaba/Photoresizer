# FormSnap India – Sarkari Form Photo & Signature Resizer

**FormSnap India** is a free, fast, client-side utility web app built for Indian government and competitive exam application forms. It lets users resize images and compress photos or signatures to target file sizes (such as **20KB**, **30KB**, **50KB**, and **100KB**) directly in the browser without uploading files to any server.

## Live Demo & Portfolio Links

* **FormSnap India:** `https://hitubaba.github.io/FormSnap/`
* **FinCalc India:** `https://hitubaba.github.io/FinCalc/`
* **BhumiScale India:** `https://hitubaba.github.io/BhumiScale/`

## Key Features

* **100% Client-Side Processing:** Uses HTML5 `<canvas>` and browser APIs so images stay on the user's device with zero server uploads.
* **Target KB Compression:** Automatically adjusts JPEG compression quality to hit target file sizes (e.g., `20 KB`, `30 KB`, `50 KB`, `100 KB`, or any custom KB value).
* **Dimension & Aspect Ratio Control:** Set custom width and height in pixels with an optional aspect-ratio lock.
* **White Background Fill for JPEG:** Prevents transparent areas from turning black when exporting as `.jpg`.
* **Light & Dark Mode:** Built-in theme toggle for comfortable daytime and low-light use.
* **SEO Ready:** Includes meta tags, Open Graph tags, Twitter Card tags, `WebApplication` and `FAQPage` JSON-LD structured data, `robots.txt`, and `sitemap.xml`.
* **Cross-Tool Linking (Up to 10 Slots):** Includes a **More Useful Tools** section powered by a JavaScript configuration array (`MAX_OTHER_TOOLS = 10`).

## Project Structure

```text
FormSnap/
├── index.html      # Main application (UI, canvas compressor, SEO schema, tool links)
├── robots.txt      # Search engine crawler rules & sitemap location
├── sitemap.xml     # XML sitemap for search engine indexing
└── README.md       # Project documentation
