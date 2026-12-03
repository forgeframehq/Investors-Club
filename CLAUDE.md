# Investors Club

A stock market game for schools in Bermuda: practice money (never call it "pretend"; the tag reads "Practice money, not real"), real prices, lessons, flashcards, class leaderboards and
a teacher view. `README.md` says what the app does and how to deploy it. `docs/lessons.md` records what cost time
before; add to it whenever something takes more than a few minutes to figure out.

This repo is the home of the app. It was moved here from `forgeframehq/apps` (folder `investors-club/`) on
2026-11-24; do not make further changes to that copy.

## How we work

- Sudhi works from his phone. He does not run builds locally.
- Every push to `main` redeploys the website and class server on Cloudflare within a few minutes
  (`https://investors-club.forgeframehq.workers.dev`; teachers use `/teacher`). That is where he looks first.
- **The APK is built only when he asks for one.** To ask GitHub for it, create or change `.github/apk-build`
  (any text, such as the version code) and push. It takes about 20 minutes; then send him the download link
  with what changed and what to check.
- The latest APK is always `releases/download/latest/InvestorsClub.apk`.
- **Talk first, build on "go".** For anything beyond a small fix, reply with a short list of what you would
  build and any choices he needs to make, and wait for his go-ahead before writing code.
- Tell him plainly what was tested and what was not. Nothing here runs on a real phone before he installs it.

## Layout

- `app/` — Expo app (Android + website). Screens in `src/app`, shared controls in `src/ui`, data and maths in
  `src/lib/store.ts`, bundled content in `src/data`.
- `backend/` — Cloudflare Worker + D1: shared prices, logo addresses, teacher accounts, classes, leaderboard, and
  it serves the website. The whole server is `src/index.ts`. Tables create themselves on first use.
- `tests/` — end-to-end test that drives the web build against a local server with made-up prices, and
  `simulate.js`, a class of 50 students over ten made-up days (`./run-e2e.sh simulate.js`).
- `app/src/lib/provider.ts`, `rules.ts`, `types.ts` and `data/stocks.ts` are bundled by the server too: no React
  Native imports in them.

## Before pushing an app change

```bash
cd app && npx tsc --noEmit                                         # types
CI=1 npx expo export --platform android --output-dir /tmp/out      # proves the native bundle compiles
cd ../backend && npx tsc --noEmit
cd ../tests && ./run-e2e.sh                                        # drives the app in a browser
```

## Conventions

- **Two audiences, two places.** The student app has no teacher link and no setup screens (no keys, no server
  address): everything comes from our server. Students use the tabs. Teachers use the teacher area (`/teacher`,
  `/teacher-class`), which has its own header (`ui/teacher-bar.tsx`) and never shows the student welcome steps.
- **Local-first.** The app works with no account and no network, apart from prices. Classes are optional.
- **Children use this.** No photos, no email addresses. Sudhi chose (2026-11-25) to collect the student's full
  name: it is stored as `full_name` and sent only to that student's teacher. Classmates, leaderboards and school
  tables only ever get first name and last initial (`name`). Never add `full_name` to a student-facing response.
  Do not add anything that collects more without asking Sudhi first.
- **Expo APIs change between SDK versions.** Check the installed package's `.d.ts` in `node_modules` before using
  an Expo API; do not write it from memory.
- **Every pressable has an `accessibilityLabel`.** The end-to-end test finds controls by label, and screen readers
  need it.
- **Colours come from `src/lib/theme.ts`** and are read at render time (`C.accent`, with `C.onAccent` for anything
  drawn on it), so the colour picker and dark mode work. Do not copy them into module-level constants or
  `StyleSheet.create`. Text sizes go through `Txt` (or multiply by `T.scale`) so the Large text setting works.
- **TEMPORARY (since 2026-11-26): Settings → "Reset this device" is back for the demo period.** Remove it (and
  its test) before real classes start; ask Sudhi first.
- **Students cannot reset or start over.** A student in a class has Settings → Sign out (for shared tablets).
  The only full reset is "Reset this device" on `/teacher`, which is also how Sudhi tests from fresh.
- **No `Alert.alert`.** Use the promise-based dialogs in `src/ui/overlay.tsx`; they also work in the browser test.
- **Use the finance term people can look up**, with the plain meaning beside it: "Beta", "Market cap", "P/E". A
  client could not find "Jumpiness" anywhere but in this app.
- **"Level" means a group of lessons; the ladder (Rookie to Tycoon) is "Rank".** Do not mix the two words.
- **Plain words in the interface.** Lessons are pitched at ages 12 to 14: proper terms, each explained once, and
  real companies as examples (Sudhi found a lemonade-stand story too childish). Badges and levels reward learning and spreading
  risk, never trading often.
- **Bundled images get numeric file names.** Android merges asset names that differ only in punctuation or case.
- **Secrets never go in the repo:** data keys, tokens, signing keys, `.dev.vars`.
- **Changing the server's tables:** the class server may be live with real classes. Add columns with a guarded
  `ALTER TABLE`; never drop or rename what is there.

## Limits of a Claude session

- An Android APK cannot be built inside the session. GitHub Actions builds it.
- Action artifacts cannot be downloaded from the session; release assets can, which is why the workflow attaches
  the APK to a release.
- `gh` works for REST (`gh api repos/...`, `gh run view`, `gh run watch`) but GraphQL-backed commands fail.
- The Cloudflare connector can create and query D1 databases but cannot deploy a Worker. Sudhi deploys from the
  Cloudflare dashboard (README, "The class server").
