# Inspection and migration report

Inspected: 2026-10-22. Selected app: HVAC Operations Dashboard. Current Sites version reported: 14.
Source commit: 505234e93a08409b0b9c36539e296daaacdedf26.

| Item | Finding |
|---|---|
| Framework | None: plain HTML/CSS/vanilla JavaScript |
| Source entry | Original dist/index.html; export public/index.html |
| Build command | None; leave blank |
| Install command | None required |
| Output directory | public (original Sites directory: dist) |
| Vercel preset | Other |
| Environment variables | None required by source |
| Server/API routes | None found |
| Database | Browser localStorage key fieldops_hvac_crud_v1; no Sites D1 or other server DB found |
| Upload storage | None; CSV and JSON are read locally and backup downloads use browser APIs |
| Authentication | No app login implementation; source has a role selector/UI permissions |
| Sites access | Site currently public; hosting access settings are separate from source and are not transferred |
| Connected apps | No connector/MCP/API calls found; Sites reports requires_byop=false |
| Schedules | No attached automations reported |
| GoHighLevel | No CRM sync or messaging; automation text is planning only |
| Assets | 3 embedded raster images, inline SVG/icons; 7 font weights bundled locally |

## Portability
CRUD, Kanban, local reports, calendar, contact import/export, backups and local undo/redo execute client-side. They need no Sites services. Existing localStorage is tied to the original origin and must be moved by private backup/import. There is no shared staff database to migrate. No database contents, upload bucket contents, browser data, credentials, repository history, .env files or account access metadata are included.

The source contains sample jobs, sample staff and example.com demo contacts; those are retained to preserve the demo. Branding, Aikar greeting and shalomlev.com link are retained. No real customer records were retrieved. User-created records stored in browsers were not accessed.

## Validation and limitations
Inline JavaScript syntax checked with Node; embedded images decoded and validated; local references and font files checked; ZIP extracted and checked for forbidden secret/config paths. Design and business logic compared against the source: unchanged apart from font stylesheet URL. No live Vercel deployment or end-to-end browser test was performed. No original Site source was pushed, edited or republished.
