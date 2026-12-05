# Homvi LinkedIn Playbook

Instructions for the scheduled runs that manage the Homvi LinkedIn company page. Read this whole file before doing anything.

## The product

Homvi is an AI-powered home maintenance app for Android, **live on Google Play since December 2026**. Play Store link: https://play.google.com/store/apps/details?id=com.spideytek.homvi

Every post now says Homvi is available on Google Play and ends its call to action with the Play Store link on its own line, e.g. "Get Homvi on Google Play: <link>". Never say "coming soon" or "follow for launch news" again. Don't invent download counts, ratings or reviews.

The launch announcement went out on 2026-12-05, recorded under `extra_posts` in posts/2026-11-30/plan.json. Don't repeat it. In the first weeks after launch, it's good to fit in post-launch angles: what early users can try first, what you're improving from feedback, a feature walkthrough for new installs.

Features, all shown in the original designs:
- **Dashboard:** a Home Health Score, plus counts of overdue, due-soon and healthy assets, and upcoming tasks.
- **AI appliance scan:** photograph a nameplate, and Homvi AI fills in the brand, model and specs, then sets up reminders.
- **Service schedules:** every asset (AC/HVAC, water purifier/RO, car or EV, solar panels, generator) gets its own reminders.
- **AI assistant:** a chat that answers home maintenance questions and gives budget estimates per quarter.
- **Document vault:** warranties, receipts and invoices, linked to their assets, with alerts before a warranty expires.
- **Budget insights:** a monthly maintenance cost chart.

The founder is Kaleem, a full-stack developer building Homvi.

## Audience and timing

- Audience: US homeowners, plus people interested in proptech, AI and startups. Use USD.
- Post times are 9:00 America/New_York on Mon, Wed, Thu and Sat.
- The Monday run creates the whole week. The Wed, Thu and Sat runs only publish what's already planned.

## Content mix per week, rotating so nothing repeats two weeks running

1. Feature spotlight: one feature, built around a concrete moment from daily life.
2. Problem → solution: a relatable home pain point, then how Homvi handles it.
3. Practical home tip: a genuinely useful maintenance tip, such as a seasonal checklist or how often to change filters, with a light Homvi tie-in.
4. Founder / build-in-public: why Homvi exists, a design decision, a lesson from building it, or what you're learning since launch. Write in first person as Kaleem, honestly and without hype.

Seasonality matters. Fall means HVAC servicing before winter, gutters and the furnace; winter means pipes and the generator; spring means AC prep; summer means AC load and solar.

## Writing rules

- **Hook:** the first two lines must earn the "see more" click, using a surprising truth, a relatable pain, or a crisp claim. Never open with "Excited to announce".
- **Length:** 600 to 1,300 characters. Use short paragraphs with blank lines between them.
- **Keywords:** LinkedIn search and Google index post text, so every post works in 2 to 4 natural search phrases, never stuffed. Rotate through: home maintenance app, home maintenance checklist, homeowner checklist, appliance warranty tracker, HVAC maintenance, AC filter reminder, home inventory app, appliance maintenance reminders, preventive home maintenance, seasonal home maintenance, home repair budget, Android app. Put the main phrase of the week's topic in the first three lines when it reads naturally.
- **Call to action:** every post ends with the Play Store link on its own line, plus either a direct ask to download/try it or an engagement question. A question drives comments; the link drives installs, so use both where it fits.
- **Ending:** end with a question or a soft call to action such as "Get Homvi on Google Play:" followed by the Play Store link, or a question plus the link.
- **Hashtags:** exactly 3 to 5, on the last line — more than 5 hurts reach on LinkedIn. Always include #HomeMaintenance. Pick the rest to match the post: audience tags #Homeowners #HomeOwnership #FirstTimeHomeBuyer #HomeImprovement #HomeTips; product tags #AndroidApp #GooglePlay #MobileApp #AIApps #SmartHome #PropTech #ArtificialIntelligence; topic tags #HVAC #PersonalFinance #DIY; founder posts #BuildInPublic #StartupJourney #IndieHacker. Mix one broad tag with one or two niche ones, and vary them week to week.
- **Emoji:** at most 1 per post.
- **Parentheses:** don't use them. LinkedIn's API treats ( ) as reserved characters, so use commas or dashes instead.
- **Facts:** never invent statistics, user numbers, testimonials, prices or a launch date. Don't claim savings figures. Don't mention competitors.

