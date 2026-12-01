# fabsg-ui.github.io

Personal site of Fabian "Kyga" Glimbrand: projects, security labs, design work and channels.
Live at https://fabsg-ui.github.io (GitHub Pages, plain HTML, no build step).

## Updating
- **Projects, design, AI tools:** edit `index.html` directly. Images go in `assets/img/` (webp, ~800px max).
- **Security labs:** nothing to do here. The labs section reads `labs.json` from
  [FabsG-ui/security-labs](https://github.com/FabsG-ui/security-labs) and shows every lab with `status: done`.
  Add a write-up there, run `scripts/update-index.py`, push, and it appears on this site.
