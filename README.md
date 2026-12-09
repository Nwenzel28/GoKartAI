# Engineering IV GoKart — AI Project Assistant

An interactive, static web chatbot built for our **Engineering IV GoKart** project. Hosted on GitHub Pages, it allows visitors, instructors, judges, and teammates to ask technical questions about our chassis design, powertrain, safety systems, telemetry, and bill of materials.

**Live Site:** `https://nwenzel28.github.io/GoKartAI/`

---

## How It Works

* **Zero Backend / Free Hosting:** Runs entirely in the browser on GitHub Pages using vanilla HTML, CSS, and JavaScript.
* **Bring Your Own Key (BYOK):** Visitors paste their own free Google Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey). Requests are sent directly from the visitor's browser to Google's API—keys are never transmitted to or stored on any third-party server.
* **External Knowledge Base (`prompt.txt`):** System instructions and all GoKart engineering specifications live in `prompt.txt`, allowing teammates to update specs directly on GitHub without touching application code.

---

## Repository Structure

```text
├── index.html      # Main chat interface and Gemini API client logic
├── styles.css      # Dark-mode responsive layout and component styling
├── prompt.txt      # System prompt and Engineering IV GoKart specifications
└── README.md       # Project setup and usage documentation
```

---

## Updating GoKart Specifications

1. Open `prompt.txt` in this repository.
2. Replace the placeholder bracketed values (`[Insert Team Name]`, `[TBD]`, etc.) with your team's finalized CAD dimensions, FEA safety factors, powertrain specs, BOM costs, and test results.
3. Commit your changes to the main branch. GitHub Pages will automatically serve the updated `prompt.txt` on the next page load.

> **Tip:** You can also test prompt edits temporarily in the browser by clicking **Specs** in the top-right header of the web app.

---

## Running Locally

Because browsers block `fetch('./prompt.txt')` over the `file://` protocol due to CORS restrictions, serve the folder using a local HTTP server when testing changes before pushing:

```bash
# Using Python 3
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or use the **Live Server** extension in VS Code).