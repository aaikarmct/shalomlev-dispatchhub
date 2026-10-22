# ShalomLev HVAC Operations Dashboard — Vercel export

## What is included
Complete editable HTML, CSS and vanilla JavaScript in `public/index.html`; three images embedded as data URLs; inline icons; local font files under `public/assets/fonts/`; Vercel configuration; this guide and INSPECTION.md. No npm install, compilation, React, Next.js or server is needed.

## Beginner deployment — GitHub website route (no terminal)
1. Download this ZIP. On Windows, right-click it → Extract All. Open the extracted folder until you can see `vercel.json`, `public`, README.md and INSPECTION.md.
2. Sign in at https://github.com. Click + → New repository. Name it `shalomlev-dispatchhub`, choose Private, then Create repository. A repository is simply a folder of code stored on GitHub.
3. Choose “uploading an existing file” on the empty repository page (or Add file → Upload files). Drag the CONTENTS of the extracted project folder into the upload area, including the entire `public` folder. Do not upload the ZIP or an extra enclosing project folder. Click Commit changes. Verify the repository's top level has `vercel.json` and `public/index.html`.
4. Sign in at https://vercel.com using GitHub. Click Add New → Project. Connect GitHub if prompted; grant access to this repository and click Import beside it.
5. Choose the intended account/team and name the Vercel project `shalomlev-dispatchhub` (or any available name).
6. Confirm Framework Preset = Other; Root Directory = repository root; Build Command = empty (enable Override and clear it if necessary); Output Directory = public; Install Command = no override needed; Environment Variables = none. The supplied vercel.json already sets the framework, build and output values.
7. Click Deploy. Wait for success, then open the new Vercel URL. You are creating a separate copy; the original ChatGPT Site is not replaced.
8. Test Dashboard, Job Board, Contacts Directory, Job Calendar and Settings. Create a temporary job, edit it, move its stage, refresh and verify persistence. Test archive/restore, Undo/Redo and backup export/import. Check phone/tablet layout too.
9. For future changes, edit/upload the changed source in this GitHub repository and commit. The connected Vercel project redeploys. Editing the original Sites app does not automatically update this copy.

## Bring your saved records across separately
This ZIP contains the source's built-in demo records only. It contains no browser localStorage export. At the ORIGINAL Site, use Settings → Export backup. Keep that JSON private on your computer. At the NEW Vercel address, use Settings → Import backup and confirm replacement. Import overwrites the new copy's local records. Never upload the backup to GitHub. Each browser/device still has its own independent data. A new domain, browser profile or cleared browser storage can make the app appear to start over.

## What needs changing for Vercel?
No app runtime rewrite is required for this browser-only prototype. Sites-specific hosting metadata and Git credentials are intentionally excluded. The only application-file change in this export is loading the same font families/weights from bundled local files instead of Google Fonts. Layout and application logic are otherwise unchanged.

There is no backend database or real sign-in. Role/permission controls are UI simulation and do not enforce server-side security. Vercel hosting does not add authentication, shared records, real-time staff collaboration, GoHighLevel integration or automatic messaging. Those would require new backend/auth/API work. CSV/JSON import and download operate in the browser; no server upload storage exists.

## Troubleshooting
- 404 after deploy: confirm `public/index.html` exists and Output Directory is `public`; do not set Root Directory to `public` while retaining this config.
- Unexpected npm/build error: choose Other and clear Build Command; this project has no package.json or build step.
- Missing records: confirm the URL/browser profile, then privately import your backup.
- Local preview: double-click `public/index.html` for a visual check. For reliable persistence testing, use the deployed HTTPS URL. Modern browser required (structuredClone and standard browser APIs).
- A private GitHub repository protects source access, not automatically the deployed website. Choose appropriate deployment access before using real customer data; this app has no application login.

## Official instructions checked 2026-10-22
- https://vercel.com/docs/builds/configure-a-build
- https://vercel.com/docs/projects/managing-projects
- https://vercel.com/docs/git
