# digital-portfolio

This project is a single-file, zero-build developer portfolio template (index.html) that doubles as its own visual site builder. Instead of editing raw HTML or setting up a framework (like React, Next.js, or a build pipeline), anyone can open the file in a browser, customize every section through a built-in drawer UI, and export a ready-to-deploy index.html.

The Idea Behind ItBuilding a personal portfolio usually involves one of two extremes:Heavy frameworks & tooling — overkill for a simple static page, requiring Node.js, package managers, and constant config updates.Rigid static templates — easy to host, but tedious to update because you have to dig through code every time you add a project or change a link.

This project bridges that gap by treating the HTML file itself as both the app and the editor. The core philosophy is:   Zero friction to run and host: Drop one index.html file anywhere (GitHub Pages, Vercel, Netlify, or even local disk) and it works immediately.Visual editing with no backend: All state lives in JavaScript (DEFAULT_STATE) and persists in localStorage, so you can tweak content live in the browser without a database or CMS.

Self-exporting: When you click Download HTML, the script serializes your current state, injects it directly into a cloned copy of the document's DEFAULT_STATE, and downloads a clean standalone index.html with your edits permanently baked in.

What It Includes: 

Dark-mode, developer-focused design using Tailwind CSS, Lucide icons, Inter and JetBrains Mono fonts, subtle grid background, glassmorphic cards, and a custom corner-bracket crosshair cursor on desktop.

Complete portfolio sections: Sticky nav with availability pill, hero with rotating typed roles, About (bio, highlight cards, and toggleable Current Experiments panel), Experience & Education timeline, Skills grid (2- or 3-column), filterable Projects with custom tags/gradients/thumbnails, and Contact cards with one-click email copy.

Full customization drawer with 5 tabs (General, About, Timeline, Skills, Projects), optional Live Preview, item reordering/duplication, and Export/Import JSON backups (portfolio-backup.json).
