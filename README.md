# Papertrail

A small collaborative rich-text document workspace. It uses Next.js API routes and a local JSON datastore (`data/papertrail.json`) which is created and seeded automatically on first request.

## Run locally

```bash
npm install
npm run dev
```

Visit `http://localhost:3000`. For a production check, run `npm run build` then `npm start`.

## Product walkthrough

- Create and rename documents; the Save button persists title and rich HTML content.
- Use the selection toolbar for bold, italic, underline, two heading sizes, bulleted and numbered lists.
- Import `.txt` or `.md` files as new editable documents. The UI intentionally limits imports to these text formats.
- Use **Share** as the owner to give Ava, Noah, or Mia editor/viewer access. Use the profile switcher to demonstrate the access model; owned and shared documents are separated in the sidebar.
- Data remains after refresh and server restart because it is written to `data/papertrail.json`.

## Architecture and trade-offs

The browser is a single focused workspace screen backed by route handlers for bootstrap, create, update, and share. Rich text is stored as sanitized-by-origin HTML produced by the editor; for this narrow trusted-demo scope, this preserves structure without a heavier editor dependency. A JSON file gives reviewers zero-config persistence and transparent demo data. In production, I would exchange the store module for Prisma + Postgres/SQLite, add authenticated sessions and server-side HTML sanitization, and host persistent data outside Vercel's ephemeral filesystem.

## Testing

`npm test` runs a focused Vitest test covering the ownership/editor/viewer permission boundary.

## Deployment

Deploy this repository to Vercel as a Next.js project. Note: Vercel serverless filesystem writes are not durable, so move `lib/store.ts` to a managed database before using that deployment for persistence.

## AI-native workflow note

AI was used to accelerate initial UI structure, route-handler scaffolding, and test cases. I reviewed and adjusted generated work: I chose a file-backed store for a self-contained demo, added explicit ownership checks, limited and labelled file-import formats, and kept the editor controls compact. Correctness was checked with TypeScript production build plus a permissions unit test; UX was verified through the seeded multi-user walkthrough and refresh persistence behavior.
