# Trabaho.ph — Philippine Job Board Landing Page

![Trabaho.ph landing page screenshot](screenshot.png)

## What this is for

A single-file static website (HTML + CSS + JavaScript) for **Trabaho.ph**, a job board for job openings across the Philippines. Job seekers can search and filter jobs, see salary and work setup, and send an application through a modal form. Employers can view posting details and pricing.

## Features

- **Search** — find roles by title, company, or location.
- **Category filters** — All, Admin & HR, IT & Engineering, Customer Service, Sales & Marketing, and Remote only.
- **Job listings** — each row shows the company, location, posting date, salary range, work setup (Remote, On-site, Hybrid), and an **Apply** button.
- **Application modal** — a short form (full name, email, résumé link, optional note) with a confirmation message after submitting.
- **How it works** — a three-step guide for job seekers.
- **For employers** — posting details and pricing (₱899 per listing, 30 days).

## Notes

- Everything lives in one file: `index.html`. There is no backend or database.
- Listings are demo data in the `jobs` array inside the `<script>` tag.
- The application form only shows a confirmation message; it does not send data anywhere yet.
- Fonts (Fraunces and Figtree) are loaded from Google Fonts.

## Run locally

Open `index.html` in any modern browser — no build step or server needed.
