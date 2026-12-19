# UNILOOP

Your campus. Your people. Your possibilities.

UNILOOP is a student community website for New Horizon College of Engineering (NHCE): events, interest communities, project teammates, a student marketplace, shared study notes and campus polls, in one place.

**Live site:** https://uniloop-nhce.vercel.app

> Unofficial student project. Not affiliated with NHCE administration.

## Features

| Section | What it does | Status |
|---|---|---|
| Accounts | Sign up with name, USN, branch, semester, email; email confirmation; password reset | Live (Supabase Auth) |
| Interests | Pick interests after sign-up; saved to your profile | Live |
| Profile | Your details, interests and activity | Live |
| Campus Radar | Events with filters and RSVP | Sample data |
| Communities | Interest groups and a community feed | Sample data |
| Project Match | Post projects and find teammates | Sample data |
| Marketplace | Buy, sell or swap student essentials | Sample data |
| Study Hub | Notes and practice questions | Sample data |
| Campus Pulse | Anonymous polls | Sample data |

## Tech stack

- **Frontend:** a single `index.html` (HTML, CSS, vanilla JavaScript)
- **Backend:** [Supabase](https://supabase.com): Auth and Postgres with row-level security
- **Hosting:** [Vercel](https://vercel.com), auto-deployed from the `main` branch of this repo
- **Fonts:** Unbounded, Space Grotesk and Space Mono (Google Fonts)
- **Theme:** Y2K holographic: dark glass panels, chrome headings, iridescent gradients

## Database

`public.profiles` is created automatically for each new user by a trigger on `auth.users`.

| Column | Type | Notes |
|---|---|---|
| id | uuid | = auth user id |
| full_name | text | 3–80 characters |
| usn | text | unique, format `1NH26EC000` |
| branch | text | |
| semester | smallint | 1–8 |
| section | text | optional |
| interests | text[] | |
| role | text | student / club_admin / moderator / admin; students can't change it |

Row-level security: signed-in users can read profiles; each user can update only their own.

## Run locally

Any static server works:

```bash
npx serve .
```

Then add `http://localhost:3000/**` to Supabase → Authentication → URL Configuration → Redirect URLs.

## Roadmap

1. ~~Accounts, profiles, sign-in~~
2. Events and communities in the database
3. Project Match and Marketplace
4. Study Hub, polls and notifications
5. Admin moderation, testing, launch
