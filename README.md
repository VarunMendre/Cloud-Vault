# CloudVault (Storage Drive)

CloudVault is a personal cloud storage application with a React frontend and an Express/MongoDB backend. It supports file and folder management, sharing, invite-style public links, Google Drive imports, subscriptions, and storage enforcement across user plans.

## What this project contains

- `client/` - Vite + React app for the user interface
- `server/` - Node.js + Express API for auth, storage, sharing, and subscriptions
- `docs/` - supporting documentation
- `Screenshots/` - product screenshots used in this README

## Core features

- Email/password signup and login
- Google OAuth and GitHub OAuth login
- OTP-based registration flow
- Folder-based cloud file management
- S3-backed uploads and downloads
- File rename, delete, and metadata views
- Public share links and direct sharing with collaborators
- "Shared with me" and "Shared by me" views
- Google Drive import
- Subscription plans with storage limits
- Razorpay-powered plan changes and billing flows
- Redis-backed session and rate limiting support
- Security hardening with validation, sanitization, and middleware checks

## Tech stack

### Frontend

- React 18
- Vite
- React Router v7
- Context API and custom hooks
- Tailwind CSS v4 and custom CSS
- Axios
- Lucide React and React Icons
- DOMPurify, input-otp, clsx, tailwind-merge

### Backend

- Node.js
- Express.js
- MongoDB with Mongoose
- Redis
- AWS S3 and CloudFront
- Google OAuth / GitHub OAuth
- Razorpay
- Resend
- Zod validation
- Express rate limiting

## Project structure

```text
Storage-Drive/
|-- client/
|   |-- src/
|   |   |-- apis/
|   |   |-- components/
|   |   |-- context/
|   |   |-- lib/
|   |   `-- routes/
|   |-- public/
|   `-- README.md
|-- server/
|   |-- config/
|   |-- controllers/
|   |-- cron-jobs/
|   |-- handlers/
|   |-- middlewares/
|   |-- models/
|   |-- routes/
|   |-- services/
|   |-- utils/
|   `-- validators/
|-- docs/
|-- Screenshots/
`-- README.md
```

## Key frontend routes

- `/` - landing page or directory view depending on host
- `/login` - sign in
- `/register` - registration
- `/directory/:dirId` - folder view
- `/users` - users list
- `/users/:userId/files` - files owned by a user
- `/settings` - account settings
- `/plans` - available plans
- `/subscription` - current subscription details
- `/change-plan` - plan change flow
- `/shared-with-me` - shared resources received
- `/share` - sharing dashboard
- `/share/shared-with-me` - items shared with the user
- `/share/shared-by-me` - items shared by the user
- `/shared/link/:token` - public share link landing page
- `/share/manage/:resourceType/:resourceId` - permission management

## Key backend routes

### Auth

- `POST /auth/send-otp`
- `POST /auth/verify-otp`
- `POST /auth/google`
- `POST /auth/github`

### Files

- `GET /files/:id`
- `GET /files/details/:id`
- `PATCH /files/:id`
- `DELETE /files/:id`
- `POST /files/uploads/initiate`
- `POST /files/uploads/complete`
- `POST /files/uploads/cancel`

### Directories

- `GET /directories/:id?`
- `POST /directories/:parentDirId?`
- `PATCH /directories/:id`
- `DELETE /directories/:id`

### Sharing

- `GET /share/dashboard/stats`
- `GET /share/dashboard/activity`
- `GET /share/shared-with-me`
- `GET /share/shared-by-me`
- `GET /share/collaborators`
- `POST /share/:resourceType/:resourceId/share`
- `PATCH /share/:resourceType/:resourceId/share/:userId`
- `DELETE /share/:resourceType/:resourceId/share/:userId`
- `POST /share/:resourceType/:resourceId/share-link`
- `PATCH /share/:resourceType/:resourceId/share-link`
- `DELETE /share/:resourceType/:resourceId/share-link`
- `GET /share/link/:token`

### Subscriptions

- `POST /subscription`
- `POST /subscription/cancel`
- `POST /subscription/:id/pause`
- `POST /subscription/:id/resume`
- `GET /subscription/details`
- `GET /subscription/invoice`
- `GET /subscription/status/:id`
- `GET /subscription/eligible-plans`
- `POST /subscription/change-plan`

### Import

- `POST /import/google-drive`

## Local setup

### Backend

```bash
cd server
npm install
npm run dev
```

Create `server/.env` with the required values for:

- `PORT`
- `MONGO_URI`
- `REDIS_HOST`
- `REDIS_PORT`
- `REDIS_PASSWORD`
- `MY_SECRET_KEY`
- `CLIENT_ORIGIN`
- AWS credentials and CloudFront settings
- Google OAuth credentials
- GitHub OAuth credentials
- Razorpay credentials

### Frontend

```bash
cd client
npm install
npm run dev
```

## Helpful scripts

### `server/package.json`

- `npm run dev` - start the backend with env-file support
- `npm run setup` - run backend setup logic
- `npm start` - start the backend

### `client/package.json`

- `npm run dev` - start Vite on `--host`
- `npm run build` - production build
- `npm run lint` - ESLint
- `npm run preview` - preview the build
- `npm run test` - run local test script

## Notes

- The backend uses middleware-based auth and access checks for uploads and downloads.
- User storage, subscriptions, and sharing are handled separately, with plan limits enforced server-side.
- The frontend includes a dedicated sharing area, settings screens, and subscription workflows rather than a single monolithic dashboard.

## License

ISC

