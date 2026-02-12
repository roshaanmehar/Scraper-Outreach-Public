# Scraper & Outreach Solution

A full-stack **scraper and outreach solution** I built to collect business data (e.g. from Google Maps), enrich it with contact details and profiles, and run call and email campaigns from a single dashboard. This repo is a **public-facing showcase**: it contains only this README and the screenshots below. **The source code is private and not available in this repository.**

---

## What I Built

I built this to solve a clear workflow: **scrape** businesses by location and keyword, **view and filter** the results, and **run and track** outreach campaigns (calls and emails) so clients can scale lead generation and partnership onboarding.

- **Scraping:** The backend scraper pulls data from Google Maps, then visits business websites when available to extract phone numbers and emails. I also added a **profiler** that searches the wider internet to build a detailed profile for each business.
- **Backend:** I wrote the scraper in **Python** using **Selenium**, with a **Flask** API to authenticate and manage scrape requests. A separate backend scheduler handles campaign execution; for AI calling I integrated **ElevenLabs**. Data is stored in **MongoDB** (a later version of the system uses Supabase; this repo reflects the MongoDB-based version).
- **Frontend:** I built the UI with **Next.js**, **React**, and **TypeScript** so users can start scrapes, search and export results, configure call and email campaigns, and track leads through a campaign Kanban.

---

## Screenshots

Each screenshot below is from the `github` folder and shows a different part of the solution.

### 1. Outreach — Start a scrape

![Outreach — Start a scrape](Screenshot%202026-02-12%20131501.png)

This is the main **Outreach** screen. I added city and keyword inputs (e.g. "Aberdeen" and "restaurants") so users can define what and where to scrape. **Start Scrape** kicks off the job; **View Results** jumps to the results page. The top nav (Scrape, Results, Campaigns) ties the whole flow together.

---

### 2. Results — Search, filter, and launch campaigns

![Results — Search, filter, and launch campaigns](Screenshot%202026-02-12%20131513.png)

On the **Results** page I added search (by name, email, or phone), filters by **Database** (e.g. city/region) and **Collection** (e.g. restaurants), and sorting. Users can select records and use **Call Campaign** or **Email Campaign** to run outreach on the scraped contacts. The **Export** button lets them download filtered data. Each card shows key details (rating, reviews, address, phone, email, website) that came from the scraper and profiler.

---

### 3. Scrape view — Per-entity status and details

![Scrape view — Per-entity status and details](Screenshot%202026-02-12%20131626.png)

This view shows the **Scrape** dashboard as a grid of business cards. I made each card show status (**Idle**, **Processing**, **Processed**), category (e.g. Restaurant, Cafe), contact info, ratings, and when the record and its email were last scraped. That way users can see exactly what’s been collected and what’s still in progress for a given area (e.g. Leeds).

---

### 4. Configure Call Campaign — Schedule calls and emails

![Configure Call Campaign](Screenshot%202026-02-12%20131728.png)

When users start a **Call Campaign** from Results, this **Configure Call Campaign** modal opens. I added multiple **Call Attempts** with date/time and **Agent** (e.g. Female/Male) for the AI voice, plus an optional **Email Send Out** with its own schedule. This drives the backend scheduler and ElevenLabs-based caller so campaigns can run over time without manual dialling.

---

### 5. Campaign Tracking — Kanban pipeline

![Campaign Tracking](Screenshot%202026-02-12%20131744.png)

The **Campaigns** page is a **Campaign Tracking** Kanban board. I set up columns for **First Call**, **Second Call**, **Email**, **Done**, and **Partners**. Each card is a business (e.g. restaurant) with call/email counts, last call duration, and status (e.g. Call: Pending/Completed, Email: Pending/Sent). From **Done**, users can **Mark as Partner** and move leads into **Partners**, so it’s clear who’s been contacted and who’s onboarded.

---

## Tech Stack

- **Frontend:** Next.js, React, TypeScript  
- **Scraper:** Python, Selenium  
- **Scraper API / auth:** Flask  
- **AI voice / calls:** ElevenLabs (+ backend scheduler)  
- **Data storage:** MongoDB (this version; a later version uses Supabase)

---

## Use Case — Rewards app and restaurant onboarding

A real client used this solution to grow a rewards-sharing app in a specific area. They scraped all the restaurants in that region, then used the app (let’s call it **AppName**) to reach out and get restaurants onboard. Those partners agreed to offer rewards only to AppName users. The client used the scraped data and the built-in campaign flow to run an AI caller (via the backend scheduler and ElevenLabs) throughout the month: the agent posed as a potential customer and asked each restaurant if they were connected with AppName—if yes, great; if not, the agent responded in a slightly bummed way to leave a soft impression. When there was enough visible interest and demand, the client followed up in person and offered collaboration, turning many of those leads into actual partners. The scraper, profiler, and campaign tracking (calls, emails, Kanban) supported this end-to-end.

---

## About this repository

This is a **public-facing repo** for potential clients and recruiters. It contains **only this README and the screenshots** in the `github` folder. **The application code is private and is not published here.** Screenshots use sample/demo-style data; sensitive details have been hidden where possible.

If you’re interested in how this could work for your use case or want to know more about the implementation, you can reach out via the contact details in my profile.
