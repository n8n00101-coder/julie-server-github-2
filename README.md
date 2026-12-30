# Julie backup node (GitHub Pages)
Version 2026-12-30-githubpages-2. Tier: static-failover-mirror — NOT full Julie (no KV/DO state, no chat brain, no jobs). Serves health/version/pool files; index.html probes pool health-state client-side and links to first healthy server. Portable function node source: julie-node.mjs (for Vercel/Netlify when a sealed token exists).
