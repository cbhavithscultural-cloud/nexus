# Project Nexus (automatic daily update)
Runs on GitHub Actions at 02:00 IST (20:30 UTC), writes JSON to /data, site reads it. No laptop needed.
## Setup (about 15 minutes)
1. Create a GitHub account, then a new PUBLIC repository named nexus. Upload all these files (drag them in on the web page, keep folder names).
2. Create a Gemini API key in Google AI Studio: https://aistudio.google.com/apikey.
3. In THIS `nexus` repository, open Settings > Secrets and variables > Actions > New repository secret. Name it exactly `GEMINI_API_KEY` and paste the key. Do not commit the key to a file or share it in chat.
4. Repo > Settings > Pages > Source: Deploy from a branch > main > / (root) > Save. Your site URL appears there.
5. Repo > Actions > daily-update > Run workflow. After it turns green, reload your site. Expect status "ok" per section.
The existing `.github/workflows/daily.yml` already passes `${{ secrets.GEMINI_API_KEY }}` to `scripts/update.py`. The updater reads `GEMINI_API_KEY` and stops with a clear error if it is missing. The secret must be configured on `cbhavithscultural-cloud/nexus`; a secret added to a different repository is not shared with this one.
## Check tomorrow
Actions tab shows a run near 02:00 IST (GitHub may delay scheduled runs). data/days/ gets one file per day. Re-running the same day does nothing unless FORCE is set.
## Known limits
Not tested by me. Pages may not redeploy after bot commits: if the site stays old after a green run, tell me. GitHub may pause schedules after 60 days without repo activity.

## Unified website
The GitHub Pages root is the Engineering Portfolio. The full NEXUS Academy is available at `/academy/` and continues to read `data/latest.json` from this repository. The scheduled daily workflow updates that JSON feed, so the Academy displays the latest generated lessons, paper investigations, project/career sessions and discovery feeds without manually copying daily content. The 365-day restart is anchored to 1 December 2026 (Day −1 orientation; Day 1 on 2 December).
