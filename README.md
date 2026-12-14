# Personal Portfolio Website

This project is a Next.js portfolio starter based on the supplied Personal Portfolio assignment.

## Included
- Responsive navigation with mobile menu
- Hero section, About, education timeline, skills, projects, blog and contact form
- Project search, tag filtering and detail modal
- Dark/light mode toggle
- Supabase data loading and contact-message submission
- Supabase Auth admin sign-in at `/admin`
- SQL schema for projects, skills, posts, messages and page views

## Run locally
Install Node.js LTS. In this folder run:
```bash
npm install
# copy .env.example to .env.local, then add your Supabase values
npm run dev
```
Open http://localhost:3000

Windows PowerShell:
```powershell
Copy-Item .env.example .env.local
```

## Supabase setup
1. Create a project at https://supabase.com.
2. Run `supabase/schema.sql` in Supabase SQL Editor.
3. Copy Project URL and anon/public key from Project Settings → API into `.env.local`.
4. In Supabase Authentication, manually create your admin user. Do not expose service-role keys in frontend code.

## Personalize
Replace `Your Name`, `YOUR_USERNAME`, and `hello@example.com` in `app/page.tsx`.
Update the sample education, projects, tags and skill levels to match your real experience.
Add your resume PDF as `public/resume.pdf` (create `public` folder).
Update project repository and demo URLs.

## GitHub upload
Create an empty repository on GitHub, then run in this folder:
```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/personal-portfolio.git
git push -u origin main
```
Do not commit `.env.local`.

## Vercel deployment
1. Sign in to https://vercel.com with GitHub.
2. Add New → Project → import this repository.
3. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in Environment Variables.
4. Click Deploy. Pushes to GitHub main will trigger redeployments.

## Assignment completion status
This is a starter implementation, not yet a fully production-grade final submission. The public page reads project, skill and post rows from Supabase and inserts contact messages. The admin page currently signs in and creates projects; full CRUD screens for every content type, admin-role-only authorization, image upload, Markdown syntax highlighting, article reading-time and view counter, analytics dashboard, and live GitHub API contribution graph still need implementation and testing. The SQL example's authenticated policies should be tightened to a dedicated admin role before public production use.
