# SilverBullet Project Wiki

SilverBullet is a private fitness tracker for workouts, training programs, nutrition, and body-composition progress. The web and mobile apps share an API and PostgreSQL data model. Accounts are approved individually, and personal tracker records are scoped to the signed-in account.

## Current product areas

- Workout logging, editable programs and routines, per-profile defaults, and a timed rest flow.
- Custom exercises with modality-aware inputs, including cardio duration.
- Body measurements, body-composition calculations, progress history, and private progress photos.
- Nutrition logs, user profiles, account authentication, and administrator access management.

See [Profile and body progress](Profile-and-Body-Progress) for account settings, independent unit preferences, password management, exercise progress, and measurement history.

## Privacy

Each account can access only its own tracker records. Administrators can grant or revoke account access, but cannot list, view, or retrieve body progress photos or photo metadata.

## Feature history and decisions

- [Main-branch history](Release-History) lists the repository’s initial commits and every change included in the twelve recorded pushes to `main` through `S-20261221`.

### Training programs and workout logging

- Program and routine screens support editing saved programs, changing routine contents and order, selecting an active program, and starting a workout from a routine. This addresses the reported issue where existing Push/Pull/Legs programs could not be edited or started.
- The Workout Log page can draft an editable quick workout from recent history, exercise availability, and estimated recovery; muscle controls vary by workout style, and cardio suggestions reflect the selected equipment. See the [Workout logging guide](Workout-Logging).
- The goal-based planner builds routines from compatible exercises and available session time. It shows a seven-position Workout Day/Rest Day schedule, supports up to six workouts weekly, and offers Standard routines or High variety lists that rotate in two-week blocks. Saved High variety routines appear in week and session order; see the [Training programs guide](Training-Programs).
- Workout forms use modality-aware fields: resistance training uses sets, reps, and load; cardio uses duration and relevant distance data. Custom exercises can be created directly from routine or custom-workout flows when search has no match.
- Profile defaults initialize new workouts, while each workout can add, remove, or reorder sets and adjust rest duration in 15-second steps. Marking a set done starts the rest timer. It auto-dismisses, advances focus, plays three rising dings during the final five seconds, then plays a boxing bell at completion.

Reasoning: modality determines which fields are meaningful. Profile defaults reduce repeated setup but remain overridable per workout. Automatic dismissal and focus movement keep the next set ready to log.

Key files: `artifacts/fitness-tracker/src/pages/programs.tsx`, `artifacts/fitness-tracker/src/pages/new-workout.tsx`, `artifacts/fitness-tracker/src/pages/workouts.tsx`, `artifacts/fitness-tracker/src/pages/profile.tsx`, `artifacts/fitness-tracker/src/components/exercise-creator.tsx`, `artifacts/fitness-tracker-mobile/app/programs.tsx`, `artifacts/fitness-tracker-mobile/app/workout-new.tsx`, `artifacts/fitness-tracker-mobile/app/(tabs)/profile.tsx`, `artifacts/fitness-tracker-mobile/components/RoutineEditorModal.tsx`, `artifacts/fitness-tracker-mobile/components/CustomExerciseModal.tsx`, `artifacts/fitness-tracker/public/boxing-bell.wav`, and `artifacts/fitness-tracker-mobile/assets/sounds/`.

See the [Workout logging guide](Workout-Logging) for timed static holds, workout milestones, and picker labels.

### Exercise library and modality

- Custom exercise forms capture equipment, primary and secondary muscles, and fields appropriate to the selected modality. Cardio is explicit and uses duration-based inputs instead of resistance sets and reps.
- API validation and persistence carry modality through saved exercises, routine entries, and workout sets.

Reasoning: one exercise library supports different training types without presenting irrelevant units. The same modality contract is used by search, editing, routines, and logging.

