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

- Presentation tier decision: Use React route-level components for `/activities`, `/teams`, `/leaderboard`, and `/workouts`, with the shared `getJson` API client and Bootstrap for layout. Each capability should expose an accessible loading state (a `role="status"` element), meaningful empty-state text, and `role="alert"` error feedback. Keep fetch and rendering concerns in presentation components rather than duplicating HTTP logic.
- Logic tier decision: Keep Express routes thin and put validation and capability orchestration in `octofitService.ts`. Routes should translate service results and deliberate 4xx errors into the `/api/*` responses; malformed IDs must be rejected before Mongoose can produce cast errors or 500 responses.
- Data tier decision: Define Mongoose schemas with required fields and ObjectId references, seed representative and linked fixtures, and make seeding idempotent for known fixtures without deleting unrelated records. MongoDB remains the only persistence tier.
- Activity tracking approach: Validate `userId` and `teamId` as well-formed ObjectIds, verify that both referenced records exist, and reject invalid input with 4xx responses. Create activities with the submitted user/team references, type, and minutes; compute a positive points value (initially one point per minute) and set `occurredAt` when the record is created.
- Team management approach: Require a team name and enforce the data contract for mascot and a default empty members array. Accept submitted members, preserve submitted `name` and `mascot` in responses, and return 400 for missing team names.
- Leaderboard approach: Aggregate activity points by team, total each team's points, sort highest totals first, and assign 1-based ranks in response order. Return entries shaped as `teamName`, `totalPoints`, and `rank`.
- Workout suggestions approach: Decode the route's email, find the matching user, and derive a focus from that user's fitness goal or recent activity pattern. Select matching seeded workouts and include a reason tied to the goal/activity pattern; return a deliberate 4xx for an unknown user.

## Test plan

Run the smallest tier suite before moving to the next tier, then run builds and repeat the contract suites after the implementation is complete.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Exercises Mongoose required fields/references and idempotent representative seed data.
  - A failure means the data contract is incomplete (for example, missing schema validation, links, or seed behavior), not an API or React problem.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Exercises activity/team writes and reads, deliberate invalid-input responses, leaderboard totals/ranking, and workout matching.
  - A failure means Express routing or `octofitService.ts` behavior diverges from the API contract; malformed-ID failures should be distinguished from Mongoose cast/500 failures.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Exercises API-data rendering, route requests, loading, empty, and error states.
  - A failure means presentation behavior or API URL/data handling does not match the contract; loading/empty/error assertions should be traced to the route-level component.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Runs TypeScript checking for the Express/Mongoose implementation.
  - A failure means a backend type or module issue remains; fix type errors before relying on runtime contract tests.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Runs frontend TypeScript checking and the Vite production build.
  - A failure means a React, routing, API-client, or Vite type/build issue remains.

Recorded baseline before implementation: data contracts had 4 failures and 1 pass; API contracts had 4 failures; frontend presentation contracts had 15 failures. The backend and frontend build commands have not been recorded in this plan baseline.
