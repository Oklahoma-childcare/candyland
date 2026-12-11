# Candyland Connection — editable website

A custom responsive React + TypeScript + Vite website for Candyland Connection (Kellyville, OK; license K830057526).

## Local setup

1. Install Node.js 18+.
2. In the folder containing `package.json`, run `npm install`.
3. Run `npm run dev` and open the local URL.
4. Run `npm run build` to check and generate `dist/`.
5. Optional: `npm run preview` to inspect the production build.

## Deploy to Vercel

**Recommended:** Push the contents of this folder to a GitHub repository, with `package.json` and `vercel.json` at the repository root. In Vercel select **Add New Project → Import Git Repository**. Root Directory: `./`; Framework: Vite; Build command: `npm run build`; Output Directory: `dist`. `vercel.json` already contains these settings and a single-page-app rewrite. No environment variables required.

**Vercel CLI:** `npm i -g vercel`, then from this root directory `vercel --prod`.

**Important:** A source ZIP is not equivalent to a prebuilt static-site upload. For manual static upload, first run `npm install && npm run build`, then use the generated `dist/` output in a flow that supports compiled site files. Keep `vercel.json` and `.gitignore` in the source repository root. Do not place the project inside an extra nested folder when importing to Vercel unless the Vercel Root Directory matches it.

## Editing

- `content/EDIT-ME-business.json`: Name, email, social URL, verified official record and optional business facts.
- `content/EDIT-ME-website.json`: Hero/section text and feature cards.
- `src/main.tsx`: Page layout, FAQ answers, navigation, contact links, and presentation rules.
- `src/styles.css`: Unique colors, typography, layout and responsive styles.
- `index.html`: Search metadata and font links.
- `public/favicon.svg`: Original stylized favicon.
- `audit/UNVERIFIED-ITEMS-AUDIT.md`: Source comparison and unresolved information.

## Verification caution

There are **material conflicts** between spreadsheet row 162 and the accessible official childcare listing about street address, phone, director, capacity and star level. The website intentionally displays only nonconflicting information and carries a Facebook verification note. The current verified street address and age groups must be confirmed before adding them. See the audit.

This is an independent design mockup/site source, not an official agency-endorsed website until reviewed by the center.
