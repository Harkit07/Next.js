# Next.js Learning Projects

This repository contains a collection of standalone Next.js practice applications.
The projects progress from basic App Router pages and navigation to API routes,
dynamic routing, and a full NextAuth authentication profile application.

## Technology

- Next.js 15.5.4 with the App Router
- React 19.1
- JavaScript and TypeScript
- Tailwind CSS 4
- ESLint 9
- Turbopack for development and builds
- MongoDB, NextAuth, Cloudinary, bcryptjs, and Axios in the authentication project

## Projects

| Directory | Topic |
| --- | --- |
| `level1` | Basic Next.js App Router setup and page rendering |
| `level2` | Client components, React state, loading UI, and custom not-found UI |
| `level3` | Navigation with `Link`, the `useRouter` hook, and About/Contact routes |
| `level4` | TypeScript components, form handling, refs, and change events |
| `level5` | Route handlers for search, user, and post API endpoints |
| `level6` | Client-side API calls and examples for SSR, SSG, and ISR |
| `practice-project1` | Travel guide with destination pages, dynamic city routes, parallel routes, and local images |
| `practice-project2` | Authentication profile app with credentials and Google login |

Each directory is an independent project with its own `package.json`, source files,
and dependencies. No install or run command at the repository root is provided.

## Getting Started

Node.js and npm are required. From the repository root, change into any project
directory and install its dependencies:

```powers
cd "level1"
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). To run another project, stop the
current server and use the corresponding directory:

```powers
cd "..\practice-project2"
npm install
npm run dev
```

## Available Scripts

Every project provides these npm scripts:

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start the Next.js development server with Turbopack |
| `npm run build` | Create a production build with Turbopack |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |

JavaScript projects use `src/app/page.js` or `src/app/page.jsx`.
TypeScript projects use `src/app/page.tsx`.

## Practice Project 1

`practice-project1` is a travel guide UI focused on routing:

- Shared navigation in `src/components/Nav`
- Destination listing and city detail routes
- Dynamic cities such as Paris, Tokyo, and New York
- Dedicated About and Contact pages
- Poppins font loading and a black themed layout

## Practice Project 2

`practice-project2` is an authentication and profile application:

- Credentials registration and login
- Google OAuth through NextAuth
- JWT sessions protected by middleware
- MongoDB user storage with Mongoose
- User context and session data
- Profile image and user information editing
- Cloudinary image uploads

Create a `.env.local` file inside `practice-project2` with the variables required
by the integrations:

```env
MONGODB_URL=
NEXT_AUTH_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

The Google provider and Cloudinary configuration require valid credentials. The
MongoDB URL must point to an accessible database.

## API Route Examples

The learning projects include route handlers under `src/app/api`:

- `/api/user` returns example JSON user data
- `/api/search` accepts a search query parameter
- `/api/post/[id]` returns a post ID from the dynamic route
- `/api/auth/[...nextauth]` handles NextAuth authentication
- `/api/auth/register` creates credentials users
- `/api/edit` updates the authenticated profile

## Production Build

Choose a project, install dependencies, and build it from that directory:

```powers
cd "practice-project1"
npm install
npm run build
npm run start
```