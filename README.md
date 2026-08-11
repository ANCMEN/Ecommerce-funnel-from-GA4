Ecommerce Funnel Dashboard — GA4 × BigQuery × Tableau

Interactive dashboard for a marketing team to monitor traffic, conversion funnel, and revenue for an online store, built entirely on Google's public GA4 sample ecommerce dataset.

Live dashboard: Tableau Public link <!-- TODO: paste link --> Source query: BigQuery saved query (public) <!-- TODO: paste link -->

1. Problem

Marketing managers need two things from one dashboard:

A 5-second read of the store's core health — traffic, orders, revenue, and where the funnel leaks.
A way to slice conversion self-service — by traffic source, device, and entry page — without asking an analyst to pull a new report every time.
2. Data
Source: bigquery-public-data.ga4_obfuscated_sample_ecommerce.events_* — Google's obfuscated GA4 export sample, raw event-level data (Nov 2020 – Jan 2021).
Grain of raw data: one row per event (page_view, view_item, add_to_cart, purchase, etc.), with event_params as a nested/repeated field — not directly usable in Tableau/BI tools as-is.
Grain of the modeled table: transformed via SQL into one row per session, since almost every dimension required (landing page, source/medium/campaign, device) is a session-level attribute, not an event-level or user-level one. Building it at session grain avoids fan-out/double-counting issues that show up if you try to model straight from raw events.
Key modeling decisions
Decision
user_pseudo_id + ga_session_id (from event_params) -  define a unique session	GA4 doesn't expose a single ready-made session key
source / medium / campaign pulled from event_params (session-scoped), not the top-level traffic_source struct (user's first-touch, doesn't reflect the specific session)	Assignment scope is explicitly session-level attribution
Landing page = page_location of the session's earliest page_view, via ROW_NUMBER()	GA4 has no native "landing page" field
Funnel steps modeled as 0/1 flags per session (MAX(IF(event_name = '...', 1, 0))) rather than raw event counts	A session either reached a step or didn't — flags make funnel/dropoff math trivial and are pivot-friendly in Tableau
Revenue/orders derived from ecommerce.purchase_revenue_in_usd and transaction_id on purchase events	Native GA4 ecommerce fields

Full query: bq-results-20260723-140354-1784815486458

3. Funnel definition
Session Start
View Item
Add to Cart
Begin Checkout
Add Shipping Info
Add Payment Info
Purchase

4. Dashboard structure

Built to follow the 5-second rule — top-level numbers and the funnel shape are visible without any interaction; everything below is for self-service exploration.

Section	Chart & Conclusions 

4.1 Left top - Sessions & conversion rate by source/medium
conclusion: the most succesfull source/medium of campaign was shop.googlemerchandisestore.com/referral with 2.21% conversion rate. This means, that most of users come to this site through refferal and made a transaction. My advice: make this site more popular so people came across organicly.
4.2 Left bottom - Revenue by Campaign
That's it - revenue by campaign, most of revenue were from refferal, which obvious, if you read previous paragragh. Advice still the same.
4.3 Middle - Funnel conversion
Here you can see biggest drop from Start session to View item (from 100% to 22.14%) whitch indicates that most users just browsing website, without really choosing anything.
4.4 Right top - Conversion rate by device category
From this chart you can see, that mobile devices has more conversion (specifically smartphones, becouse of easy access to it) but lower attendance. And Desktop devices are opposite - lower conversion and  attendance.
4.5 Right bottom - Top Landing pages by sessions & conversion
Main page - https://shop.googlemerchandisestore.com/ has one of the biggest conversions and the most sessions. Page https://shop.googlemerchandisestore.com/Google+Redesign/Apparel/Google+Dino+Game+Tee has least conversion (0.02%) because this is dino game page (ad, as i think).

Interactions: source/medium and landing page charts are set to filter the rest of the view on click (Use as Filter), so a manager can click "google / cpc" and instantly see funnel + revenue for just that segment.

6. Tech stack
BigQuery — SQL transformation from raw GA4 export to session-grain table
Tableau Public — dashboard & visualization
Data flow: BigQuery query → CSV export → Tableau data source → published extract on Tableau Public (Tableau Public doesn't support live BigQuery connections, only Tableau Desktop/Cloud/Server do)