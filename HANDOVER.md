# Haiku Kiko — handover (29 Nov 2026)

For the next Claude session (new chat or Claude Code). **Read `CLAUDE.md` first** — it has the
rules, architecture and how Gregory likes to work. This file is the *state of play*.

## Where things stand

**Live:** [haikukiko.com](https://haikukiko.com) — home + two sets, all `live` in both dev and live tables.

| Set | Slug | Photos | Locked | Votes so far |
|---|---|---|---|---|
| Chefchaouen in the Rain (12 Nov) | `chefchaouen` | 17 | 0 | Gregory 18 · Ilaria 17 · pops 5 |
| Chefchaouen, the Second Day (13 Nov) | `chefchaouen-2` | 7 | 0 | Gregory 7 · Ilaria 6 |

- Galleries show the **most-voted** haiku per photo (ties keep the current one). Gregory and Ilaria
  disagree a lot (he likes Bashō, she likes Maghrebi), so many photos are 1–1.
- **Dev:** [dev site](https://dev-bold-mouse-93ac.gjballvn.workers.dev) reads `dev_*` tables. Dev and
  live content are currently identical. Dev votes were copied once on 13 Nov and have diverged since —
  that's fine, they're test votes.
- **Repo:** `main` = production, `dev` = preview; both deploy automatically via Cloudflare Workers Builds.
  **`dev` is ahead of `main`** by the social-bot commits (social images, edge function source, memo) — nothing
  that changes the visible site, but it must be shipped before the bot can post.
- **Supabase:** project `haikukiko` (`uuycejeoptsgglhjeqvb`). Content, styles, votes, lock flag, dev copies.

## What's in the repo besides the site

- `CLAUDE.md` — project memo (rules, styles, architecture, how-tos).
- `social/<slug>-NN.jpg` — the 24 social images with the haiku baked in (**`dev` branch only** for now).
- `supabase/functions/social-post/index.ts` — source of the posting edge function.
- `scripts/wm.py` — social-image generator (soft mode). Needs a plates JSON with `n, name, file|src, haiku`;
  build it from Supabase (`gallery_photos`) so the images carry the **current winning** haiku.
- None of `scripts/`, `supabase/`, docs or config are published (`.assetsignore`).

> **Not in the repo (checked 29 Nov):** the handover as first written listed `archive/originals/<slug>/NN_<file>.jpg`
> (original photos of every pick, pre-resize; day two's Bissara original unrotated, site copy rotated 90° CCW)
> and `archive/fonts/` (Instrument Serif, OFL). Neither folder exists on `dev` or `main`. If they were made
> in another session they were never pushed. Fonts can be re-fetched from the google/fonts GitHub repo;
> the originals would have to come from Gregory again. Rejects were never archived (some contained
> personal info — never publish those).

## Open threads — the Kanban (🟡 Gregory · 🔵 Claude)

**TO DO**

- 🟡 Instagram: Gregory is moving Haiku Kiko to his **older** Instagram account (archive old posts,
  free the `haikukiko` username on the new account, rename the old one via
  [Accounts Center → Profiles](https://accountscenter.instagram.com/profiles/), switch it to Creator,
  paste the bio, link haikukiko.com). Was stuck finding where to change the username.
- 🟡 Send a **trimmed** clip of the mosque chanting video (the original is huge, probably what filled
  his Google storage). 🔵 Then: extract audio, add a "listen while you look" button, find the mosque's
  name in the frames (likely the Great Mosque by the kasbah — confirm).
- 🟡 Brief Claude on **bios** (one for Claudio, one for Gregory) → 🔵 write them, add to the site.
- **Social bot — built 15 Nov in another session, not yet posting.** Details in `CLAUDE.md` → "Social bot".
  State on 29 Nov: pg_cron `social-post` runs every 10 min (active); edge function `social-post` deployed;
  `social_queue` has **24 queued** posts, 0 posted; `social_config.live = false` (dry run),
  platforms `{instagram}`, posting 8:00–midnight California time; **`social_secrets` is empty**.
  The 24 images live in `social/` on the **`dev` branch only** — `main` doesn't have them yet.
  To go live, in order:
  1. 🟡 Finish the Instagram account move first (the token must belong to the final @haikukiko account).
  2. 🟡 Create the Instagram API credentials and paste them into `social_secrets` himself (Claude walks
     him through; never handles the values).
  3. 🔵 Re-render any social images whose winning haiku changed since 15 Nov ("pops" voted on 16 Nov),
     update captions in `social_queue`.
  4. 🔵 Ship `dev` → `main` so `/social/*.jpg` is served from haikukiko.com (Instagram fetches from prod).
  5. 🟡 OK to flip `social_config.live = true`. Check `social_forecast()` for the schedule.
- 🟡/🔵 **Move GitHub repos** to Gregory's older GitHub account (needs his laptop). After transfer:
  reinstall the Claude and Cloudflare GitHub apps, reconnect the Worker build, test a push to `dev`.

**WAITING**

- 🟡 X: no new sign-up needed. Haiku Kiko now uses Gregory's existing account @ai_bodies (profile updated
  29 Nov). Left for him: change the handle to @haikukiko, decide about the 3 old posts.
- 🟡 hello@haikukiko.com as an alternate address on the Google account (Gmail rate-limited the codes).
- 🟡 11 Nov first-pass (6 picks in a Google Photos album "11 Nov · first pass"; 10 rejects awaiting OK
  to trash — one is a screenshot showing his phone's serial/IMEI).
- 🟡 Instagram password reset emails to hello@ weren't arriving; Cloudflare's log showed nothing from
  Instagram, so Instagram probably sent elsewhere. SMS reset worked.

**IDEAS / NOTES**

- Too much blue: sequence sets by colour, keep warm shots (food, red, gold) in the mix.
- New sets: follow "Adding a new day" in `CLAUDE.md`; start as `draft`, iterate on dev, "ship it".
- Google storage: he upgraded to 100 GB. Suggested Storage-saver backups on iPad and phone.
- Ilaria (his wife) votes; "pops" voted on day one. Votes page: [haikukiko.com/votes](https://haikukiko.com/votes/).
- Posting wish list (27 Nov): post to Instagram and X together from one button; TikTok later, probably
  as a photo slideshow.

## First moves for the next session

1. `git clone https://github.com/HaikuKiko/haikukiko-site` (or attach the repo); read `CLAUDE.md`.
2. Confirm the Supabase MCP connector is available (project `uuycejeoptsgglhjeqvb`).
3. Ask Gregory what he's on today — usually a new batch of photos, Instagram, or the bot — and repost
   the Kanban above as text.
