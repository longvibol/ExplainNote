# HomeLedger 6.0 — standalone Angular

No backend, login, database or environment variables. Records are stored in browser localStorage. Export JSON backups regularly; receipts share the browser storage quota. Anyone using the same browser profile can access its records. No cross-device synchronization. Import old JSON exports under Backup; server data is not migrated automatically.

## Local development
Node 22: `npm install`, then `npm start`. Open http://localhost:4200. Production build: `npm run build`.

## GitHub / Vercel
Replace the old tracked source files, including deleting obsolete api/, server/, Docker and backend configuration files. Keep .git and never commit secrets. Copy this archive's contents directly into the repository root. Remove an old package-lock.json if present, then npm install to regenerate it. Commit and push. In Vercel choose Angular, root ./, build npm run build, output dist/tracker/browser, install npm install, Node 22.x. No DATABASE_URL is needed. Redeploy. Verify saving an expense and refreshing the page, and export/import a backup.

Full Angular build and live deployment require npm registry access and have not been verified in the packaging environment.
