# NW Government Jobs Portal — Go Live Guide
## KAGISO LE TSWELELOPELE

---

## WHAT YOU NEED (all free)
- A computer with internet
- GitHub account → github.com (free)
- Supabase account → supabase.com (free)
- Vercel account → vercel.com (free)

---

## STEP 1 — Set Up Your Database (Supabase)

1. Go to **https://supabase.com** → Sign Up (free)
2. Click **"New Project"**
   - Name: `nw-jobs-portal`
   - Database Password: choose a strong password (save it!)
   - Region: choose **South Africa** or nearest
3. Wait ~2 minutes for project to start
4. Click **"SQL Editor"** in the left sidebar
5. Click **"New Query"**
6. Open the file `supabase/schema.sql` from this folder
7. Copy ALL the text and paste it into the SQL editor
8. Click **"Run"** — this creates your tables and adds the 25 starter jobs
9. Go to **Project Settings → API**
10. Copy:
    - **Project URL** (looks like: https://abcxyz.supabase.co)
    - **anon public key** (long string starting with "eyJ...")

---

## STEP 2 — Put Your Code on GitHub

1. Go to **https://github.com** → Sign In → New Repository
   - Name: `nw-jobs-portal`
   - Set to **Private** (so only you can see the code)
   - Click "Create repository"
2. On your computer, install **Node.js** from https://nodejs.org (LTS version)
3. Open Terminal / Command Prompt and run:

```bash
cd nw-jobs-live        # go into this folder
npm install            # installs dependencies
```

4. Copy `.env.example` to `.env.local` and fill in your Supabase values:
```
REACT_APP_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
REACT_APP_SUPABASE_ANON_KEY=YOUR_ANON_KEY_HERE
REACT_APP_ADMIN_PASSWORD=YourSecurePassword123!
```

5. Test it works locally:
```bash
npm start
```
Open http://localhost:3000 — if you see the portal, it's working!

6. Push to GitHub:
```bash
git init
git add .
git commit -m "NW Jobs Portal v1"
git remote add origin https://github.com/YOUR_USERNAME/nw-jobs-portal.git
git push -u origin main
```

---

## STEP 3 — Deploy Live on Vercel (your website URL)

1. Go to **https://vercel.com** → Sign Up with GitHub
2. Click **"Add New Project"**
3. Click **"Import"** next to your `nw-jobs-portal` repository
4. Under **"Environment Variables"**, add:
   - `REACT_APP_SUPABASE_URL` = your Supabase URL
   - `REACT_APP_SUPABASE_ANON_KEY` = your anon key
   - `REACT_APP_ADMIN_PASSWORD` = your chosen admin password
5. Click **"Deploy"**
6. Wait ~3 minutes
7. Vercel gives you a live URL like: **https://nw-jobs-portal.vercel.app** 🎉

---

## STEP 4 — Custom Domain (Optional but Professional)

To get a domain like **jobs.nwpg.gov.za**:

1. In Vercel → go to your project → **"Domains"**
2. Add your domain
3. Contact SITA (sita.co.za) or your IT department to point the DNS

For a temporary professional domain (R150/year):
- Buy `nwgovjobs.co.za` at **domains.co.za**
- Point it to Vercel in your domain settings

---

## STEP 5 — Share With Government Departments

Send this email to each department HR officer:

---
**Subject: New Online Recruitment Portal — Action Required**

Dear HR Manager,

The North West Province Government Jobs Portal is now live at [YOUR URL].

As a recruiter, you can:
- Log into the Admin Panel using the provided password
- Post new vacancies for your department
- View and manage all applications
- Update application statuses (Shortlisted, Interviewed, etc.)
- Email applicants directly from the system

Admin login: [YOUR URL] → click "Admin" button
Password: [SEND SEPARATELY]

For technical support contact: [YOUR EMAIL]

---

## ADMIN PANEL GUIDE

Access: Click the **🔐 Admin** button on the website

**Dashboard** — See total jobs, applications, shortlisted, successful counts

**Manage Jobs** — Edit or delete existing vacancies

**Post Job** — Add new vacancies (they go live immediately)

**Applications** — View all applicants, update their status:
- Submitted → Under Review → Shortlisted → Interviewed → Successful/Unsuccessful
- Click "Email Applicant" to contact them directly

---

## KEEPING IT ALIVE (Automated)

Vercel keeps your site live 24/7 automatically — no action needed.

Supabase free tier stays active as long as the project is used at least once every 7 days. Since applicants will visit daily, this won't be an issue.

---

## COSTS

| Service  | Cost        | What it gives you              |
|----------|-------------|--------------------------------|
| Supabase | FREE        | Database, up to 50,000 rows    |
| Vercel   | FREE        | Hosting, unlimited traffic     |
| Domain   | ~R150/year  | Professional .co.za address    |
| **TOTAL**| **~R150/yr**| Full government jobs portal    |

---

## SUPPORT & UPGRADES

Future upgrades available:
- PDF export of Z83 form
- SMS notifications to applicants (via Twilio)
- Email notifications when status changes
- Integration with PERSAL (government HR system)
- Multiple admin roles per department

For help: Review the Supabase docs at supabase.com/docs
