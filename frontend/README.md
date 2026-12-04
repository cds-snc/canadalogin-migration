# CanadaLogin - Migration Frontend Application

This is the React and GC Design System frontend for the CanadaLogin migration application. It guides users through linking their existing sign-in method for a participating Government of Canada service to their CanadaLogin account, or skipping linking and returning to the service. The migration flow includes English and French pages, legacy language synchronization, confirmation and recovery pages.

## Running the Application

### Prerequisites

- node/npm should be installed on your machine or you can run this repository in a devcontainer to have them automatically available
- the back-end API should be running on port 8000 (see backend folder for instructions)

### Run the application locally

1. Install dependencies locally:

   ```bash
   cd frontend
   npm install
   ```

2. Run the development server:

   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:3000`

### Optional environment variables

You can override the legacy language sync endpoint and timeout:

```env
VITE_LEGACY_LANGUAGE_API_URL=https://lang-canada.fjgc-gccf.gc.ca/v1/lang
VITE_LEGACY_LANGUAGE_TIMEOUT_MS=1500
```

Notes:

- The language sync call is browser-side and uses `credentials: include`.
- Language API values beginning with `en` or `fr` (such as `eng`, `fra`, `en-CA`, or `fr-CA`) are normalized to the app's `en` and `fr` routes.
- If the external language API fails, the app falls back to the language in the callback URL (`/en` or `/fr`).

3. Run tests:

   ```bash
   npm run test
   ```

See package.json scripts for additional commands.

4. Run Storybook:
   ```bash
   npm run storybook
   ```

### Running Vitest

To execute a specific unit test file, specify your file path:

```bash
npx vitest run src/features/DoubleSignIn/components/__tests__/LinkPrompt.test.jsx
```

To update snapshots for a specific test:

```bash
npx vitest run src/__tests__/components/Layout/SessionTimeoutModal.snapshot.test.jsx -u
```

vitest docs:

- [Vitest CLI Documentation](https://vitest.dev/guide/cli.html)

## Migration recovery pages

The missing-service recovery page uses the approved English and French content,
with links to participating services and CanadaLogin help. The session-ended and
service-unavailable pages still use provisional content. Edit the `Recovery` section in
[`en.json`](src/locales/en/en.json) and [`fr.json`](src/locales/fr/fr.json).

| Reason                | When it applies                                                  | English heading                         |
| --------------------- | ---------------------------------------------------------------- | --------------------------------------- |
| `missing-rp-context`  | No usable client ID is available for the migration flow.         | Service not found                       |
| `session-ended`       | The authenticated session has expired or is no longer available. | Your session has ended                  |
| `service-unavailable` | A service failure prevents the request from completing.          | This service is temporarily unavailable |

New authentication requires a nonblank client ID from the request or an existing
saved session. Missing or blank request values do not overwrite a saved client ID.
The backend also checks for a usable RP configuration before attempting the Skip
audit update.

With the frontend running locally, preview `/en/error/missing-rp-context`,
`/en/error/session-ended`, and `/en/error/service-unavailable`. Replace `en` with
`fr` to review the French copy. These public routes render without a backend or
authenticated session. Keep them outside the user/session providers so the error
page remains available when session loading fails.

Keep the reason codes stable when updating copy; they connect backend responses,
frontend recovery routing, and regression tests.
