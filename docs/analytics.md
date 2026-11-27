# Website analytics

Provider: Cloudflare Web Analytics (free, cookie-free).
Hostname: `catconnolly.com`.
Configured for production on 2026-11-27. Data collection begins after deployment.

Dashboard: https://dash.cloudflare.com/115bfb76f49be8e6f8385e771deb4cd8/web-analytics/sites

## Setup and maintenance

1. Sign in to https://dash.cloudflare.com/ (or create a free account).
2. Open Web Analytics, select Add a site, and enter `catconnolly.com`.
3. Open Manage site and copy the token from the generated JavaScript snippet.
4. Set `cloudflare_web_analytics_token` in `_config.yml` to that public site token.
   It is included in the public page HTML, and is not an account API key.
5. Build with `JEKYLL_ENV=production`, publish through existing GitHub Pages,
   and verify the beacon appears once on the homepage and a writing.
6. Visit the live site and confirm data appears in the Cloudflare dashboard.

The shared default layout loads the beacon on pages and writings. Development
builds and production builds without a token emit no tracking script.
No DNS or hosting changes are required. Keep the dashboard private.

## Read the results

- Average daily visits: select complete days and divide Visits by the number of
  days. Exclude today while it is incomplete.
- Popular content: rank the Paths breakdown by page views. Match writing URLs
  to titles in `_writings/` for a readable sermon or essay ranking.
- Visits and page views differ: one visit may include several pages.
- YouTube viewing and PDF downloads are not separate events in this setup.
  YouTube watch figures remain in YouTube Analytics.

Data starts after activation. Ad blockers can omit visits. Cloudflare currently
provides six months of history and samples older data after seven days.

Official documentation:
- https://developers.cloudflare.com/web-analytics/get-started/
- https://developers.cloudflare.com/web-analytics/data-metrics/high-level-metrics/
- https://developers.cloudflare.com/web-analytics/faq/
