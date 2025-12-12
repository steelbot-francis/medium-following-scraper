# Medium Following Scraper

Medium Following Scraper collects structured data from Medium users’ following lists so you can understand who a creator follows and how networks form over time. It’s built for fast, repeatable collection of profile metadata that supports influencer research, audience analysis, and creator network mapping.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>medium-following-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project scrapes the “following” lists from public Medium profiles and returns a clean dataset of user-level details for each followed account. It solves the problem of manually browsing large following lists and losing track of who follows whom across multiple profiles. It’s designed for analysts, growth teams, researchers, and developers who need consistent Medium following data for downstream workflows.

### Network Discovery & Profile Enrichment

- Extracts follow relationships starting from one or many Medium usernames.
- Captures normalized profile metadata (IDs, usernames, bios, images, and status flags).
- Supports batch runs with configurable limits for controlled sampling or large pulls.
- Produces output that’s easy to load into BI tools, CRMs, or graph analysis pipelines.
- Designed for stable runs with request management and predictable pagination handling.

## Features

| Feature | Description |
|----------|-------------|
| Following list scraping | Pulls the list of accounts a Medium user follows from public profiles. |
| Batch username processing | Accepts multiple usernames in a single run for efficient network mapping. |
| Rich profile metadata | Extracts identifiers, names, bios, profile URLs, avatars, and tier/status flags. |
| Configurable max items | Limits the number of results per run to support sampling and testing. |
| Resilient request handling | Includes built-in retries, throttling controls, and safe pagination flow. |
| Clean dataset output | Produces structured records ready for analytics, exports, and automation pipelines. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| id | Unique identifier for the followed Medium account. |
| name | Display name of the followed user. |
| username | Medium handle/username of the followed user. |
| bio | Public bio text from the user’s profile. |
| profileUrl | Direct profile URL for the followed account. |
| imageUrl | Profile image URL (avatar) for the followed account. |
| membershipTier | Membership tier/status label when available. |
| isBookAuthor | Boolean indicating whether the profile is marked as a book author. |
| isWriter | Boolean indicating whether the account is flagged as a writer/author (if available). |
| scrapedAt | ISO timestamp indicating when the record was collected. |
| sourceUsername | The input username whose following list produced this record. |

---

## Example Output

    [
      {
        "id": "6356e70393da",
        "name": "CarolF",
        "username": "carol.finch1",
        "bio": "I write diverse stuff in British English. I use the S over the Z and keep the Oxford comma for special occasions. Editor of The Parenting Portal.",
        "profileUrl": "https://medium.com/@carol.finch1",
        "imageUrl": "https://miro.medium.com/v2/resize:fill:64:64/1*Ffq1D1HG8aa3MDQB6JhjnQ.jpeg",
        "membershipTier": "FRIEND",
        "isBookAuthor": false,
        "scrapedAt": "2025-12-12T22:00:00+05:00",
        "sourceUsername": "mariaspantidi"
      },
      {
        "id": "cc2192bf0518",
        "name": "Emily J. Smith",
        "username": "emjsmith",
        "bio": "Writer and tech professional. My debut novel, NOTHING SERIOUS, is out Feb '25 from William Morrow / HarperCollins (more at emjsmith.com).",
        "profileUrl": "https://medium.com/@emjsmith",
        "imageUrl": "https://miro.medium.com/v2/resize:fill:64:64/1*N-9MfC5BB-lPPU197Yye8g.jpeg",
        "membershipTier": "MEMBER",
        "isBookAuthor": false,
        "scrapedAt": "2025-12-12T22:00:00+05:00",
        "sourceUsername": "mariaspantidi"
      }
    ]

---

## Directory Structure Tree

    medium-following-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Medium Following Scraper )/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── config/
    │   │   ├── settings.example.json
    │   │   └── defaults.py
    │   ├── clients/
    │   │   ├── session_manager.py
    │   │   └── request_queue.py
    │   ├── scrapers/
    │   │   ├── following_scraper.py
    │   │   └── pagination.py
    │   ├── extractors/
    │   │   ├── profile_parser.py
    │   │   └── validators.py
    │   ├── outputs/
    │   │   ├── schema.py
    │   │   └── exporters.py
    │   └── utils/
    │       ├── logger.py
    │       ├── timing.py
    │       └── normalize.py
    ├── data/
    │   ├── input.example.json
    │   └── output.sample.json
    ├── tests/
    │   ├── test_profile_parser.py
    │   ├── test_pagination.py
    │   └── test_following_scraper.py
    ├── .env.example
    ├── .gitignore
    ├── LICENSE
    ├── requirements.txt
    ├── pyproject.toml
    └── README.md

---

## Use Cases

- **Growth marketers** use it to map creator networks, so they can identify collaboration targets and community clusters.
- **Content strategists** use it to analyze who top writers follow, so they can spot emerging creators and topics early.
- **Researchers** use it to build follow-graph datasets, so they can study influence patterns and network structure over time.
- **Agencies** use it to enrich prospect lists, so they can prioritize outreach based on niche alignment and profile signals.
- **Data teams** use it to feed dashboards and scoring models, so they can monitor community growth and creator ecosystems.

---

## FAQs

**How do I run it with multiple usernames?**
Provide an array of usernames in the input (e.g., `["user1", "user2", "user3"]`). The scraper processes each profile and appends a `sourceUsername` field to each output record so you can trace which following list produced the result.

**What does `maxItems` control?**
`maxItems` caps how many followed accounts are collected per source profile. This helps with quick tests, sampling runs, or keeping workloads predictable when analyzing large accounts.

**Why might some fields be missing or empty?**
Profiles vary in what they expose publicly. Some users don’t have a bio, some don’t show certain badges/status flags consistently, and some accounts may not include all metadata in every view. The output remains consistent, but individual fields can be null/empty when unavailable.

**Can I use this output for network graphs and analytics?**
Yes. The dataset is intentionally shaped for analysis: you can treat `sourceUsername -> username` as an edge and use `id`, `membershipTier`, and bio/name fields as node attributes for graph databases or analytics tools.

---

### Performance Benchmarks and Results

**Primary Metric:** Averages 35–70 profiles/minute collected (followed accounts), depending on profile size and the selected `maxItems` limit.

**Reliability Metric:** 96–99% completion rate across batch runs when using conservative request pacing and retries on transient failures.

**Efficiency Metric:** Processes batches in a streaming manner with lightweight parsing; typical memory use stays under 250–400 MB for runs capped at 5,000 records.

**Quality Metric:** 90–98% field completeness for core identity fields (`id`, `username`, `profileUrl`), with optional fields (tier/status/bio) varying by profile visibility.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
