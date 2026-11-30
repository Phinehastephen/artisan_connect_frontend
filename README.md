# Frontend application

This repository contains the React/Vite client. The Django REST API is
maintained separately in `Phinehastephen/artisan_connect`.

Install dependencies and start the frontend development server from this
folder:

```powershell
npm install
npm run dev
```

Create a local environment file from the tracked template:

```powershell
Copy-Item .env.example .env.local
```

Set `VITE_API_BASE_URL` in `.env.local` to the API base URL. For local
development, the template uses:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000/api/v1
```

Vite reads this value when starting the dev server or building the frontend.
Restart the dev server after changing it. For a hosted or Docker build, set
`VITE_API_BASE_URL` in the build environment; changing it requires rebuilding
the frontend. All `VITE_` variables are included in browser-visible code, so
use this only for public configuration such as the API URL, never for secrets.
Local environment files are ignored by Git; `.env.example` is the shareable
template.

Start the backend separately from its repository:

```powershell
git clone https://github.com/Phinehastephen/artisan_connect.git
cd artisan_connect
python backend/manage.py runserver
```

The backend must allow the frontend's origin in `CORS_ALLOWED_ORIGINS`. Build
and lint this frontend with `npm run build` and `npm run lint`.

## Page layout

The React app uses a shared header and footer, a light/dark theme toggle, and
role-protected customer, artisan, and web-admin workspaces. Workspace sections
below are tabs within the workspace page, not separate URL routes.

### Public and account pages

| Page | Route | Purpose |
| --- | --- | --- |
| Sign in / default page | `/` and `/login` | Authenticates a user and sends them to the workspace for their account role. Includes a password visibility toggle and a link to password reset. |
| Workspace chooser | `/workspaces` | Introduces the customer, artisan, and administration workspaces and lets visitors choose where to go. |
| Create account | `/register` | Registers a customer or artisan. Artisan registration also collects offered services; new artisan accounts await administrator review. |
| Password reset | `/password-reset` | Guides a user through requesting an email code, verifying it, and setting a new password. |

### Customer workspace (`/customer`)

| Section | Purpose |
| --- | --- |
| Discover | Searches for a service using a description of the job, resolves a current or saved location, and displays matching nearby artisans on a map and in ranked results. Customers can provide structured job details and submit a booking request. |
| Bookings | Lists the customer's bookings and their progress. Customers can cancel eligible requests, confirm completed work or raise a dispute, review eligible completed bookings, and request a repeat booking. |
| Saved locations | Adds, edits, and removes up to five saved places. Address lookup provides candidate locations before one is saved. |
| Profile | Updates the customer's editable account and profile fields. Email and phone number are displayed as read-only. |

### Artisan workspace (`/artisan`)

| Section | Purpose |
| --- | --- |
| Jobs | Shows incoming and active booking requests. Artisans can accept or decline requests, mark travel and work progress, and mark work complete. |
| Profile | Shows the artisan profile and supports permitted profile edits. Verified artisans can submit a replacement service list with a reason and required qualification evidence; administrators review the request. |
| Reviews | Displays customer reviews associated with the artisan's work. |

### Web-admin workspace (`/admin`)

The web-admin workspace provides review queues for pending artisan verification,
service-change requests, and booking disputes. It displays the total artisan
count and lets authorized web administrators approve or reject applications
and service changes, download submitted evidence, and resolve disputes.

This React workspace is separate from the Django admin site, which is reserved
for super-administrator/back-office management.

The frontend communicates with the Django REST API; it does not connect
directly to the database. Features not listed above should not be assumed to be
available in the current frontend.
