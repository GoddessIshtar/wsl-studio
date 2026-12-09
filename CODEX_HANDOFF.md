# Codex handoff — «Дневник Шани» (Shanya Pain Tracker)

> **Owner's request:** Take over development, independently audit and fix the iPhone app end to end, test data persistence/synchronization and ChatGPT/Supabase access, finish the user experience, and publish a reliable working version. Do not send the user back to ChatGPT to manually implement or debug code.
>
> This document is a technical project brief, **not** a source of authenticated clinical records. Do not infer medical diagnoses or manufacture observations.

## 1. Existing implementation — verified 2026-12-10

- **Code repository**: `GoddessIshtar/wsl-studio` (**PUBLIC** repository; contains unrelated WSL content on the default branch). The app's current code is in **branch `shanya-diary-app`, file `index.html`**. Do not merge unrelated changes into `main`.
- **Live frontend**: `https://shanya-diary.onrender.com`; static Render service `srv-dccs7s40916s738sghjg`; workspace ID `tea-dc317hon74is73e2j5hg`; currently tracks `shanya-diary-app`, auto-deploy enabled, build command `echo 'Static site ready'`, publish path `.`. Initial static deployment was reported **live**, but browser/Safari end-to-end testing is **not yet done**. A live deployment status alone is not proof the app works.
- **Supabase backend**: project `ntyukmkoxixdzxscsfaz` (project name `Дневник Шани`), URL `https://ntyukmkoxixdzxscsfaz.supabase.co`, EU central region, connected to the owner's ChatGPT Supabase plugin. Publishable client key is already in `index.html` and **is designed to be public**. Never commit or expose service role/secret keys, sessions, passwords or tokens.
- **Tables**: `public.shanya_events` (owner_id UUID, id TEXT, payload JSONB, updated_at), `public.shanya_profile` (owner_id PK, payload JSONB, updated_at), `public.shanya_attachments` (owner_id, id, payload, storage_path, created_at). Row-level security ENABLED. Ownership policies for SELECT/INSERT/UPDATE/DELETE exist for authenticated owners.
- **Storage**: private bucket `shanya-media`, 50 MiB per object limit (confirm actual platform limits), storage RLS policies scoped by first folder = auth.uid().
- Initial database checks returned **0 rows** in events, attachments, profile. There are no verified uploaded medical records in Supabase at handoff.
- Initial Supabase project creation quoted **$0/month**, **not** an unlimited-free-storage commitment: verify quota/costs before enabling heavy uploads.
- **Obsolete/problematic URL**: `https://ntyukmkoxixdzxscsfaz.supabase.co/functions/v1/shanya-app/`. This Edge Function generated an HTML page, but the result was shown as escaped/raw HTML rather than rendered UI. **Do not direct the user to this URL**. The app should use the Render static HTTPS URL. Investigate stale Edge Function and remove only if safe and user approves removal.

## 2. Goal & UX acceptance

Make a trustworthy **mobile-first Russian-language diary of episodic pain/limping** for the owner's dog Shanya (Шаня), convenient in Safari on iPhone, installed through **Share → Add to Home Screen**, and also usable on desktop. Minimize friction to add a new observation in a few taps.

