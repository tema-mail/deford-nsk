# Case: how to create a Yandex doctor feed on your site | Semantica AI

- description: How Skulptor dental clinic in Omsk put doctors in Yandex via an XML feed: specialist cards, service prices, and appointment booking – without prodoctorov or docdoc.

[A[/cases]] Back to cases
July 2026
5 min
Makar Shkinev, Head of GEO Promotion, Product Manager at Semantica AI
# Skulptor dental network: how we put clinic doctors in Yandex results directly, bypassing aggregators
Booking straight from search. The “Choose a site to book an appointment” window – the clinic site alongside aggregators.
[IMG] Booking straight from search. The “Choose a site to book an appointment” window – the clinic site alongside aggregators. | /skulptor-yandex-feed/booking-from-search.png
Client: Skulptor Dental Clinic
Region: Omsk, Russia
Website: https://skulptor-omsk.ru/

---

## Background
The project is Skulptor dental clinic in Omsk, site skulptor-omsk.ru. The site runs on WordPress.

---

## Problem
An aggregator almost always stands between the patient and the clinic. The top of medical search is held by prodoctorov.ru, doctu.ru, and docdoc.ru – they collect reviews, rank by doctor surnames, and capture traffic on someone else’s reputation.
Why does this happen? People search for a specific doctor but land on a third-party platform where ads for competitors run next to a strong specialist’s profile. Meanwhile, the clinic employs doctors with long careers.
[IMG] Results for “pediatrician”. Aggregators prodoctorov, doctu, and docdoc take the top – they capture doctor traffic. | /skulptor-yandex-feed/pediatric-search-aggregators.png

---

## Solution
We did not compete for rankings – we worked with data, sending doctors to Yandex directly via a feed. A doctor feed is a structured file through which a clinic passes full names, specialties, experience, prices, and appointment addresses to the search engine. In return, Yandex shows detailed specialist cards in results for free and links them to the organization – read more in Yandex Help.
The logic is the same as for quick answers and product feeds: the search engine builds results from structured sources. If a clinic provides data in the right format, it enters this results layer. We expect Yandex to increasingly override regular organic results with its doctor cards on medical queries.
[IMG] What users see. Detailed doctor cards with rating, experience, appointment price, and booking button. Source: Yandex Help. | /skulptor-yandex-feed/yandex-doctor-cards.png

---

## What we did
We wrote a spec and agreed feed implementation with the site developer.
The developer built a custom solution so the feed always kept current names, specialties, and addresses. It took about two days.
Yandex reported errors because our doctors’ specialties did not match the directory. The case was unusual, so we contacted support and fixed the file.
After fixing errors in Webmaster, we published the feed at skulptor-omsk.ru/feed.xml, which updates dynamically in sync with the site. Webmaster accepted it with “no errors”, more than 1,100 offers, region – Omsk and two more.
We gave the site owner ranking recommendations: fix Webmaster errors, verify the checkmark, and fill in photos on Maps.
[IMG] Feed accepted. Webmaster status “no errors”, 1,146 offers, region “Omsk and 2 more”. | /skulptor-yandex-feed/webmaster-feed-accepted.png

---

## Results
Doctors appear in the organization card and in organic doctor search. This mattered to the client because authoritative specialists with long careers work there, but Yandex did not show they practice at Skulptor. In “where this doctor sees patients”, the clinic now stands alongside others.
[IMG] Clinic card. Doctor list, rating, and appointment price. | /skulptor-yandex-feed/clinic-card-doctors.png
[IMG] Where this doctor sees patients. Skulptor is in the list of locations. | /skulptor-yandex-feed/doctor-locations.png
Within a month the clinic ranked better on high-frequency service queries: for “prosthetics” and “tooth extraction” it appears with prices for specific procedures.
[IMG] “Prosthetics Omsk”. Skulptor with a service price list in the card. | /skulptor-yandex-feed/prosthetics-omsk.png
[IMG] “Tooth extraction Omsk”. Skulptor with procedure prices. | /skulptor-yandex-feed/tooth-extraction-omsk.png
Doctors have up-to-date information because data updates automatically with the feed, without manual maintenance.
[IMG] Up to date without manual work. Locations and contacts update with the site. | /skulptor-yandex-feed/auto-updated-locations.png

---

## What the client should do to rank higher
Yandex appointment booking. Specialists who can be booked without leaving search rank at the top, so booking must be enabled.
The feed should include prices for all services. Technically difficult but important.
You can add a minimum symbolic appointment price of 500–700 ₽ to the feed.
Keep current prices in Yandex Business too – separately from the feed, for all services and all clinics.
Fill in the “News” section for clinics.
Increase SQI (site quality index).

## Want your clinic in Yandex results?
Semantica AI helps set up doctor feeds and check visibility in search and AI systems.
[A[https://app.ai-semantica.com/]] Start for free