Key files: `artifacts/fitness-tracker/src/components/exercise-creator.tsx`, `artifacts/fitness-tracker/src/pages/exercises.tsx`, `artifacts/fitness-tracker/src/pages/new-workout.tsx`, `artifacts/fitness-tracker-mobile/components/CustomExerciseModal.tsx`, `artifacts/fitness-tracker-mobile/app/exercises.tsx`, `artifacts/api-server/src/routes/exercises.ts`, `artifacts/api-server/src/routes/programs.ts`, `artifacts/api-server/src/routes/workouts.ts`, `lib/db/src/schema/exercises.ts`, and `lib/api-spec/openapi.yaml`.

### Profile and rest-timer defaults

- Profile settings provide default rest duration, set count, and rep count, which load into new workouts. The web Profile also provides a strength-progress chart, password management through Clerk, and independent unit controls. Weight, distance, and body-measurement preferences are shared with the mobile app; only the web Profile uses the dropdown layout.
- Users can choose kg or lb, km or mi, and cm or in independently. Saved values remain canonical, and height follows the body-measurement preference.
- The timer starts when a set is marked done, auto-dismisses, advances input focus, plays three progressive alerts in the final five seconds, and plays the completion bell.

Reasoning: separate preferences let users choose familiar units per category without changing historical values. See [Profile and body progress](Profile-and-Body-Progress) for current settings and history behavior.

Key files: `artifacts/fitness-tracker/src/pages/profile.tsx`, `artifacts/fitness-tracker/src/pages/new-workout.tsx`, `artifacts/fitness-tracker-mobile/app/(tabs)/profile.tsx`, `artifacts/fitness-tracker-mobile/app/workout-new.tsx`, `artifacts/fitness-tracker/public/boxing-bell.wav`, and `artifacts/fitness-tracker-mobile/assets/sounds/rest-ding-1.wav`, `rest-ding-2.wav`, and `rest-ding-3.wav`.

### Body measurements and composition

- Body measurements are stored over time for supported body areas, with a body-part selector for historical trends. The entire-body comparison uses front and back atlas views to highlight relative circumference changes. Male and female profiles use the corresponding anatomy; highlights are circumference proxies, not direct measures of muscle mass.
- The web Logbook previews five recent measurements. When older entries exist, “View More” opens paginated history with 10 entries by default and 25- or 50-entry options; edit and delete actions remain available.
- The calculator uses available profile/body inputs, BMI, and the Navy tape estimate. It converts measurements to centimeters for the equation; weight and body-measurement preferences are independent.
- Age is derived from date of birth. Without a date of birth, the profile shows a neutral prompt. Birthday-based coaching notifications are a future roadmap idea and are not currently sent.

Reasoning: historical measurements show change rather than only a current value; bounded previews keep the page concise while pagination exposes older records.

Key files: `artifacts/fitness-tracker/src/pages/body.tsx`, `artifacts/fitness-tracker/src/pages/profile.tsx`, `artifacts/fitness-tracker/src/pages/body-heatmap-preview.tsx`, `artifacts/fitness-tracker-mobile/app/(tabs)/body.tsx`, `artifacts/fitness-tracker-mobile/app/(tabs)/profile.tsx`, `lib/body-composition/src/index.ts`, `artifacts/api-server/src/routes/body-metrics.ts`, `artifacts/api-server/src/routes/profile.ts`, `lib/db/src/schema/body-metrics.ts`, `lib/db/src/schema/profile.ts`, and `.agents/memory/navy-body-fat-units.md`.

See [Profile and body progress](Profile-and-Body-Progress) for unit selection, the Profile password flow, strength history, and Body Logbook details.

### Private progress photos

- Users can upload progress images with date/time, place, and comments. Thumbnail previews open a gallery with previous/next controls, keyboard navigation on web, and close behavior that returns to the Body page.
- Images are stored in private object storage. The API verifies ownership for photo listing, upload completion, and image retrieval. Administrator routes expose account access state only, and administrators are denied photo routes.

Reasoning: body photos are sensitive, so authorization is enforced on the server and storage objects are private. Clients upload bytes directly to storage using a signed URL; PostgreSQL stores owner and queryable metadata rather than image bytes.

