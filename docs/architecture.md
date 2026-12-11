# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Build React route components around the shared API client in `src/api/client.ts`. Preserve loading, empty, success, and accessible error states in every capability view, and use relative `/api` URLs unless `VITE_API_BASE_URL` is configured.
- Logic tier decision: Implement thin Express routes that validate requests and delegate persistence and aggregation behavior to explicit service functions. Keep Mongoose validation in schemas and business calculations in services.
- Data tier decision: Add required Mongoose fields and validation to the User, Team, Activity, and Workout models. Seed stable demo records with upserts and preserve unrelated database records and existing demo fixture identity.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and `minutes`; verify both IDs with `mongoose.Types.ObjectId.isValid()` and confirm that each referenced record exists. Create only valid activities, computing `points` and `occurredAt` in the service, and return deliberate `4xx` responses for all invalid input or references.
- Team management approach: Validate `name` and `mascot` through Mongoose, default `members` to an empty array, create the submitted team, and expose team members as IDs in list and create responses.
- Leaderboard approach: Aggregate activity `points` by team, join the team name, sort descending by total points, and assign ranks in sorted order starting at 1.
- Workout suggestions approach: Resolve the user by email, derive their recommendation priority from recent activity type and fitness goal, select matching workouts, explain the match in `reason`, and return `404` for an unknown email.

## Test plan

- Implementation order: data models and seed behavior, backend routes and services, frontend API-backed views, then builds.
- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - A failure in the four validation cases means model requirements are incomplete.
  - A seed failure means demo fixtures, idempotent upserts, or existing-team membership reconciliation are incomplete.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Activity failures mean request validation, reference checks, creation, or listing are incomplete.
  - Team failures mean team validation, member handling, or create/list behavior is incomplete.
  - Leaderboard failures mean aggregation, sorting, team names, or rank assignment are incomplete.
  - Workout failures mean email lookup or goal/activity matching is incomplete.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Route rendering failures mean API-backed activity, team, leaderboard, or workout views need work.
  - Loading, empty, or alert failures mean accessible presentation states are incomplete.
  - The workout request failure means the view is not using Mona's encoded email or shared API client correctly.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - A TypeScript failure means backend types or imports do not compile; it is separate from runtime contract failures.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - A TypeScript or Vite failure means the frontend implementation or bundle configuration does not compile.
- Passing order: run the data test, API test, and frontend test after their corresponding tier implementation; only proceed to build verification after both contract suites pass. Run a failing test first to confirm the missing behavior, implement the smallest corresponding change, and rerun the same test before expanding scope.