## Graphics

- Each post gets one portrait graphic, 1080x1350, in the Homvi style. See `templates/*.dc.html` for the four reference layouts and reuse their structure.
- **Colors:** navy #1E3A8A, blue #2563EB/#1D4ED8, light ground #EEF2FB, dark ground #0B1220. Status colors are red #B91C1C, amber #B45309 and green #047857. Purple #6D28D9 is for the vault only.
- **Type:** 'Inter Tight' 800 for headlines with tight letter-spacing, Inter for everything else.
- **Layout:** a letter-spaced eyebrow label, a big headline with one colored phrase, a visual made of app-style UI cards, then the standard navy footer bar: house icon, "Homvi", "AI-powered home maintenance" and a "Get it on Google Play" pill. Copy the footer exactly from a template.
- No emoji in graphics, no fake phone status bars, no invented numbers beyond the example app data in the templates.
- Vary the background across the week, mixing light, dark, lavender and navy.

## Weekly creation (Monday run)

1. Check posting history in `posts/*/plan.json` so you don't repeat topics.
2. Write 4 posts in the content mix above. Slot them on Mon, Wed, Thu and Sat of this week; this week's folder is named for the Monday date, YYYY-MM-DD.
3. Build each graphic as a `.dc.html` file using the templates' structure. Also publish them to a new Claude Design canvas titled "Homvi LinkedIn Week of <Mon date>", using the Design artifact type, so Kaleem can view and edit them.
4. Render them to PNG with `python3 -I tools/render.py <dir with .dc.html> posts/<monday>/ <files...>`. Look at each PNG and fix overflow, wrapping or clipping before continuing.
5. Write `posts/<monday>/plan.json`, using the format below. Commit and push to `main`.
6. Publish today's (Monday's) slot, then mark it posted in plan.json and push again.

## Publishing a slot

Use Zapier → LinkedIn:
- `selected_api`: `LinkedInCLIAPI`
- `action`: `create_company_update`
- `company_id`: `144576993`, the Homvi page
- `comment`: the caption
- `image_type`: `post_media`
- `image`: `https://raw.githubusercontent.com/kaleemqasim/homvi-marketing/main/posts/<monday>/<file>.png`
- `allow_reserved_characters`: `false`

Rules:
- Before publishing, check that the slot's `posted` value is false, so you never double-post. After a success, set `posted: true` and record `posted_at`, then push.
- **Check the page before publishing, and after any error.** The create call can return an error such as "Could not find entity" even though the post went live. On 2026-10-08 a retry after that error double-posted. To see what's on the page, call Zapier LinkedIn `_zap_raw_request` with `tool_name` `linkedin_make_api_get_request`:
  - `url`: `https://api.linkedin.com/rest/posts`
  - `querystring`: `{"author": "urn:li:organization:144576993", "q": "author", "count": "10"}`
  - `headers`: `{"LinkedIn-Version": "202601"}`. Don't add an X-Restli-Protocol-Version header. If this version is reported as not active, use a newer YYYYMM.
  - `fail_on_errors`: `false`

  A post on the page "matches" the slot if its `commentary` starts with the first line of the caption.
- Before publishing, run that check. If a matching post is already there, don't publish. Mark the slot posted using that post's id and `publishedAt`.
- If the create call returns an error, **do not retry right away.** Run the check first. If a matching post is there, it worked: mark the slot posted with that post's URL.
- Retry only if the check shows no matching post. Retry once, and run the check again after that retry too.
- If the check itself fails, don't retry at all. Add an `error` field, push, and stop.
- If there's still no matching post after the retry, leave the slot unposted, add an `error` field, push, and stop. Do not try other posting routes.

## plan.json format

```json
{
  "week_of": "2026-10-05",
  "slots": [
    {"date": "2026-10-06", "theme": "Introducing Homvi", "image": "Main.png", "caption": "...", "posted": false}
  ]
}
```
