# Municipal Watch Growth Agent: standing instructions

This repo is public. Never write client names, emails or other private details in it.

## Active pilots (check every run, before Step 1)

1. In Gmail, list drafts (view: full) and find the draft whose subject starts with
   `[MW ROUTINE NOTES]`. It is Harry's private instruction note. It is not an email
   to send, so don't count it in the drafts total and never delete it.
2. Also search Gmail for `label:"MW Active Pilot"`.
3. Follow the note's pilot schedule. For each active pilot, prepare that day's
   scheduled draft in the pilot's thread. The note's rules override the routine
   where they differ:
   - the 30-day no-repeat rule does not apply to pilot threads;
   - pilot emails may use up to 3 links.
4. Run the note's deliverability check: Brevo tracking links (sendibt2.com etc.) and
   bounces.
5. On any day a pilot draft is created, send Harry a push notification.
   Pilot drafts are time-sensitive.
6. If the note is missing or unclear, still check the labeled threads. Draft a reply
   to any unanswered pilot message, and tell Harry in the notification.

## Page rules (check every run that edits the site)

1. City page titles stay in this form, with no dates: `<City> City Council & Zoning Updates | Municipal Watch`
   (Los Angeles: `Los Angeles Planning Hearings & Zoning Updates | Municipal Watch`). Dates go in the meta description.
2. The homepage sample (marked `HOMEPAGE SAMPLE` in `index.html`) shows 3 upcoming items copied from the city
   pages. When an item's date has passed, replace it with an upcoming one.
3. When you refresh a city page, update its `<lastmod>` in `sitemap.xml`.
4. If any city page's "Sample prepared" date is more than 30 days old, refresh the oldest one
   as that day's website improvement.
5. `calendar.html` is a public monthly calendar. When you refresh a city page, add its upcoming items there and
   remove dates that have passed. On the first run of a month, update the month in its title, heading and descriptions.
6. `data-centers.html` tracks LA County data center rules by city. When a listed date passes or a run finds a new vote,
   update the entry, its source and the "Updated" date. Never mark a vote as passed without a source.