Key files: `artifacts/fitness-tracker/src/pages/body-photos.tsx`, `artifacts/fitness-tracker-mobile/components/BodyProgressPhotos.tsx`, `artifacts/api-server/src/routes/body-photos.ts`, `artifacts/api-server/src/lib/objectStorage.ts`, `artifacts/api-server/src/lib/objectAcl.ts`, `artifacts/api-server/src/routes/storage-public.ts`, and `lib/db/src/schema/body-photos.ts`.

### Authentication, account access, and record isolation

- Web and mobile apps include account registration and sign-in. Administrators can approve or revoke accounts. A pending user can share their account ID for access setup.
- Personal data is scoped to the authenticated account across workouts, programs/routines, profile, nutrition, exercises, and body records. The initial verified administrator can claim older unowned records.
- Revoked or changed auth state clears user-scoped client caches and prevents continued access.

Reasoning: the user requested account credentials and private data per account. The initial administrator can retain the existing legacy dataset without leaving unowned records visible to every account. Administrators manage access but cannot view private photos.

Key files: `artifacts/fitness-tracker/src/App.tsx`, `artifacts/fitness-tracker/src/pages/access-pages.tsx`, `artifacts/fitness-tracker/src/pages/admin-users.tsx`, `artifacts/fitness-tracker-mobile/app/_layout.tsx`, `artifacts/fitness-tracker-mobile/app/(auth)/sign-in.tsx`, `artifacts/fitness-tracker-mobile/app/(auth)/sign-up.tsx`, `artifacts/fitness-tracker-mobile/app/access-pending.tsx`, `artifacts/api-server/src/app.ts`, `artifacts/api-server/src/middlewares/access.ts`, `artifacts/api-server/src/middlewares/clerkProxyMiddleware.ts`, `artifacts/api-server/src/routes/auth.ts`, `artifacts/api-server/src/routes/admin.ts`, and `lib/db/src/schema/account-access.ts`.

### Roadmap, product name, and technical identifiers

- `ROADMAP.md` records future birthday-based training nudges, including a six-month lead-in to a milestone birthday. The app does not send these notifications yet.
- Visible web, mobile, authentication, logo, permission, artifact, and API labels use SilverBullet consistently.
- Stable technical identifiers (workspace package names, mobile bundle identifiers, URL paths, and the existing theme-storage key) remain unchanged to preserve installed-app identity and saved preferences.

Key files: `ROADMAP.md`, `replit.md`, `artifacts/fitness-tracker/index.html`, `artifacts/fitness-tracker/public/logo.svg`, `artifacts/fitness-tracker/src/App.tsx`, `artifacts/fitness-tracker/src/components/layout.tsx`, `artifacts/fitness-tracker/src/pages/access-pages.tsx`, `artifacts/fitness-tracker/src/pages/admin-users.tsx`, `artifacts/fitness-tracker-mobile/app.json`, `lib/api-spec/openapi.yaml`, `artifacts/fitness-tracker/.replit-artifact/artifact.toml`, and `artifacts/fitness-tracker-mobile/.replit-artifact/artifact.toml`.

### Platform and data-contract notes

- OpenAPI is the API contract source of truth. After edits, run `pnpm --filter @workspace/api-spec run codegen`; generated files are in `lib/api-client-react/src/generated/` and `lib/api-zod/src/generated/`.
- Drizzle schema changes are in `lib/db/src/schema/` and require the repository's database push workflow.
- Expo SDK 54's React 19.1.0 pin is retained because Expo's compatibility mapping takes precedence over the installed Clerk peer-range warning; recheck when upgrading either package family.

Key files: `lib/api-spec/openapi.yaml`, `lib/api-client-react/src/generated/`, `lib/api-zod/src/generated/`, `lib/db/src/schema/`, and `replit.md`.

Last updated: S-20261223

[Sprint changelog](https://github.com/aashgaurav/silverbullet/blob/S-20261223/docs/CHANGELOG.md#s-20261223---draft)