**Diary**:
- Any number of time-stamped episodes per calendar day; date and time separately editable; **unknown exact time must remain optional**, not automatically filled when editing unknown times.
- Entries for both painful episodes and symptom-free periods (severity=0), with obvious visual distinction; explicit absence of pain is meaningful.
- Severity/weight-bearing, pain vocalization/yelp, possible affected limb (unknown permitted), physical trigger, rest/sleep/walk timing, apparent activity immediately before attack, contextual note, click, optional "time until improvement", optional follow-up/additional observations.
- Trigger options: after sleep, during/after walk, abrupt movement, ordinary walking, no apparent cause, **Other** with editable free-text. No mandatory trigger choice that invents one.
- Create, edit, delete with confirmation; list by day, month calendar, filtering and sortable chronology; local date/time handled correctly in Europe/Moscow (don't convert diary date by UTC by mistake).
- Note objective details, avoid making diagnostic claims or implying attention-seeking when a dog yelps.
- Optional caregiver flag/observer (user vs Lena, if desired), and whether handler is present, useful for distinguishing triggers.
- Save must survive Safari refresh/app restart, and sync across the owner's devices. Proper pending/loading/errors and conflict handling; no silent overwrites.

**Files**:
- Securely attach lab PDFs, scans, photos, X-ray, videos as general medical history and/or to particular events (metadata relationship).
- Preview/open in iPhone Safari, download, remove safely; file size/format and upload failures shown clearly.
- Must enforce privacy: **NO uploaded dog records in public GitHub/Render assets**. Use Supabase private bucket with signed links, RLS checked.
- Large video uploads may exceed free-tier limits; do NOT claim seamless unlimited 50MB+ transfers. Graceful error and documented alternative.

**Reports**:
- Date-range filtering, episodes/day, counts/severity and possible triggers, zero-symptom days vs missing observations, export readable PDF/CSV; user can bring it to veterinarian. Avoid falsely treating correlations as confirmed causes.
- Reliable **full backup and restore** of entries and files if feasible. Current JSON export contains metadata only, **not file bytes**, so do not call it a full backup until implemented.
- Optional trends/chart if grounded; no fake measurements.

**Profile**:
- Shanya basics and historical vet assessments in a structured editable section; no inferred diagnosis.
- Import/seed historical records **only with the owner's explicit data and while preserving uncertain dates and unknown times**; ask the user to provide the original ZIP/export if it is not actually available in Codex workspace.
- Earlier chat claims an archival ZIP (~11 entries + 11 files), but its availability/content to Codex is not verified; **do not claim migrated** until import and counts/checksums are verified.

## 3. Known high-priority technical checks (current `index.html` is a prototype)

1. **Production page rendering/encoding**: Confirm GET `https://shanya-diary.onrender.com` responds with `200`, `Content-Type: text/html; charset=utf-8`, valid UI rather than HTML source or mojibake. Test Cyrillic text, emoji, iPhone Safari and Chrome/desktop.
2. **Auth end to end**: Supabase email/password signup, confirmation email redirect URL configuration, login, refresh, logout, session expiration, password reset and reconnect. Supabase default auth URL may still point to localhost. Do not ask user to share passwords.
3. **RLS security**: test anonymous reads/writes rejected; user A cannot access user B event/profile/files, including forged owner_id/path; avoid any public storage exposure. Publishable key is okay; never use service role in frontend.
4. **Create and edit**: current `showEditor` replaces a missing saved time with the computer's current time on editing (`e?.time||new Date()`); fix so unknown times remain unknown. Test multiple entries/day, date switching, duplicate entry safe upsert, deletion and reload.
5. **DB synchronization**: current UI uses direct fetch REST and localStorage refresh token. Verify expired refresh, offline behavior, errors, request/network timeouts, reduced chance of write loss. Consider official pinned `@supabase/supabase-js` with package lock, or review every direct REST endpoint thoroughly.
6. **File upload & signed URL**: test object upload, metadata insert, Safari preview/open, expired signed links, orphan cleanup on failed metadata write, limits. File "Open" is coded via `window.open` after awaiting network request, which Safari may block as a popup; fix iOS compatibility.
7. **Export/import**: current CSV/JSON export but no complete import or file-inclusive backup, and print-to-PDF is a raw screen print; implement meaningful export and verify recovery on another device/account.
8. **Responsive UI & PWA**: add proper manifest/icons and iOS home screen behavior; test safe-area insets, font sizes, dialogs, keyboard, date/time editing, files, offline behavior. Do not call it an offline PWA unless tested.
9. **No direct native ChatGPT push**: The owner wants to send messages here such as "Шаня взвизгнула в 21:15, через 12 минут стало лучше" and have the diary entry added. The existing Supabase connector is available to ChatGPT in chat and can issue authorized SQL, but that is **not** the same as a permanently running integration. Define supported pathway and test a user-requested sample entry (without fabricating real episode), explain limits. Do not put AI/server keys in public code or build insecure unauthenticated write endpoints.
10. **Deployment workflow**: Render static-site auto-deploy on branch `shanya-diary-app`. Work safely on a feature branch for substantive changes, test first, then update the deploy branch when ready. Since repository is public and unrelated WSL code sits on main, consider relocating this app into a dedicated private repo via owner's consent (do not break live deploy).
11. **Cross-origin & secret handling**: verify browser CORS, content security, safe HTML escaping and XSS, rate limits, privacy, token storage. Current HTML uses no dependency/build system and embeds all JS/CSS; refactor into maintainable code with tests.
12. **Data residency/cost**: respect selected EU Supabase region and free-tier quotas. No unnecessary new paid services, databases or subscriptions.

## 4. Important behavioral context (only to design useful fields; not for diagnostic conclusions)

Shanya is a spayed small Spitz/Pomeranian, ~10 kg with obesity, episodic forelimb lameness, sudden yelps, sometimes normal gait between episodes. Episodes can follow sleep, sudden movements/after walks, and may happen at rest with no clear visible trigger. Multiple entries on one day matter. Sometimes symptoms improve in minutes; unknown side and time should be recordable. Clinicians are conducting a staged diagnostic workup, with possible CT when available. The app is for **observational record-keeping**, not diagnosis or scheduled medical recommendations.

For reference, the owner reported an episode on **2026-12-09**: symptom-free earlier in the day; after an evening walk and ~2 hours later, Shanya yelped while sitting alone in another room, then limped. **Exact time and duration until improvement unknown**. Do not auto-import this as a verified cloud record without consulting the owner.

## 5. Deliverables

- A tested, working mobile-first app deployed at `https://shanya-diary.onrender.com`.
- Source in the appropriate GitHub branch with clear README and local run instructions, repeatable tests, schema migrations and deployment procedure.
- Confirmation that new diary records **persist in Supabase and are readable via the owner's ChatGPT connector**. Test using obvious test data labeled `TEST` and then delete it; do not corrupt real data.
- Real, protected upload/view of attachments on iPhone and desktop.
- Explicit list of verified tests with environment/browser and results, remaining issues, operational/cost considerations.
- Concise Russian onboarding for owner: login, Safari Add to Home Screen, making a record, getting a backup.
- No unsupported claim of imported history, "full access", fully offline, or automatic ChatGPT sync until demonstrated.

## 6. Suggested execution order

1. Inspect repository branch, Render deployment, Supabase database/RLS/storage/auth settings, and actual website HTTP responses; document current failures.
2. Repair auth + create/edit + iPhone UX + persistence first.
3. Verify file upload and signed downloads, then reliable backup, import and report exports.
4. Add automated tests/smoke checks and security review; publish and verify.
5. Report results to the owner, with links and exact next steps; coordinate future optional historical import.

**Security:** repository is PUBLIC. This document intentionally excludes personal contact data, credentials, medical file contents, and sensitive attachments. Keep them out of source control and GitHub issue discussions. Use connector-managed access to Supabase, not hardcoded service-role credentials.

**Scope:** This is the app engineering task; do **not** start interpreting medical symptoms or giving veterinarian advice in Codex. The owner will return to the original ChatGPT conversation for clinical discussion.
