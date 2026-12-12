# Repository cleanup — 2026-12-12

This PR tidies the **Kimniloo/Kimniloo** profile repository.

## Changed
- **README.md** — replaced the default GitHub template (and stray "Taskcash" text)
  with a clean profile page that links to the QuantumVault storefront.

## Recommended manual removals (cannot be done by the automated tool)
- **`.github/workflows/azure-webapps-node.yml`** — leftover Azure auto-generated
  workflow. It targets `your-app-name` and will fail on every push to `main`.
  Delete via *Settings → Actions* or the file view → **Delete file**.

## Notes
- **`LICENSE`** (GPL-3.0) is valid but odd for a profile repo — keep or replace.
- The QuantumVault site lives in its own repo, not here.
