# HostelSync Attendance

A responsive hostel warden workspace for enrolling students and recording daily phone submission status by academic year.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — the workspace PostgreSQL connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/hostelsync/src/App.tsx` — responsive attendance, enrollment, search, report, and settings UI
- `artifacts/hostelsync/src/index.css` — HostelSync visual tokens and layout styles
- `lib/api-spec/openapi.yaml` — source of truth for student, attendance, and report contracts
- `artifacts/api-server/src/routes/hostelsync.ts` — server handlers, seed roster, masking, and report aggregation
- `lib/db/src/schema/hostelsync.ts` — persistent student and attendance tables with uniqueness rules

## Architecture decisions

- Student IMEI values are stored for enrollment but returned with a masked value for directory/search views.
- Calendar attendance dates are kept as `YYYY-MM-DD` strings to avoid timezone shifts.
- Attendance updates use an upsert keyed by student and date, so tapping a new status replaces the previous one safely.
- The daily UI polls attendance and summary data every five seconds so multiple open devices converge without requiring a separate realtime broker.

## Product

- Enroll and edit students with academic year, room, branch, roll number, IMEI, and serial number.
- Mark submitted, not submitted, or permission status with one tap.
- Search the directory and review weekly or monthly submission percentages.
- Use the same persistent workspace from any device that can access the running app.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Run API code generation after changing `lib/api-spec/openapi.yaml`.
- Keep `format: date` off calendar query fields while the workspace uses Zod 3; generated query schemas otherwise become `Date` inputs unexpectedly.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
