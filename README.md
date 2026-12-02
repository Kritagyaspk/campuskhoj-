# CampusKhoj — College Lost & Found Portal

A responsive front-end demonstration for a college lost-and-found portal.

## Features in this demo
- Home page and approved listing browser
- Lost/found report submission
- New reports stay pending until admin approval
- Demo admin dashboard to approve/reject reports, mark items returned, and remove listings
- Claim form for found items
- Search and filters

## Run locally
Open `index.html` in a browser. No build step is required.

## Demo admin access
- Open **Admin**
- Password: `KhojAdmin2026`

## Important limitations
This is a **front-end presentation prototype**, not a production-ready multi-user service. Data is stored in the current browser's localStorage, so it is not shared across students or devices. The demo password is visible in the client-side source and is not secure authentication. Do not use real student personal information or rely on this for actual campus operations.

For a real deployment, add a backend API, database, server-side admin authentication and role checks, verified college email, secure image storage, and privacy/security review.

## GitHub Pages
The site entry point is `index.html`. To publish it, open the repository's **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub will show the public website URL there once deployment completes. A private repository may require an eligible GitHub plan for Pages; repository privacy and website visibility are separate.
